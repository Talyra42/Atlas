## 引言

前面我们学会了 Lambda，但是到底在哪里使用呢？答案就是 Stream API，它是 Lambda 最大、最重要的消费者。

我们先不讲任何的 Stream API，先了解为什么 Java 要在集合框架之外再弄一套 Stream。

## 看一个真实需求

假设我们有一个订单列表，我们需要找到其中所有金额大于 100 的订单，按照金额排序，取前三个，提取出客户名称，去重，用逗号拼接为字符串。

Java 8 之前的写法如下：

```java
List<Order> orders = ...;

// 第一步：过滤
List<Order> filtered = new ArrayList<>();
for (Order o : orders) {
    if (o.getAmount() > 100) {
        filtered.add(o);
    }
}

// 第二步：排序
Collections.sort(filtered, new Comparator<Order>() {
    @Override
    public int compare(Order a, Order b) {
        return b.getAmount().compareTo(a.getAmount());
    }
});

// 第三步：取前 3 个
List<Order> top3 = filtered.subList(0, Math.min(3, filtered.size()));

// 第四步：提取客户名 + 去重
Set<String> nameSet = new LinkedHashSet<>();
for (Order o : top3) {
    nameSet.add(o.getCustomerName());
}

// 第五步：拼接
StringBuilder sb = new StringBuilder();
boolean first = true;
for (String name : nameSet) {
    if (!first) sb.append(", ");
    sb.append(name);
    first = false;
}

String result = sb.toString();
```

很复杂，但是如果我们使用 Stream 的话，写同样的逻辑，就只有几行了：

```java
String result = orders.stream()
    .filter(o -> o.getAmount() > 100)
    .sorted(Comparator.comparing(Order::getAmount).reversed())
    .limit(3)
    .map(Order::getCustomerName)
    .distinct()
    .collect(Collectors.joining(", "));
```

每一行对应了需求的一个步骤，几乎是把自然语言直接翻译为代码了。

代码短只是表象，我们需要知道：为什么代码短了？短带来了什么本质上的改变？

## 命令式 vs 声明式

这是两种编程范式、两种写法，差异不只是行数：

- 命令式：告诉计算机怎么做
  - 创建一个新列表
  - 遍历原列表
  - 对每个元素判断条件
  - 满足则假如新列表
- 声明式：告诉计算机做什么
  - 过滤出金额大于 100 的
  - 按金额降序排列
  - 取前三个

对比一下：

|维度|命令式|声明式(Stream)|
| --------| ------------------------| ------------------------------|
|表达重点|步骤、控制流|意图、数据变换|
|代码长度|长|短|
|中间变量|多(`filtered`​、`top3`​、`nameSet`…)|几乎没有|
|关注点|怎么遍历、怎么累积|每一步做什么|
|读者视角|要在脑子里"执行"一遍代码|顺着读就是需求|
|优化空间|写死在代码里，难改变|由库决定，可以并行、合并、短路|

最后一行是最重要的，也是 Stream 存在的根本价值。

## 声明式的红利

对于命令式的版本，我们写死了：

- 先遍历整个列表做过滤
- 再对过滤结果排序
- 再取前三个

问题是，如果原列表有 100 万条数据，满足条件的有 50 万条，我们真的需要把 50 万条全部排序，才能取前三个吗？

理论上，一个聪明的实现可以做到：只要排序时能够识别出前三已经确定，就可以提前停止。但是命令式的写法把排序和截取两个步骤分开了，库无法知道我们其实只需要前三个，它只能全部排序。

对于 Stream 的写法：

```java
.sorted(...)
.limit(3)
```

Stream 把整个流水线作为一个整体交给库，库看到我们只需要 limit3 以后，就可以选择更聪明的实现了（Stream 的 sorted + limit 在某些情况下会优化成维护一个大小为 3 的堆，而不是全量排序）

这就是声明式的本质红利，我们只需要描述意图，实现交给库来实现就好。

这和 SQL 是一个道理，我们写 `SELECT ... WHERE ... ORDER BY ... LIMIT 3`，数据库的查询器会决定用什么索引、什么算法，我们不需要关心具体实现。

## Stream 的优化

### 惰性求值 + 融合

命令式版本每个步骤都会实际遍历一次列表，中间结果存在 `filtered`​、`top3`​、`nameSet` 这些临时集合里面，100 万条数据就意味着分配多个百万级的临时列表。

显然这样不好，Stream 自然也不是这样工作的，下面这段代码：

```java
orders.stream()
      .filter(o -> o.getAmount() > 100)
      .map(Order::getCustomerName)
      .findFirst();
```

Stream 会一个元素一个元素的完整走完这条流水线：

- 拿到第一个订单 → 过滤通过 → 转换为客户名称 → 返回，结束
- 如果第一个没通过，拿到第二个订单，以此类推

