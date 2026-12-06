## 为什么需要区分

上一节，我们可以看到 Exception 分为两个，RuntimeException 和其他的 Exception，这个划分是 Java 特有的设计，甚至 C++ 和其他的语言都是没有的。

Java 的设计者认为，既然异常是程序的一部分，那它就应该像方法的参数和返回值一样，被类型系统管起来；如果一个方法可能抛出某种异常，调用方必须知道、必须处理，否则代码就编译不过。这样就可以从语言层面强制程序员不要忽略错误。

这就是 Checked Exception 的由来：编译器会检查有没有处理它。

但是同时设计者也清楚，有些错误是没法这么管的，比如 NPE，几乎每一行涉及对象的代码都可能抛出 NPE，如果每个方法都需要声明 `throws NullPointerException`​，代码就没法看了；这类到处都可能发生的异常，都被归为 Unchecked Exception，也就是 `RuntimeException` 及对应子类，编译器不管它们。

## 它们是什么

判断标准很简单，只看继承关系，和异常的严重程度或者是不是运行时发生都没有关系。

```txt
Exception
├── RuntimeException        ← 这一支是 Unchecked(非受检)
│   ├── NullPointerException
│   ├── IllegalArgumentException
│   └── ...
│
└── 其他所有 Exception 子类  ← 这一支是 Checked(受检)
    ├── IOException
    ├── SQLException
    └── ...
```

注意，Runtime 这个词在这里有歧义，所有的异常都是运行时才发生的，RuntimeException 这个名字真正的意思是运行时才检查的异常，也就是编译器不管，运行时才暴露。

## 代码层面的区别

直接看一段代码，直观感受编译器的态度：

```java
import java.io.*;

public class CheckedVsUnchecked {
    // ============ Checked Exception 示例 ============
    static String readFile(String path) throws IOException {  // 必须声明
        return new BufferedReader(new FileReader(path)).readLine();
        //     ↑ FileReader 构造方法抛 FileNotFoundException(checked)
    }

    static void caller1() {
        // readFile("a.txt");  // 编译错误 没处理 IOException

        try {
            readFile("a.txt");                  // 要么 try-catch
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    static void caller2() throws IOException {  // 要么继续往上抛
        readFile("a.txt");
    }

    // ============ Unchecked Exception 示例 ============
    static int divide(int a, int b) {
        return a / b;  // 可能抛 ArithmeticException(unchecked),但不用声明
    }

    static void caller3() {
        divide(10, 0);  // 编译通过!运行时才炸
        // 不强制 try-catch,也不强制声明 throws
    }
}
```

关键有：

- 对 checked 异常，编译器执行的是 要么 catch，要么 throws 原则，二选一，没有第三条路
- 对 unchecked 异常，两个都不需要，代码看起来跟没异常一样，直到运行时才报错

## 对比表

|维度|Checked 异常|Unchecked 异常|
| --------------------| -----------------------| -----------------------------|
|继承自|`Exception`​(但不是 `RuntimeException`)|`RuntimeException` ​或 `Error`|
|编译器检查|强制处理或声明|不检查|
|设计意图|调用方**有能力恢复**的可预期错误|程序员的 bug 或无法恢复的状态|
|典型例子|`IOException`​、`SQLException`​、`InterruptedException`|`NullPointerException`​、`IllegalArgumentException`​、`ClassCastException`|
|方法签名|必须 `throws` ​声明|可写可不写(通常不写)|
|Lambda/Stream 兼容性|**差**(下面详述)|好|
|业界态度|长期争议,新项目倾向少用|普遍接受|

## Checked 异常的设计困境

Checked 异常的初衷很好，但实际用起来发现了几个严重的问题，这些问题导致 Java 之后的几乎所有主流语言都没有跟进这个设计。

困难一：破坏了方法签名的稳定性

```java
// 第一版:简单的接口
public interface UserRepository {
    User findById(long id);
}

// 后来你想换成数据库实现,数据库操作会抛 SQLException(checked)
public class DbUserRepository implements UserRepository {
    public User findById(long id) {
        // throw new SQLException(...);  // 编译错误!父接口没声明
        // 你只能把 SQLException 包成 RuntimeException 抛出
        // 或者去改父接口加 throws SQLException
        // 改了接口?所有调用方都得改!
        return null;
    }
}
```

底层实现的变化会向上污染整个调用链的方法签名，这违反了面向接口编程的基本原则。

困难二：与 Lambda / Stream 严重冲突

```java
List<String> paths = List.of("a.txt", "b.txt", "c.txt");

// 想用 Stream 读所有文件,直觉写法:
// paths.stream()
//      .map(p -> Files.readString(Path.of(p)))  // 编译错误!
//      .forEach(System.out::println);
//      ↑ Files.readString 抛 IOException,但 Function 接口没声明 throws

// 实际只能这么写,丑得不行:
paths.stream()
     .map(p -> {
         try {
             return Files.readString(Path.of(p));
         } catch (IOException e) {
             throw new RuntimeException(e);  // 还得包装一层
         }
     })
     .forEach(System.out::println);
```

这是 Java 8 引入 Stream 之后，checked 异常被广泛批评的核心原因，函数式接口的方法都没有声明 throws，所以 lambda 里根本没法直接抛出 checked 异常。

困难三：鼓励了吞异常反模式

因为 checked 异常太烦人，初学者经常这么写：

```java
try {
    riskyOperation();
} catch (IOException e) {
    // 什么都不写,先让代码编过再说
}
```

这比异常本身还危险，错误直接被吞了，有 Bug 压根查不到。

## 为什么 Java 保留 Checked

主要是历史原因和向后兼容，但也不能说完全没有价值；Checked 异常在某些场景确实合理：

- 明确表达这个调用会和外部世界打交道，看到 `throws IOException` 就知道这个方法涉及 IO，可能慢、失败，是一种文档化的约束
- 强制调用方思考异常情况：对于真正调用方有能力且应该恢复的错误，强制处理是合理的，比如 InterruptedException

业界目前的共识是：对可恢复的情况用 Checked，对编程错误用 Unchecked，但是慎用 Checked，能不用就不用。

## 常见误解

总结一下常见的误解：

1. RuntimeException 就是运行时才发生的异常，其他异常时编译时发生的？完全不对，所有异常都是运行时才发生的，这个名字指的是运行时才检查
2. Checked 异常更安全？不一定，它强制处理，但是不能强制正确处理，一个空的 catch 块比没有 catch 还糟
3. 把 Checked 异常包装成 RuntimeException 是偷懒？在现代 Java 实践中，这反而是主流推荐的做法，只要包装时保留了原始异常作为 cause
4. Error 也是 Unchecked 的，不是因为它继承自 RuntimeException，而是因为 Java 规范规定编译器只检查 Exception 但不是 RuntimeException 的那一支，Error 这一整支都不检查

## 小结

1. Java 把异常分为 checked 和 unchecked，判断标准是继承关系：RuntimeException 及其子类是 unchecked，其他 Exception 子类是 checked
2. Checked：编译器强制 **要么 catch，要么 throws**，二选一
3. Unchecked：编译器完全不管，代码可以装作异常不存在
4. Checked 异常设计的初衷是强制处理错误，但实践中带来了接口稳定性破坏、Lambda 不兼容、鼓励吞异常等问题，被后续语言弃用
5. 现代 Java 实践中，慎用 checked，主流框架倾向于把 checked 包装为 unchecked，让调用方按需处理
6. Runtime 这个词容易误解，记住：所有异常都是运行时发生的，RuntimeException 的特殊之处是运行时才检查
