`reduce` ​是 Stream 里最抽象也是最强大的终端操作。

很多人会用 `sum`​、`max`​、`count`​，但是看到 `reduce` ​的三个参数就会懵了。

我们不仅仅需要会用，还需要明白为什么它要长这个样子。

## 归约的本质

我们先想一个问题：如何把一堆的数字合并为一个数字？最朴素的实现如下：

```java
int sum = 0;
for (int n : nums) {
    sum = sum + n; // 用旧的累积值 + 新元素 = 新的累积值
}
```

其中有三个要素：

1. 初始值：`0`
2. 累积值：`sum`
3. 合并规则：`sum + n`

求最大值也是一样的：

```java
int max = Integer.MIN_VALUE;
for (int n : nums) {
    max = Math.max(max, n); // 合并规则不同,结构一样
}
```

甚至字符串拼接也是一样的：

```java
String result = "";
for (String s : list) {
    result = result + s;
}
```

他们的结构完全一样，只有初始值和合并规则在发生变化；如果我们抽离这个结构，就是 `reduce` ​了：即给一个合并规则，让他帮我们把一堆的元素合成一个。

## 单参数版本

最简单的形式，只需要合并规则就行，不需要初始值：

```java
import java.util.Optional;
import java.util.stream.Stream;

public class Demo {
    public static void main(String[] args) {
        Optional<Integer> sum = Stream.of(1, 2, 3, 4)
                .reduce((a, b) -> a + b);
        System.out.println(sum); // Optional[10]
    }
}
```

参数是 `BinaryOperator<T>`，执行过程为：

```java
1 + 2 = 3
3 + 3 = 6
6 + 4 = 10
```

因为流可能是空的，所以这里是 `Optional` ​的，毕竟空流没有合并结果的说法。

```java
Stream.<Integer>of().reduce((a, b) -> a + b);
// Optional.empty
```

如果非要一个 int 结果，那么需要自己处理 Optional：

```java
int sum = stream.reduce((a, b) -> a + b).orElse(0);
```

## 双参数版本

给定一个初始值，就不再需要 Optional 了：

```java
int sum = Stream.of(1, 2, 3, 4)
    .reduce(0, (a, b) -> a + b); // 初始值 0
// 10

int emptySum = Stream.<Integer>of()
    .reduce(0, (a, b) -> a + b);
// 0 ← 空流直接返回初始值
```

参数是 `(T identity, BinaryOperator<T>)`，初始值的作用是：

- 空流时的兜底值
- 合并的起点，第一次 `a + b` ​的 `a` ​就是初始值

> [!note] ✏️ 什么叫身份元 identity
> 初始值不是随便选的，他必须满足：对任何元素 x，`combine(identity, x) == x`。也就是说和任何元素合并后不改变对方。
>
> - 加法的身份元：`0`（0 + x = x）
> - 乘法的身份元：`1`（1 × x = x）
> - 字符串拼接的身份元：`""`（空串 + x = x）
> - 取最大值的身份元：`Integer.MIN_VALUE`（max(MIN, x) = x）
>
> 选错身份元就会导致结果错误：
>
> ```java
> int product = Stream.of(1, 2, 3, 4)
>     .reduce(0, (a, b) -> a * b); // 错 初始值应该是 1
> // 结果:0 × 1 × 2 × 3 × 4 = 0
> ```
>
> 这是 reduce 的经典陷阱，双参数 reduce 的第一个参数叫作 identity，不叫 initial value！

## 三参数版本

这个方法的签名为：

```java
<U> U reduce(U identity,
             BiFunction<U, ? super T, U> accumulator,
             BinaryOperator<U> combiner);
```

其中的三个参数：

1. identity：初始值（类型 `U`​，和流元素类型 `T` ​可能不同）
2. accumulator：累积器，把一个 `U` ​和一个 `T` ​合并成一个新的 `U`
3. combiner：合并器，把两个 `U` ​合并为一个 `U`

这个东西的作用与并行流有关。

## 为什么需要 combiner

先看一个具体的例子：计算所有字符串的总长度。

流的元素类型 `T` ​是 `String`​，最终结果类型 `U` ​是 `Integer`​，两者类型不同。这时双参数 reduce 不够用了：他要求合并规则 `BinaryOperator<T>`，没法表达 T 和 U 合并为 U。

所以三参数 reduce 使用 `BiFunction<U, T, U>`​，作为 accumulator：拿一个累积的 `U` ​和一个新的 `T`​，返回一个更新后的 `U`。

