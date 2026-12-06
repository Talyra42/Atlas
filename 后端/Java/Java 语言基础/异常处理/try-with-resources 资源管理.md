## 为什么需要它

假如，我们在一个 try-catch-finally 语句中，最后我们需要 `close()` 文件，这个时候 finally 会抛出异常，导致覆盖原始异常。

这听起来很抽象，我们可以看看 Java 7 之前真正符合规范的资源关闭代码，比如读取文件的第一行：

```java
// Java 6 时代的"标准范式"
public static String readFirstLine(String path) throws IOException {
    BufferedReader reader = null;
    try {
        reader = new BufferedReader(new FileReader(path));
        return reader.readLine();
    } finally {
        if (reader != null) { // 必须判空,因为 new 可能在赋值前就抛异常
            try {
                reader.close(); // close 自己也抛 IOException,必须再套一层 try
            } catch (IOException e) {
                // 这里通常只能记日志,因为如果 rethrow 会覆盖原始异常
            }
        }
    }
}
```

其实这里真正的业务只有两行，清理代码占了 8 行，而且这里还有几个隐藏的问题。

### 异常覆盖

```java
// 简化版,看异常覆盖的问题
BufferedReader reader = new BufferedReader(new FileReader(path));
try {
    return reader.readLine();    // 假设这里抛了 IOException("读失败")
} finally {
    reader.close();              // 这里又抛了 IOException("关闭失败")
}
// 上层最终收到的是:IOException("关闭失败")
// "读失败" 这个真正的根因消失了
```

这就是上一篇文章说到的，finally 抛出异常导致覆盖原始异常，真正的原因直接消失了，留下了一个无关竟要的关闭错误，排查 bug 的时候根本不知道发生了什么。

### 嵌套地狱

如果我们需要打开两个资源，读取一个文件，然后写入到另外一个文件呢？

显然，这个代码量直接更大了：

```java
public static void copy(String src, String dst) throws IOException {
    InputStream in = null;
    OutputStream out = null;
    try {
        in = new FileInputStream(src);
        out = new FileOutputStream(dst);
        // ... 拷贝逻辑
    } finally {
        if (out != null) {
            try { out.close(); } catch (IOException e) { /* 忽略 */ }
        }
        if (in != null) {
            try { in.close(); } catch (IOException e) { /* 忽略 */ }
        }
    }
    // 而且要注意关闭顺序:后开的先关
}
```

每次多一个资源，就会多一层嵌套；很多开源项目里都出现过资源泄露的 Bug，不是因为程序员，而是因为这种写法太容易出问题了。

## try-with-resources 是什么

Java 7 引入了 `try-with-resources` 语法，核心思路就是让编译器帮助我们生成那些样板代码，现在写起来如下：

```java
public static String readFirstLine(String path) throws IOException {
    try (BufferedReader reader = new BufferedReader(new FileReader(path))) {
        return reader.readLine();
    }
    // 编译器会自动帮你生成:
    //   - finally 块
    //   - reader.close() 的调用
    //   - 异常抑制
}
```

多个资源也很简洁，适用分号分割：

```java
public static void copy(String src, String dst) throws IOException {
    try (InputStream in = new FileInputStream(src); OutputStream out = new FileOutputStream(dst)) {
        in.transferTo(out);
    }
    // 关闭顺序:与声明顺序相反,后声明的先关闭
    // 也就是先 close out,再 close in
}
```

## AutoCloseable 接口

`try-with-resources`​ 不是凭空的魔法，它依赖了一个接口：`java.lang.AutoCloseable`。

```java
public interface AutoCloseable {
    void close() throws Exception;
}
```

只有实现了 `AutoCloseable`​ 的类，才能用在 `try-with-resources` 的括号里面，Java 的标准库中，所有的 IO 流，JDBC 的各种东西，都实现了这个接口。

我们也可以让自己的类支持这个语法：

```java
public class DatabaseSession implements AutoCloseable {
    public DatabaseSession() {
        System.out.println("打开会话");
    }

    public void query(String sql) {
        System.out.println("执行: " + sql);
    }

    @Override
    public void close() {           // 不一定要 throws Exception,可以更窄
        System.out.println("关闭会话");
    }
}

// 使用:
try (DatabaseSession session = new DatabaseSession()) {
    session.query("SELECT * FROM users");
}
// 输出:
// 打开会话
// 执行: SELECT * FROM users
// 关闭会话
```

> [!tip]
> 类似于 Python 的魔术方法，如果忘了，可以回去看看，复习一下。