只要找到第一个满足的，后面的订单压根不会看，原列表可能有 100 万条，但是实际上 Stream 可能仅仅访问了前面几条，这就是惰性求值。

### 短路

像 `findFirst`​、`anyMatch`​、`limit` 这种操作，一旦结果确定就会立刻停止，不会处理剩余的数据。

命令式代码需要手写 break，容易漏写或者写错。

### 并行化几乎零成本

命令式版本需要改为多线程并行的话，工作量极大：分片、线程池、同步、合并结束等等；但是 Stream 只需要一步：

```java
orders.parallelStream()   // 只改这一个词
      .filter(...)
      .map(...)
      .collect(...);
```

底层会自动用 ForkJoinPool 分片并行，即便并行流有自己的问题，但是可选并行这个能力本身就是命令时做不到的。

## Stream 的本质

一句话定义：Stream 是对一组数据的处理流水线，它不是数据，不是集合，而是对数据要做什么的描述。

可以和传统的 Collection 进行对比：

|维度|`Collection`​ (比如 `List`)|`Stream`|
| :---------| :-------------| :-------------------------|
|本质|**数据的容器**，存储数据|**操作的管道，** 描述变换|
|能遍历几次|任意次|**只能一次，** 用完就废|
|存不存数据|存|不存，只流转|
|执行时机|操作立即执行|中间操作全部**惰性，** 终端操作才触发|
|可不可变|可变 (大部分)|每次操作产生**新流，** 不改原数据|
|关注点|怎么**组织**数据|怎么**处理**数据|

其中的第二和第四条最为迷惑，可以看看下面这个代码：

```java
Stream<String> s = list.stream().filter(x -> x.length() > 3);
s.forEach(System.out::println);   // OK
s.forEach(System.out::println);   // 抛异常 IllegalStateException
```

Stream 用完就废，再次使用会直接报错，如果想要再处理一遍需要从 `list.stream()` 开始才行。

这并不是设计缺陷，而是一种刻意设计，Stream 的语义是一次性流水线，产品走过去就走过去了，如果需要再来一次，肯定要从头开始。

这个设计让 Stream 能够专注于优化一次流转，不需要担心状态复用问题。

## 适用边界

有一些场景中，Stream 反而没有那么好用。

### 没有变换的 for 循环

类似于下面这样的代码：

```java
// 过度使用
IntStream.range(0, list.size()).forEach(i -> process(list.get(i)));

// 更清晰
for (int i = 0; i < list.size(); i++) {
    process(list.get(i));
}
```

没有过滤、映射、聚合，硬用 Stream 只是炫技。

### 需要多次遍历同一份数据

Stream 只能用一次，如果需要多次处理同一个集合，用集合反而方便。

### 涉及修改原集合

Stream 是无副作用的，在 Lambda 里面修改外部集合是反模式：

```java
// 反模式
List<String> result = new ArrayList<>();
list.stream().filter(...).forEach(result::add);  // 别这么写

// 应该用 collect
List<String> result = list.stream().filter(...).collect(Collectors.toList());
```

### 有复杂控制流

Stream 里面没有 `break`​、`continue`，如果非要模拟会非常别扭，有复杂控制流的时候 for 循环会更加直白。

### 调试需求强

Stream 链式调用中间状态难打断点，虽然有 `peek` 可以辅助，但是总体调试体验不如 for 循环。

## 常见陷阱

1. 以为 Stream 是集合的升级版，于是把所有的 for 改为 Stream。错了，他们是不同的抽象，各有适用场景。Stream 是数据流转的抽象，Collection 是数据存储的抽象。
2. 以为 Stream 会改变原集合。不会，Stream 的所有操作都会返回新流，原集合不受影响。
3. 以为 Stream 比 for 循环快。不一定，对于简单的操作，for 循环通常更快，因为 Stream 需要创建流、装箱、Lambda 调用等开销。Stream 的价值是可读性和可扩展性，不是单线程性能。
4. 重复使用同一个 Stream。`stream.forEach()`​ 后面再 `stream.count()`，直接报错。
5. 在 Stream 的 Lambda 中搞副作用：修改外部变量、打印日志、写文件，能运行，但是违背了 Stream 的无副作用设计哲学，尤其是并行的时候会出问题。

## 小结

- Stream 解决的本质问题：让代码从命令式（描述步骤）变为声明式（描述意图）
- 声明式的真正红利不是代码短，而是把优化权交给库：惰性求值、融合、短路、并行都由 Stream 自动处理
- Stream 是处理流水线的抽象，不是数据容器；它不存储数据，只能用一次，操作产生新流
- Stream 不是万能的，对于简单循环、多次遍历、复杂控制流、强调试场景，用普通的 for 循环更加合适
- 学 Stream 的核心是学思维转换，而不是背 API