```java
int totalLength = Stream.of("apple", "banana", "kiwi")
    .reduce(
        0,                            // identity: U 的初始值
        (sum, s) -> sum + s.length(), // accumulator: U 和 T → U
        (a, b) -> a + b               // combiner: U 和 U → U
    );
// 5 + 6 + 4 = 15
```

顺序流下的执行：

```java
U=0, 拿到 "apple":    accumulator(0, "apple") = 5
U=5, 拿到 "banana":   accumulator(5, "banana") = 11
U=11, 拿到 "kiwi":    accumulator(11, "kiwi") = 15
结果:15
```

这里是顺流而下的，combiner 压根不会被调用。一条线从头到尾，只用 accumulator 就够了。

那么 conbiner 什么时候用呢？并行流。

并行流的执行如下：

```java
线程 1 处理 ["apple", "banana"]:
    accumulator(0, "apple") = 5
    accumulator(5, "banana") = 11

线程 2 处理 ["kiwi"]:
    accumulator(0, "kiwi") = 4

合并两个线程的结果:
    combiner(11, 4) = 15
```

每个线程独立累积自己的那部分，最后用 combiner 把多个 U 合并为一个 U。

这就是 combiner 存在的全部理由：把多线程各自累积的部分结果合并起来。没有并行，就不需要 combiner。

## 三个参数的类型逻辑

再看看函数的签名：

```java
identity:       U
accumulator:    (U, T) → U    ← 主力,负责"T 进 U 出"
combiner:       (U, U) → U    ← 并行时合并两个部分结果
```

为什么双参数版本不需要 combiner？因为双参数版本的 T 和 U 是同一个类型，accumulator 本身就是 `(T, T) -> T`，并行合并时直接拿 accumulator 当 combiner 用就行，不需要额外传递。

所以双参数 reduce 其实就是三参数 reduce 的特例，JDK 提供了一个简化版本。

## accumulator 与 combiner 必须一致

有一个隐含的契约：并行流下，无论怎么分片，最终结果必须和顺序流一致。

这要求 accumulator 和 combiner 行为上自洽：**对任意 a, b, c,必须满足:**​`combiner(accumulator(a, b), c) == accumulator(a, combiner(identity, ...))`

实战中最常见的就是 combiner 写错了方向：

```java
// 反例 字符串拼接
String result = stream.reduce(
    "",
    (acc, s) -> acc + s,       // OK
    (a, b) -> a + b            // OK 拼接两个部分结果
);

// 如果 combiner 写成 (a, b) -> b + a，顺序流还能跑对,并行流会乱序
```

## reduce & collect

reduce 和 collect 都能够做聚合，那么他们的区别在哪里？

- reduce：不可变累积，每一步生成新的累积值，旧值不变。适合基本类型和不可变对象。
- collect：可变累积。用一个可变的容器不断填入元素。适合 List、Map、StringBuilder 这种集合。

```java
// reduce 写法:每一步创建新字符串
String r = stream.reduce("", (a, b) -> a + b);
// 性能灾难:n 个字符串会创建 O(n²) 的临时字符串

// collect 写法:用 StringBuilder 可变累积
String c = stream.collect(Collectors.joining());
// 性能友好:只有一个 StringBuilder
```

实战中：

|需求|用什么|
| ------------------------------| ----------------------|
|求和、求积、极值、简单数值归约|`reduce` ​或专用方法(`sum`​/`max`)|
|拼字符串、建集合、建 Map|`collect`|
|自定义复杂聚合|优先 `collect`​,实在不行 `reduce`|

一句话：能用 collect 就别用 reduce，除非真的是合并成一个不可变值。

## reduce 与 Optional.reduce

`Optional` ​也有一个 reduce 思想的体现：`Optional.map` ​和 `Optional.flatMap`。他们把可能空的值当作一个元素数量是 0 或 1 的流来处理，所以可以看到：

|Stream|Optional|
| ------| ------------------------------|
|`stream.map(f)`|`opt.map(f)`|
|`stream.flatMap(f)`|`opt.flatMap(f)`|
|`stream.reduce(id, op)`|`opt.orElse(default)` (本质是"reduce 到一个值")|

## 小结

- 归约的本质是：初始值 + 合并规则，把一堆元素折叠为一个值
- 单参数 `reduce` ​返回 `Optional`，应对空流
- 双参数 `reduce(identity, op)` ​提供身份元，保证不返回 Optional，身份元必须满足 `combine(identity, x) == x`
- 三参数 `reduce(identity, accumulator, combiner)` 用于流元素类型和结果类型不同的场景
- combiner 只在并行流下被调用，用于合并多线程的部分结果，顺序流下根本不触发
- accumulator 和 combiner 必须行为一致，否则并行流和顺序流结果不一致
- 可变累积永远用 collect，不要用 reduce
