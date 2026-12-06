`Collectors` ​是 Stream API 里最庞大的工具，也是实战中用的最为频繁的。

我们不追求覆盖每个 API，而是清楚他的设计思想和最高频的用法，以后看到陌生的 Collector 也能猜出他在做什么。

## collect 方法的位置

如果需要使用 collect，则需要在 List、Map 和 Set 后面，语法为：

```java
List<String> names = users.stream()
    .map(User::getName)
    .collect(Collectors.toList());
```

`collect` ​是终端操作，它接收一个 `Collector` ​对象，这个对象描述怎么把流中的元素累积成最终结果。`Collectors` ​类提供了一堆县城的 `Collector` ​工具方法。

实际写代码的时候，我们总是会用 `collect(Collectors.xxx)`​，这里一定注意有一个 `s`​，千万不要和 `Collector` ​接口搞混了。

## 最常用的三个工具

### toList

```java
List<String> names = users.stream()
    .map(User::getName)
    .collect(Collectors.toList());
```

返回一个 `List`​，具体实现是 `ArrayList`。

Java 16+ 提供了更加简洁的写法：

```java
List<String> names = users.stream()
    .map(User::getName)
    .toList(); // 直接调，不需要 Collectors
```

但是 `Stream.toList()` ​返回的是不可变 List，而 `Collectors.toList()` ​返回可变 List，需要后续 add、remove 时用后者。

### toSet

```java
Set<String> names = users.stream()
    .map(User::getName)
    .collect(Collectors.toSet());
```

底层是 HashSet，不保证顺序。需要保留顺序的话用：

```java
.collect(Collectors.toCollection(LinkedHashSet::new))
```

### toMap

最容易出错的一个，有两个核心参数 keyMapper 和 valueMapper：

```java
// 把用户列表变成 id → User 的映射
Map<Long, User> byId = users.stream()
    .collect(Collectors.toMap(
        User::getId,        // key 怎么来
        Function.identity() // value 是元素本身
    ));
```

`Function.identity()` ​等价于 `x -> x`，意思是 value 就是元素本身。

---

这里有一个问题，一定注意，key 重复的问题。

```java
List<User> users = List.of(
    new User(1L, "Alice"),
    new User(1L, "Bob") // id 重复
);

Map<Long, String> map = users.stream()
    .collect(Collectors.toMap(User::getId, User::getName));
// 抛 IllegalStateException: Duplicate key 1
```

`toMap` ​默认碰到重复的 key 会直接抛出异常，而不是后面的覆盖前面的。

如果需要明确处理冲突，可以使用三个参数的版本：

```java
Map<Long, String> map = users.stream()
    .collect(Collectors.toMap(
        User::getId,
        User::getName,
        (existing, replacement) -> existing           // 冲突时保留旧的
        // 或 (existing, replacement) -> replacement  // 保留新的
        // 或 (a, b) -> a + "," + b                   // 合并
    ));
```

第三个参数是 `BinaryOperator`​，用来合并冲突的值；实战中，几乎每次写 `toMap`，都应该想一下 key 会不会重复，有疑问的话就使用三参数的版本。

## joining

可以实现字符串拼接的功能：

```java
String csv = users.stream()
    .map(User::getName)
    .collect(Collectors.joining(", "));
// "Alice, Bob, Charlie"

// 带前后缀
String json = users.stream()
    .map(User::getName)
    .collect(Collectors.joining(", ", "[", "]"));
// "[Alice, Bob, Charlie]"
```

性能上 `joining` ​内部用 `StringBuilder`​，比 `reduce((a, b) -> a + ", " + b)` ​高效的多。

如果需要进行字符串拼接，则一律使用 joining，不要使用 reduce。

## 计数和求和

```java
// 元素总数
long count = users.stream().collect(Collectors.counting());
// 等价于 .count()

// 求和
int totalAge = users.stream()
    .collect(Collectors.summingInt(User::getAge));
// 等价于 .mapToInt(User::getAge).sum()

// 平均
double avgAge = users.stream()
    .collect(Collectors.averagingInt(User::getAge));
```

这些单独看其实没什么意义，但是在下游收集器会用到。

## groupingBy 分组

### 基础使用

这是 `Collectors` ​里最强大的方法之一，一句话就是：按照某个字段分组，得到一个 `Map<K, List<T>>`。

```java
// 按年龄分组
Map<Integer, List<User>> byAge = users.stream()
    .collect(Collectors.groupingBy(User::getAge));

// 结果可能是:
// {18 -> [u1, u3], 25 -> [u2], 30 -> [u4, u5]}
```

`groupingBy` ​接受一个分类函数 `Function<T, K>`，它决定了每个元素归属于哪个 key，同 key 的元素被放进同一个 List。

这相当于 SQL 的 `GROUP BY`​，但是 SQL 的 `GROUP BY` ​必须配合聚合函数使用，而 `groupingBy` ​默认就是分到 List，更加原始。

### 下游收集器

也就是二参数的 groupingBy，如果我们不只想要 `List` ​的话，而是想要分组后再做点什么事情，用二参数的版本：

```java
// 分组后统计每组的人数
Map<Integer, Long> countByAge = users.stream()
    .collect(Collectors.groupingBy(
        User::getAge,
        Collectors.counting()   // ← 下游收集器:对每组应用 counting
    ));
// {18 -> 2L, 25 -> 1L, 30 -> 2L}

// 分组后求每组年龄之和(意义不大,演示用)
Map<String, Integer> sumByCity = users.stream()
    .collect(Collectors.groupingBy(
        User::getCity,
        Collectors.summingInt(User::getAge)
    ));

// 分组后只取每组的姓名列表
Map<Integer, List<String>> namesByAge = users.stream()
    .collect(Collectors.groupingBy(
        User::getAge,
        Collectors.mapping(User::getName, Collectors.toList())
    ));
```

