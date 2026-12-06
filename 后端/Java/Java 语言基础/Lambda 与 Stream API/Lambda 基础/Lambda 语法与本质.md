## 语法速览

简单说，Lambda 的完整形式如下：

```txt
(参数列表) -> { 方法体 }
```

由三个部分组成，参数、箭头和方法，看几个具体的例子：

```java
// 1. 无参数
Runnable r = () -> System.out.println("hello");

// 2. 一个参数，带类型
Consumer<String> c1 = (String s) -> System.out.println(s);

// 3. 一个参数，类型可以省略(由编译器推断)
Consumer<String> c2 = (s) -> System.out.println(s);

// 4. 一个参数时，括号也可以省略
Consumer<String> c3 = s -> System.out.println(s);

// 5. 多个参数，类型要么都写要么都不写
Comparator<String> cmp = (s1, s2) -> s1.length() - s2.length();

// 6. 方法体多行，必须用 {}，有返回值要写 return
Comparator<String> cmp2 = (s1, s2) -> {
    int len1 = s1.length();
    int len2 = s2.length();
    return len1 - len2;
};

// 7. 单表达式，自动 return，不要写 return，也不要写花括号;
Function<Integer, Integer> square = x -> x * x;
```

## 语法的几个关键规则

|情况|写法|示例|
| -------------------| ------------------------| ----|
|无参数|必须有空括号|`() -> 42`|
|一个参数|括号可省略|`x -> x * 2`|
|一个参数 + 类型声明|括号不能省|`(int x) -> x * 2`|
|多个参数|括号必须有|`(a, b) -> a + b`|
|单表达式|自动 return,不写花括号|`x -> x + 1`|
|多语句|必须花括号 + 显式 return|`x -> { ...; return x; }`|
|无返回值多语句|花括号,无 return|`x -> { System.out.println(x); }`|

一定注意，`x -> { x + 1; }`​ 这种写法是错误的，一旦用了花括号，就必须显示的 `return`。

## Lambda 本质

写一段对比代码：

```java
public class Demo {
    public static void main(String[] args) {
        // 匿名内部类写法
        Runnable r1 = new Runnable() {
            @Override
            public void run() {
                System.out.println("Hello World");
            }
        };

        // Lambda 写法
        Runnable r2 = () -> System.out.println("Lambda!");
    }
}
```

编译后看看生成的 class 文件：

```txt
Demo.class
Demo$1.class <-- 匿名内部类生成的额外文件
```

可以看到，这里只有一个 `Demo$1.class`，对应的是匿名内部类；Lambda 没有生成额外的 class 文件。

那么 Lambda 编译为了什么东西呢？如果查看字节码，可以看到有这样的一行东西：

```txt
invokedynamic #2, 0  // InvokeDynamic #0:run:()Ljava/lang/Runnable;
```

这就是 Lambda 编译为的东西了，`invokedynamic`。

## invokedynamic 是什么

`invokedynamic` 是 Java 7 引入的字节码指令，它的特点是：第一次执行时，才决定要调用什么方法、生成什么对象，之后会缓存这个决定。

Lambda 的执行流程大致如下：

1. 编译期：javac 把 Lambda 体编译成当前类里的一个私有静态方法，比如 `lambda$main$0`
2. 编译期：在使用 Lambda 的地方插入一条 `invokedynamic`​ 指令，引导符指向 JDK 提供的 `LambdaMetafactyory.metafactory`
3. 运行时第一次执行到这条指令时，`LambdaMetafactory`​ 动态生成一个实现了 `Runnable`​ 的类（内存中），这个类的 `run()`​ 方法会去调用第一步的 `lambda$main$0`
4. 之后再执行同一条指令，直接复用上次生成的类

## 实际差异

匿名内部类和 Lambda 的差异可以对比一下：

