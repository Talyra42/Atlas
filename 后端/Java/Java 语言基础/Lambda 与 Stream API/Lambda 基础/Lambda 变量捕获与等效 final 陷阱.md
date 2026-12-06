## 一个会编译报错的例子

直接上一段代码：

```java
public void test() {
    int count = 0;

    Runnable r = () -> {
        count++;   // 编译错误!
        System.out.println(count);
    };
}
```

报错信息为：lambda 表达式中使用的变量应为 final 或有效 final。

为什么呢？count 不就在我们的函数里面吗？为什么我们不能修改他？

为了回答这个问题，我们需要理解一个概念：变量捕获。

## 什么是变量捕获

看看下面这段代码：

```java
public void test() {
    String prefix = "Hello, ";
    Function<String, String> greet = name -> prefix + name;
    System.out.println(greet.apply("World")); // Hello, World
}
```

这里的 `prefix` 是 test 方法的局部变量，但是 Lambda 体用到了它，这种 Lambda 使用了外部作用域的变量叫做变量捕获（veriable capture）。

被捕获的变量叫做自由变量，区别于 Lambda 自己的参数 name。

捕获了变量的 Lambda 不是单例，每次执行都可能创建新对象，我们要知道：为什么捕获是有限制的。

## 为什么必须是 final 或等效 final

为了理解这个限制，首先我们需要直到：Lambda 捕获的不是变量，而是变量在那一刻的值。

回顾之前讲到的，Lambda 被编译为外部类的一个私有方法，但是这个生成的方法不能直接访问 `test`​ 方法的局部变量，因为这两个方法其实是平级的，局部变量在栈上，出了 `test` 就没了。

那么 Lambda 又为什么可以访问 `prefix`​ 呢？编译期做了一件事：将 `prefix` 当前的值作为一个隐式参数传递给这个类。

```java
// 你写的
String prefix = "Hello, ";
Function<String, String> greet = name -> prefix + name;

// 编译器实际做的 (简化)
String prefix = "Hello, ";
Function<String, String> greet = makeLambda(prefix); // 把当前值传进去

// lambda$test$0 大致长这样
private static String lambda$test$0(String prefix, String name) {
    return prefix + name;
}
```

可以看到，Lambda 拿到的是 `prefix` 这个值的副本，并不是变量本身。

那么一旦允许被修改，这个过程就会有很多的困惑；所以 Java 直接就禁止修改，从源头上解决这个问题。

## 什么叫等效 final

等效 final 是 Java 8 引入的新概念：一个变量虽然没有写 `final` 关键字，但是从声明到使用期间从未给他重新赋值，那么它就是等效 final 的。

```java
// 显式 final
final String a = "hi";

// 等效 final (没写 final,但全程没改)
String b = "hi";

// 不是等效 final (改了一次)
String c = "hi";
c = "hello";
```

Lambda 中是允许使用等效 final 的值的，但是只要修改了，那么 Lambda 就会直接编译失败，甚至是在 Lambda 之后：

```java
String b = "hi";
Runnable r = () -> System.out.println(b); // 编译错误
b = "hello"; // 因为这一行，b 不再是等效 final
```

引入等效 final 的作用是省略到处写 `final`​ 的繁琐，Java 7 之前匿名内部类也有同样的限制，但是必须要写 `final`。

## 对象引用的 final

`final` 限制的是变量本身，不是变量指向的对象，例如：

```java
List<String> list = new ArrayList<>(); // 等效 final

Runnable r = () -> {
    list.add("hi");      // 没有重新赋值 list,只是调用了 list 的方法
    list.add("hello");
};

r.run();
System.out.println(list); // [hi, hello]
```

这是因为 `list`​ 本身没有被重新赋值，所以是等效 final，自然 Lambda 也就可以使用了；`list.add()` 调用的是对象的方法，不是给变量重新赋值，所以是完全合法的。

一句话：不能改变的是指针，不是指针指向的内存。

> [!note]
> 无论如何，不建议这么做，因为 Stream 需要坚持无副作用原则，这样直接修改了，就破坏了这个原则了。

## 示例字段没有这个限制

可以看看下面这段代码：

```java
public class Counter {
    private int count = 0;

    public void test() {
        Runnable r = () -> {
            count++;
            System.out.println(count);
        };

        r.run();
        r.run();
        System.out.println(count); // 2
    }
}
```

`count`​ 是 `Counter` 类的实例字段，在 Lambda 里可以随便修改，没有 final 限制。

其实还是之前说到的：Lambda 体被编译为 Counter 的一个方法，访问 count 的时候，其实就是通过 `this.count`​ 访问，这和 Counter 的任何普通方法访问 `count` 没有区别。

所以，实例字段不需要捕获，因为 Lambda 本身就在 Counter 这个对象的内部运行，可以直接通过 this 访问字段，捕获仅仅发生在局部变量上。

## 实战场景

可以看看下面这段代码：

```java
List<Runnable> tasks = new ArrayList<>();

for (int i = 0; i < 5; i++) {
    tasks.add(() -> System.out.println(i)); // 编译错误
}
```

看起来似乎很正常，和我们前面说的一样，这里调用的是方法，所以没什么问题。

但是，这段代码会报错，错误是 `i 不是 final 或等效 final`​，但是我们明明没有修改 `i` 才对。

这是因为循环变量 `i`​ 的本质就是被反复修改的，每次循环 `i++`，所以它不是等效 final。

正确的做法是在循环体内做一个快照：

```java
for (int i = 0; i < 5; i++) {
    int snapshot = i; // 每次循环创建一个新的局部变量
    tasks.add(() -> System.out.println(snapshot));
}

tasks.forEach(Runnable::run);   // 0 1 2 3 4
```

因为这里的 snapshot 是每次循环都新声明的局部变量，在它的生命周期中，从来没有被重新赋值，所以是等效 final 的。

---

当然，如果使用增强 for 循环的话，那么是没有这个问题的：

```java
List<Integer> nums = List.of(1, 2, 3);
for (int n : nums) {
    tasks.add(() -> System.out.println(n));
}
```

因为每次增强 for 的迭代中，n 都是一个新声明的局部变量，底层等价于 `for(Iterator it = ...; is.hasNext(); ) { int n = it.next(); ... }`，自然是等效于 final 的。

## 容易踩的坑

1. 以为 final 限制是为了线程安全，真实原因是 Lambda 捕获的是值副本，允许修改会让人感觉困惑，线程安全只是这个设计带来的副作用
2. 以为不能修改 `list`​ 就不能 `list.add`，混淆了变量和对象，final 限制的是变量，对象内部状态可以随便更改
3. 传统 for 循环里捕获变量，需要做一个快照 `int xxx = i;`，增强 for 不需要
4. 改了变量却看不到报错位置，报错在 Lambda 处，根因是别的地方的赋值，看到这种报错先搜索一下变量名，看看哪里修改了它
5. final 只是显式声明，本质和等效 final 等价，能够用等效 final 的就用，不要到处加 final
6. Lambda 捕获的是创建那一刻的变量的值，不是调用那一刻的值，这就是为什么后续禁止修改，修改了也没用

---

可能出现的面试题：为什么 Lambda 捕获的局部变量必须是 final 或等效 final？

标准答案：Lambda 体被编译为了独立的方法，无法直接访问外部方法上的栈上变量。编译器通过传值副本的方式让 Lambda 拿到外部变量的快照。如果允许外部变量后续修改，Lambda 内部看到的副本和外部就不一致了，导致语义混乱。Java 通过强制 final 或等效 final 消除这种不一致，从根本上避免歧义。同时也避免了多线程下的数据竞争问题。
