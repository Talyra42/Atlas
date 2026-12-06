## 为什么要了解执行机制

`try catch finally` 看起来很简单，try 里面写正常逻辑，catch 里面处理异常，finally 里清理资源。

但是只要涉及控制流的边界情况，他就会变得非常反直觉，比如：

- finally 里面写 return 会发生什么？
- try 里 return 了，finally 还会执行吗？
- try 里抛出了异常，catch 里面又抛了一个新的异常，finally 里面再抛出一个，最终上层收到哪个？
- 多个 catch 的匹配顺序是什么样的？

这些问题不光面试爱考，实际开发中踩坑的情况也很多，而这，就需要直到它的执行机制了。

## 基本结构 & 执行顺序

首先建立一个完整的心智模型：

```java
try {
    // ① 正常执行的代码
} catch (SpecificException e) {
    // ② 如果 ① 抛出了匹配的异常,执行这里
} catch (AnotherException e) {
    // ③ 多个 catch 按声明顺序匹配,匹配到一个就停
} finally {
    // ④ 无论 ① 是否抛异常、是否被 ② 或 ③ 捕获,
    // 都会执行这里(几乎"一定",特例下面讲)
}
// ⑤ 如果异常被 catch 完全处理了,继续往下执行
```

其中，执行流程有几种情况：

|情况|执行顺序|
| ------------------------------------| ----------------------------------------|
|try 正常完成|① → ④ → ⑤|
|try 抛异常,catch 匹配,catch 正常完成|① (部分) → ② → ④ → ⑤|
|try 抛异常,catch 匹配,catch 又抛异常|① (部分) → ② (部分) → ④ → 异常上抛|
|try 抛异常,无 catch 匹配|① (部分) → ④ → 异常上抛|

记住一个核心原则：finally 块的设计意图是无论如何都要执行的清理代码，所以 Java 会想尽办法保证它执行。

## 多 catch 的匹配规则

多个 catch 块的匹配规则非常简单，但是有一个必须要记住的约束条件：

```java
public class MultiCatchDemo {
    static void demo() {
        try {
            riskyOp();
        } catch (FileNotFoundException e) {  // ① 子类异常必须在前
            System.out.println("文件不存在");
        } catch (IOException e) {            // ② 父类异常在后
            System.out.println("其他 IO 错误");
        } catch (Exception e) {              // ③ 更宽泛的在最后
            System.out.println("兜底");
        }
        // 如果把顺序反过来,父类写前面,子类写后面 —— 编译错误!
        // 因为子类 catch 永远不可能被执行到 (被父类截胡了)
    }
}
```

规则就是：从上到下匹配，匹配到第一个就停。所以子类必须写在父类前面，否则编译器直接报 `unreachable code`。

---

另外，Java 7 之后还引入了 multi-catch 语法，用 `|` 把多个异常合并起来：

```java
try {
    riskyOp();
} catch (IOException | SQLException e) {  // 一个 catch 处理两种异常
    // 注意:e 在这里的类型是 IOException 和 SQLException 的最近公共父类
    // 也就是 Exception。所以你只能调用 Exception 上的方法
    logger.error("操作失败", e);
}
```

这个语法的限制是里面的几个异常不能有继承关系，否则会编译错误，因为子类直接被父类包含了，写出来纯属多余。

## finally 一定会执行吗

这是面试经典问题，标准答案是<u>几乎一定</u>，但是有几个经典的例外：

```java
public class FinallyAlwaysRuns {
    // 情况 1:try 里调用 System.exit() —— finally 不执行
    static void case1() {
        try {
            System.exit(0);  // JVM 直接终止,finally 没机会跑
        } finally {
            System.out.println("不会打印");
        }
    }

    // 情况 2:try 所在的线程被强制杀死 —— finally 不执行
    // (比如 Thread.stop() 这种已废弃的方法,或者外部 kill -9 进程)

    // 情况 3:try 里有死循环或死锁 —— finally 永远等不到机会
    static void case3() {
        try {
            while (true) { }  // 永远跑不到 finally
        } finally {
            System.out.println("不会打印");
        }
    }

    // 情况 4:JVM 崩溃(比如硬件故障、Error 导致 JVM 退出)
    // finally 也不执行
}
```