理解下游收集器是用好 Collectors 的关键，他的本质是 `groupingBy` ​把元素分到各组，然后对每组的元素应用到第二个 Collector。

所以前面那些看起来没用的 counting、summingInt、mapping 在这里大放异彩，他们是给 groupingBy 当下游用的。

### 指定 Map 类型

也就是三参数的 groupingBy：

```java
Map<Integer, List<User>> byAge = users.stream()
    .collect(Collectors.groupingBy(
        User::getAge,
        TreeMap::new,            // ← 用 TreeMap 而不是默认 HashMap
        Collectors.toList()
    ));
```

需要有序、并发等特殊 Map 类型的时候使用。

### 多级分组

下游收集器本身可以再是一个 `groupingBy`：

```java
// 按城市分组,组内再按年龄分组
Map<String, Map<Integer, List<User>>> twoLevel = users.stream()
    .collect(Collectors.groupingBy(
        User::getCity,
        Collectors.groupingBy(User::getAge)
    ));

// 结果:
// {
//   "北京" -> {18 -> [u1], 25 -> [u3]},
//   "上海" -> {30 -> [u2, u4]}
// }
```

这就是 SQL 的 `GROUP BY city, age`，可以无限嵌套，但是实战中超过两层就需要考虑可读性了。

## partitioningBy 分区

`groupingBy` ​的特例，按照 Predicate 把元素分为两组，返回 `Map<Boolean, List<T>>`。

```java
Map<Boolean, List<User>> partition = users.stream()
    .collect(Collectors.partitioningBy(u -> u.getAge() >= 18));

List<User> adults = partition.get(true);
List<User> minors = partition.get(false);
```

为什么不直接用 `groupingBy(u -> u.getAge() >= 18)`​？性能更好：`partitionBy` ​内部就用两个固定的桶，不需要 HashMap 的哈希计算，语义也更加清晰。

`paritioningBy` ​同样支持下游收集器：

```java
Map<Boolean, Long> count = users.stream()
    .collect(Collectors.partitioningBy(
        u -> u.getAge() >= 18,
        Collectors.counting()
    ));
// {true -> 5L, false -> 2L}
```

## Collectors 的设计哲学

Collectors 其实就是用多个小的模块，通过嵌套组合来实现复杂功能的。

`groupingBy`​、`partitioningBy`​、`mapping`​、`counting`​、`summingInt`​、`reducing`​ 这些方法，每一个都是个"积木"，可以**作为另一个的下游**。组合起来能表达极其复杂的聚合逻辑。

例如下面这样子：

```java
Map<String, Map<Boolean, List<String>>> result = users.stream()
    .collect(Collectors.groupingBy(
        User::getCity,
        Collectors.partitioningBy(
            u -> u.getAge() >= 18,
            Collectors.mapping(User::getName, Collectors.toList())
        )
    ));
```

层层嵌套，每一层都用一个 Collector 描述在这一层做什么。

> [!tip]
> 所以，不要试图记住所有的 `Collectors.xxx`，需要的时候去查询 API 即可。

## 其他使用 Collector

### minBy / maxBy

```java
Optional<User> oldest = users.stream()
    .collect(Collectors.maxBy(Comparator.comparingInt(User::getAge)));
```

和 `stream().max()` ​等价，但是作为下游收集器时有用：

```java
// 每个城市里最年长的人
Map<String, Optional<User>> oldestByCity = users.stream()
    .collect(Collectors.groupingBy(
        User::getCity,
        Collectors.maxBy(Comparator.comparingInt(User::getAge))
    ));
```

### reducing

`reduce` ​操作的是 Collector 版本，主要给下游用：

```java
// 每个城市的总年龄(用 reducing 表达)
Map<String, Integer> sumByCity = users.stream()
    .collect(Collectors.groupingBy(
        User::getCity,
        Collectors.reducing(0, User::getAge, Integer::sum)
    ));
```

直接用 `summingInt` ​更加简洁，reducing 用在更加通用的合并场景。

### collectingAndThen

收集完之后再做一次变换：

```java
// 收集成 List 之后立刻包成不可变
List<String> immutable = users.stream()
    .map(User::getName)
    .collect(Collectors.collectingAndThen(
        Collectors.toList(),
        Collections::unmodifiableList
    ));
```

是常见的收尾操作。

## 小结

- `collect(Collectors.xxx())` 是把 Stream 变成 List/Map/Set/String 的标准方式
- `toMap` 默认 key 冲突抛异常,有疑问就用三参数版本指定合并策略
- `joining` 是字符串拼接的最佳选择,内部 StringBuilder
- `groupingBy`​ 是 SQL `GROUP BY`​ 的等价物,**核心在于"下游收集器"**  —— 分组后对每组再应用一个 Collector
- `partitioningBy`​ 是 `groupingBy`​ 的二分特例，key 固定为 `Boolean`,性能更好
- `Collectors`​ 的设计哲学：**小积木 + 嵌套组合，** 理解这点比记 API 更重要
- `Stream.toList()`​ (Java 16+)返回**不可变 List**，与 `Collectors.toList()` 行为不同
