## 为什么 JDK 要内置

如果没有内置接口，那么每个人写 Stream API 风格的代码都需要先定义一堆：

```java
@FunctionalInterface interface StringToInt { int apply(String s); }
@FunctionalInterface interface IntToString { String apply(int i); }
@FunctionalInterface interface StringChecker { boolean test(String s); }
// ... 没完没了
```

这些接口的形状其实就那么几种：

- 接收一个值，返回一个值：Function
- 接收一个值，返回布尔：Predicate
- 接收一个值，无返回：Consumer
- 不接收，返回一个值：Supplier

JDK 在 `java.util.function` 包里把这四种形状用泛型一次性定义好了，所有人共用，这就是四大函数式接口的来源。

它们不是四个有用的工具，而是四种基本的形状。

## 四大接口一览

直接上一个表格：

|接口|抽象方法|入参|返回|用途记忆|
| ----| --------| ----| -------| ---------------------|
|`Function<T, R>`|`R apply(T t)`|1 个|有|"转换"：T 变 R|
|`Predicate<T>`|`boolean test(T t)`|1 个|boolean|"判断"：符不符合条件|
|`Consumer<T>`|`void accept(T t)`|1 个|无|"消费"：拿来用,不返回|
|`Supplier<T>`|`T get()`|0 个|有|"供给"：凭空产出一个|

## 逐个研究

### `Function<T, R>` 转换

也就是用来把一个东西变为另一个东西的方法，示例代码如下：

```java
import java.util.function.Function;

class User {
    public String name;
    public Integer age;

    public User(String name, Integer age) {
        this.name = name;
        this.age = age;
    }
}

public class Demo {
    public static void main(String[] args) {
        // 泛型，代表参数和返回值的类型
        Function<String, Integer> strLen = s -> s.length();

        // 直接调用方法 apply
        System.out.println(strLen.apply("Hello World")); // 11

        // 实际上也可以通过它实现类型转换
        Function<User, String> getName = user -> user.name;

        System.out.println(getName.apply(new User("Kaede", 18))); // Kaede
    }
}
```

其中，调用的方法叫做 `apply`，即应用。

另外，`Function`​ 还有两个重要的 `default` 方法，实现函数组合的功能：

```java
import java.util.function.Function;

public class Demo {
    public static void main(String[] args) {
        // 准备两个方法
        Function<Integer, Integer> times2 = x -> x * 2;
        Function<Integer, Integer> plus10 = x -> x + 10;

        // 通过 andThen，先自己，再下一个
        Function<Integer, Integer> f1 = times2.andThen(plus10);
        System.out.println(f1.apply(5)); // 20 = (5 x 2) + 10

        // 通过 compose 先下一个，再自己
        Function<Integer, Integer> f2 = times2.compose(plus10);
        System.out.println(f2.apply(5)); // 30 = (5 + 10) * 2
    }
}
```

只需要记住，`andThen`​ 是然后，`compose` 是组合自什么，参数优先。

### `Predicate<T>` 判断

即返回布尔的方法，例如：

```java
import java.util.function.Predicate;

public class Demo {
    public static void main(String[] args) {
        Predicate<String> isEmpty = s -> s.isEmpty();
        Predicate<String> isLong = s -> s.length() > 10;

        System.out.println(isEmpty.test("Hello World")); // false
        System.out.println(isLong.test("Good Job! More Than 10?")); // true
    }
}
```

调用方法叫做 `test`​，毕竟本身都是测试了。本质上他是 `Function<T, Boolean>` 的特化版，避免了 Boolean 装箱，同时还有两个原因：

- 可读性更高：看到 `Predicate` 就立刻知道这个是一个判断条件了
- Stream 的 `filter` 方法签名就是这个，如果看到别的可能需要多想一下

同理，他可以实现逻辑的组合，比如：

```java
import java.util.function.Predicate;

public class Demo {
    public static void main(String[] args) {
        Predicate<String> isEmpty = s -> s.isEmpty();
        Predicate<String> isLong = s -> s.length() > 10;

        // 组合逻辑，也就是布尔类型的组合
        Predicate<String> notEmpty = isEmpty.negate(); // 取反
        Predicate<String> emptyOrLong = isEmpty.or(isLong); // 或
        Predicate<String> nonEmptyAndLong = notEmpty.and(isLong); // 且

        // 甚至还有静态方法
        Predicate<String> equalsHi = Predicate.isEqual("hi");
    }
}
```

这样的组合可以让我们在不写 `if-else`​ 的情况下拼接复杂条件，Stream 的 `filter` 用起来会很顺。

### `Consumer<T>` 消费

例如如下代码：

```java
import java.util.List;
import java.util.function.Consumer;

public class Demo {
    public static void main(String[] args) {
        Consumer<String> printer = s -> System.out.println(s);

        // 直接消费一个字符串
        printer.accept("Hello World!"); // Hello World!

        // 或者是更加直观的，forEach
        List<String> list = List.of("A", "B", "C");
        list.forEach(printer);
        /*
         * A
         * B
         * C
         */
    }
}
```

调用方法叫做 `accept`​，即我处理这个数据，不会返回这个数据，所以这个东西也是没有返回值的；最常见的就是上面的 `forEach` 用法。

同理，`Consumer` 也可以进行组合：

```java
import java.util.function.Consumer;

public class Demo {
    public static void main(String[] args) {
        Consumer<String> print = s -> System.out.println(s);
        Consumer<String> log = s -> System.out.println("LOG: " + s);

        // 先打印再输出日志
        Consumer<String> both = print.andThen(log);
        both.accept("Hello");
        /*
         * Hello
         * LOG: Hello
         */
    }
}
```

### `Supplier<T>` 供给

就是返回一个值，需要的时候可以进行获取：

```java
import java.util.UUID;
import java.util.function.Supplier;

public class Demo {
    public static void main(String[] args) {
        Supplier<String> randomId = () -> UUID.randomUUID().toString();

        // 通过 get 来获取值
        System.out.println(randomId.get());
    }
}
```

调用方法叫做 `get`，不输入任何输入，它自己造一个东西出来。

对于 `Supplier` 来说，没有组合方法，因为没有参数，自然就没什么组合的必要。

## 串联四个接口

假设我们有一个用户列表的话，那么我们可以写出如下代码：

```java
List<User> users = ...;

// Function 取名字
Function<User, String> getName = u -> u.getName();

// Predicate 判断是不是成年人
Predicate<User> isAdult = u -> u.getAge() >= 18;

// Consumer 打印
Consumer<String> print = s -> System.out.println(s);

// Supplier 产生默认用户
Supplier<User> defaultUser = () -> new User("匿名", 0);

// 配合使用 (伪代码)
for (User u : users) {
    if (isAdult.test(u)) {               // 用 Predicate 判断
        String name = getName.apply(u);  // 用 Function 转换
        print.accept(name);              // 用 Consumer 消费
    }
}
```

这就是四大接口的基本用法，Stream API 几乎所有方法的参数都是这四种之一。

## 容易踩的坑

总结一下：

1. 方法名混淆：`Function.apply`​、`Predicate.test`​、`Consumer.accept`​、`Supplier.get`
2. 以为 `Predicate`​ 就是 `Function<T, Boolean>`，语义上等价，但是实践中永远用前者
3. `Supplier<Void>`​ 这种写法，不如直接用 `Runnable`
4. `Consumer`​ 在 `forEach`、事件回掉、副作用等操作里非常常用，无返回值不是缺点，而是定位
5. `Supplier` 并不鸡肋