另外，还有一个更加古老的接口 `java.io.Closeable`​，它继承自 `AutoCloseable`​，区别是 `Closeable.close()`​，只声明 `throws IOException`。

设计自己的类时，只要不是 IO 资源，只需要实现这个即可。

## 异常抑制

这是 try-with-resources 最巧妙的设计，也是它真正解决异常覆盖问题的地方。

回到那个场景：try 里抛出异常，close 又抛出异常，那么 try-with-resources 是怎么处理的呢？

```java
package com.lc.main;


public class Demo {
    public static void main(String[] args) {
        try {
            try (Resource r = new Resource()) {
                r.use();
            }
        } catch (Exception e) {
            System.out.println("主异常：" + e.getMessage());

            // 遍历，获取所有的子异常
            for (Throwable throwable : e.getSuppressed()) {
                System.out.println("子异常：" + throwable.getMessage());
            }
        }
    }

    static class Resource implements AutoCloseable {
        public void use() {
            throw new RuntimeException("适用时出错");
        }

        @Override
        public void close() throws Exception {
            throw new RuntimeException("关闭时出错");
        }
    }

    /*
     * 主异常：适用时出错
     * 子异常：关闭时出错
     */
}
```

当 try 块和 close 都抛出异常的时候，try 块的异常作为其主异常上抛，close 的异常被附加到主异常上，通过 `getSuppressed()` 方法可以取出来，这样两个异常都不会丢失，而且根原因永远都是我们关系的那个。

这个时候可以看到，控制台输出了我们需要的东西。

## 对比表

直接对比一下之前的写法：

|维度|传统 try-finally|try-with-resources|
| ---------| ------------------------| -------------------------|
|代码量|多(8 行清理样板)|少(编译器自动生成)|
|资源关闭|手动 close,容易忘|自动 close,不会忘|
|多资源|嵌套或顺序难维护|用分号声明,自动按反序关闭|
|异常覆盖|close 异常会覆盖原始异常|close 异常被抑制,根因保留|
|接口要求|无|必须实现 `AutoCloseable`|
|Java 版本|任意|Java 7+|
|推荐程度|不再推荐|**现代 Java 的标准做法**|

## Java 9 的改进：已存在变量

Java 7 / 8 时代，try-with-resources 要求必须在括号里声明变量：

```java
// Java 7/8：即使资源已经存在，也得重新声明一个引用
Resource existing = getResource();
try (Resource r = existing) {  // 多此一举的赋值
    r.use();
}
```

Java 9 之后，允许直接使用已存在的 final 变量：

```java
// Java 9+ 直接用
Resource existing = getResource();
try (existing) {  // 简洁
    existing.use();
}
```

## 常见误解

还是总结一下常见的误解：

1. 认为 try-with-resources 不需要 catch：它只是自动处理 close，异常本身还是需要 catch 或者 throws，语法上依然是 `try (...) { ... } catch (...) { ... } finally { ... }` 的结构
2. 把不属于资源的对象塞入括号：括号里的东西必须是 AutoCloseable，不是任何对象都行；如果写一个 ArrayList 进去，编译错误
3. close 里抛出 InterruptedException 导致中断丢失：如果自定义资源在 close 时可能阻塞并被中断，要小心处理 InterruptedException，不要被抑制后忽略
4. 依赖 close 来执行业务逻辑：close 应该只做释放资源，不要在里面写业务逻辑，因为 close 抛出的异常会被抑制，业务错误就藏起来了
5. 资源关闭顺序是反序的：`try (A a = ...; B b = ...)` 后，先关闭 b，再关闭 a
6. 即使 try 块正常结束，close 也会调用并抛异常上抛：也就是说，就算 try 没事，close 出事了，方法也会抛出异常
7. 抑制异常不只是打印好看，更是标准 API

## 小结

那么，还是对本章内容进行一个小结吧！

1. 传统 try-finally 写资源管理有三大问题：样板代码多、容易忘记关闭、close 异常覆盖原始异常
2. try-with-resources 是 Java 7 引入的语法糖，编译器会自动生成 finally + close 的样板代码
3. 使用前提是资源类实现 AutoCloseable 接口
4. 多资源用分号分割，关闭顺序和声明顺序相反
5. 异常抑制机制：try 块的异常作为主异常，close 的异常被挂在主异常下，通过 `getSuppressed` 取出
6. Java 9+ 允许在括号里直接使用已经存在的 final 变量
7. 铁律：涉及资源的代码，一律使用 try-with-resources，不要再写传统 finally close 的样板
8. close 方法应该只做资源释放，不要在里面写业务逻辑或抛出业务异常