|维度|匿名内部类|Lambda|
| ------------| --------------------------| -------------------------------------------------|
|编译产物|生成独立的 `.class` 文件|不生成额外 .class|
|实例化时机|每次执行 `new` 都创建新对象|无捕获的 Lambda 通常复用同一个实例 (单例)|
|`this` 指向|指向匿名内部类自己|指向外部类 (因为 Lambda 体被编译成了外部类的方法)|
|类加载开销|启动时要加载所有匿名内部类|用到时才生成,启动更快|
|编译产物体积|大 (每个匿名类一个文件)|小|
|灵活性|JVM 升级后行为固定|JDK 可以改进 `LambdaMetafactory` 的策略而无需改字节码|

其中的第二行和第三行最为重要。

### 无捕获 Lambda 的复用

如果有下面这样的一个代码：

```java
public void test() {
    for (int i = 0; i < 1000; i++) {
        Runnable r = () -> System.out.println("hi"); // r 每次循环拿到的是同一个对象!
    }
}
```

如果是匿名内部类，那么这里会创建 1000 个对象；Lambda 因为没有捕获任何状态，JVM 直接复用同一个实例，这是 Lambda 轻量的一个重要原因。

但是如果 Lambda 捕获了外部变量，情况就不同了：

```java
for (int i = 0; i < 1000; i++) {
    int captured = i;
    Runnable r = () -> System.out.println(captured);  // 捕获了 captured
    // 每次都是新对象,因为捕获的值不同
}
```

### this 指向差异

可以看看下面这段代码：

```java
public class Demo {
    public static void main(String[] args) {
        Outer outer = new Outer();
        outer.test();
    }
}

class Outer {
    public void test() {
        // 匿名内部类
        Runnable r1 = new Runnable() {
            @Override
            public void run() {
                System.out.println(this);
                System.out.println(this.getClass().getName());
            }
        };

        /*
         * Outer$1@4e50df2e
         * Outer$1
         */
        r1.run();

        // Lambda 表达式
        Runnable r2 = () -> {
            System.out.println(this);
            System.out.println(this.getClass().getName());
        };

        /*
         * Outer@34a245ab
         * Outer
         */
        r2.run();
    }
}
```

可以看到，这里的匿名内部类，输出的是 `Outer$1@xxx`​，而 Lambda 的输出的就没有这个 `$1` 了，这是因为 Lambda 被编译为了 Outer 的一个方法，它本来就是 Outer 的方法，那么对应的 this 也自然就是 Outer 的实例了。而匿名内部类是一个独立的类，有自己的 this。

这也解释了一个看似神奇的现象：在 Lambda 里访问外部类的字段，不需要写 `Outer.this.xxx`​，直接写 `xxx` 就行了，因为对于编译器来说，Lambda 体和外部类的普通方法没有区别。

## 容易踩的坑

总结一些坑点：

1. Lambda 不一定比匿名内部类快，第一次执行 `invokedynamic`​ 的时候需要走 `LambdaMetafactory`，有冷启动开销；Lambda 的优势主要是启动后的稳态性能、内存占用、类加载数量
2. 无捕获 Lambda 通常是单例，捕获 Lambda 才会有新对象，Lambda 并不是在堆上反复 new 出来的
3. 在 Lambda 里写 this 想要引用 Lambda 本身是不行的，Lambda 的 this 永远是外部类，如果需要在 Lambda 里递归调用自己，还得用别的方法
4. 如果看到类似于 `Outer$$Lambda$1/0x000`​ 这种类名，不用担心，这就是 `LambdaMetafactory` 运行时生成的类名
5. 方法体的 `s -> { return s; }`​ 和 `s -> s` 并非完全等价，语义等价，但是前者多一层 return 解析，可读性差

## 小结

- Lambda 的语法核心为 `(参数) -> 表达式 / 代码块`，几个省略规则记住就行
- Lambda 在字节码层面不是匿名内部类的语法糖，它用的是 `invokedynamic`​ 指令 + `LambdaMetafactory` 在运行时动态生成实现类
- Lambda 体被 javac 编译为外部类的一个私有方法，所以 Lambda 里的 this 指向外部类
- 无捕获的 Lambda 通常是单例，这是它比匿名内部类更轻量的重要原因
- 不要把语法简洁和运行时机制简单划等号，Lambda 的实现其实更加复杂，但也更加灵活