除了这几种灾难性场景，finally 都会执行。包括 try 里面的 return、try 里面抛出异常、catch 里面 return、catch 里面抛出异常等等，都会先把 finally 跑完再走。

## finally 中的 return

这是最为反直觉的一个部分，我们可以写下面的这样的代码：

```java
package com.lc.main;


public class Demo {
    public static void main(String[] args) {
        System.out.println(test1());
    }

    public static int test1() {
        try {
            return 1;
        } finally {
            System.out.println("Finally 执行了");
        }
    }

    /*
     * Finally 执行了
     * 1
     */
}
```

可以看到，即便 return 了 1，下面的 finally 仍然执行了！

这里的关键机制为：try 中的 return 不是立刻返回，而是先把返回值算好，放在一边，再去执行 finally，然后才是真正的返回。

---

或者更加刁钻一点的角度：

```java
package com.lc.main;


public class Demo {
    public static void main(String[] args) {
        System.out.println(test());// 2
    }

    public static int test() {
        try {
            return 1;
        } finally {
            return 2;
        }
    }
}
```

这个是因为：finally 里面的 return 会覆盖 try 中的 return，因为 finally 的 return 直接结束了整个方法，try 的那个放在一边的返回值就直接被丢弃了。

---

再来一个：

```java
package com.lc.main;


public class Demo {
    public static void main(String[] args) {
        System.out.println(test()); // 42
    }

    public static int test() {
        try {
            throw new RuntimeException("出错了");
        } finally {
            return 42;
        }
    }
}
```

看起来，我们的程序应该会至少报错，然后输出一个 42，但是实际上，运行以后，什么报错都没有发生！

这是因为：finally 中的 return 会吞掉 try 中抛出的异常，这是非常严重的反模式：异常凭空消失了，bug 永远找不到。

---

再来一个最迷惑的：

```java
package com.lc.main;


public class Demo {
    public static void main(String[] args) {
        System.out.println(test()); // 1
    }

    public static int test() {
        int x = 1;
        try {
            return x;
        } finally {
            x = 100;
        }
    }
}
```

对于基本数据类型，return 会把当前的值复制一份作为返回值，finally 里改变原变量没用，但是对于引用数据类型，情况就不一样了：

```java
package com.lc.main;


import java.util.ArrayList;
import java.util.List;

public class Demo {
    public static void main(String[] args) {
        System.out.println(test()); // [1, 2]
    }

    public static List<Integer> test() {
        List<Integer> list = new ArrayList<>();
        list.add(1);
        try {
            return list;
        } finally {
            list.add(2);
        }
    }
}
```

可以看到，这里输出的东西是 `[1, 2]`，这个区别不是异常机制的特殊行为，而是 Java 值传递引用的一般规则。

由于很多人没有意识到 finally 在 return 之后还会执行，所以经常被这个组合搞晕。

## 异常覆盖

```java
public static void demo() {
    try {
        throw new RuntimeException("A");
    } catch (RuntimeException e) {
        throw new RuntimeException("B");
    } finally {
        throw new RuntimeException("C");
    }
}
// 上层最终收到的是: RuntimeException("C")
// 异常 A 和 B 都消失了
```

finally 中抛出的异常，会覆盖 try、catch 中抛出的异常，这又是一个异常凭空消失的经典场景。

正因为这两个反模式危害太大，业界共识是：finally 里面只做清理，不要 return，也不要抛出异常。

## 常见误解

需要注意如下内容：

1. 在 finally 里写 return，前面说了，会吞调异常和原本的返回值；IDE 其实会直接警告，千万不要忽略
2. 在 finally 里调用可能抛出异常的方法，且不 try-catch，比如 `finally { fileStream.close(); }`​，这个 `close()`​ 自己也可能抛出 IOException，如果不处理，仍然会覆盖掉原始异常。这正是 `try-with-resources` 要解决的问题
3. try 中的 return 其实不会立刻返回，还需要等待 finally 执行，try-return 知识把返回值算好，finally 还是要跑
4. catch 顺序牢记，父类写前面，子类写后面，会编译错误
5. catch 里直接 `e.printStackTrace()` 就当处理完了，这不算处理，只是打印。打印后照常，可能进入一个不该进入的分支
6. try 中返回 obj，如果在 finally 修改 obj 的字段，会影响调用方拿到的对象，因为返回的是引用
