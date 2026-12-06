## 如何区分

`throw`​ 和 `throws` 长得几乎一摸一样，只差一个字母，但是它们做的事情完全不同，初学者经常混用，面试也爱拿这个考察；其实只需要理解了它们处于代码的不同为止，就再也不会被搞错。

一句话区分：

- `throw` 是语句，写在方法体里面，意思是这行代码主动抛出一个异常对象
- `throws` 是方法签名的一部分，写在方法名后面，意思是这个方法可能会抛出某种异常，调用方注意

一个动作，一个声明；一个运行时，一个编译时。

## throw 主动抛出异常

`throw` 的左右是在某一行立刻抛出一个异常对象，把后续代码的执行权交给异常机制（沿着调用栈向上跳转，找到 catch 块）。

```java
public class ThrowDemo {
    // 典型场景一：参数校验失败
    public static int divide(int a, int b) {
        if (b == 0) {
            throw new ArithmeticException("除数不能为零");
            // ↑ throw 后面跟一个 Throwable 对象(通常用 new 创建)
        }
        return a / b;
        // throw 之后,return 这一行就执行不到了
        // 控制流已经"跳走"了
    }

    // 典型场景二：把外部错误转成业务异常
    public static User loadUser(long id) {
        User u = db.findById(id);
        if (u == null) {
            throw new UserNotFoundException("用户不存在: id=" + id);
        }
        return u;
    }

    // 典型场景三：不可达代码 / 防御性编程
    public static String describe(Status s) {
        switch (s) {
            case ACTIVE:   return "激活";
            case INACTIVE: return "未激活";
            default:
                // 理论上枚举只有这两个值,但万一以后加了新值忘了改这里
                throw new IllegalStateException("未知状态: " + s);
        }
    }
}
```

注意几个关键点：

1. `throw`​ 后面只能跟 `Throwable` 或者其子类对象，不能 throw 字符串、数字之类的
2. 抛出的对象通常用 `new` 现场创建，但是理论上可以抛出一个事先存好的对象；只是这样做会丢失抛出为止的堆栈信息，不推荐
3. `throw` 之后的代码是不可达的，编译器直到这一点，所以不需要在之后写 return 代码

## throws 声明方法可能抛出异常

`throws` 是方法签名的一部分，写在方法名和参数列表之后，方法体之前。

它的作用是告诉编译器和调用方：这个方法可能向外抛出这些类型的异常。

```java
public class ThrowsDemo {
    // 声明可能抛出 IOException
    //                                            ↓ throws 关键字
    public static String readFile(String path) throws IOException {
        //                                               ↑ 异常类型(可以多个)
        return Files.readString(Paths.get(path));
        // Files.readString 本身抛 IOException(checked)
        // 我们没 catch,所以必须在签名里 throws,不然编译不过
    }

    // 可以声明多个异常，逗号分隔
    public static void doStuff() throws IOException, SQLException, ClassNotFoundException {
        // ...
    }

    // 可以声明父类异常，涵盖所有子类
    public static void doStuff2() throws Exception { // 兜底声明,但不推荐
        // ...
    }
}
```

关键点：

1. `throws` 只是声明可能性，不代表方法一定会抛出异常
2. 对 checked 异常，`throws` 是强制的，不 catch 就必须 throws，二选一
3. 对 unchecked 异常，`throws` 是可选的，可以写也可以不写，通常不写；但如果方法的 unchecked 异常对调用方很重要，写出来当文档也好
4. `throws` 声明不会产生异常，它只是一份契约，告诉调用方做好准备

## 对比表

对比一下 throw 和 throws：

|维度|throw|throws|
| ------------| ---------------------| ----------------------------|
|词性|动词(语句)|名词性修饰(方法签名的一部分)|
|位置|方法体内,某一行|方法签名上,参数列表之后|
|后面跟什么|一个 Throwable 对象|一个或多个异常**类型**|
|数量|一次只能抛一个|可以声明多个,逗号分隔|
|作用时机|运行时:立刻把异常抛出|编译期:声明契约|
|是否产生异常|是,真的抛出|否,只是声明可能性|
|是否可省略|不能(要抛就得写)|对 unchecked 可省略|
|典型用法|`throw new XxxException(...)`|`void m() throws XxxException`|

## 异常的传播路径

理解了 throw 和 throws，就可以看到一个异常完整的一生了：

```java
public class PropagationDemo {
    public static void main(String[] args) {
        try {
            level1();
        } catch (IOException e) {
            // 4. 最终在这里被捕获
            System.out.println("捕获到: " + e.getMessage());
            e.printStackTrace();
        }
    }

    static void level1() throws IOException {  // 3. 继续往上声明
        level2();
    }

    static void level2() throws IOException {  // 2. 没有 catch,必须 throws
        level3();
    }

    static void level3() throws IOException {
        throw new IOException("底层出错");      // 1. 异常诞生
    }
}
```

异常的传播规则为：

1. 从抛出点开始，沿着调用栈向上传播，跳过中间所有没有 catch 的方法
2. 中间的每个方法，如果它放行 checked 异常向上传递，就必须在签名里 throws（编译器强制的）
3. 一旦遇到一个类型匹配的 catch 块，传播就停止，异常被捕获
4. 如果一直传到 `main`​ 方法都没有 catch，JVM 就会调用默认的 `UncaughtExceptionHandler`，打印堆栈并终止线程

注意中间曾没有任何的 try-catch，它们只是其中的一个过程，这就是异常机制相比错误码最大的优势，中间层不需要为不属于自己职责的错误写代码。

## 重写方法时的异常约束

规则就一句话：子类重写父类方法时，声明的 checked 异常不能比父类更宽：

```java
class Parent {
    public void method() throws IOException {
        // 父类声明抛 IOException
    }
}

// ✅ 子类不抛任何异常 (更窄)
class Child1 extends Parent {
    @Override
    public void method() {
        // 不声明 throws,完全合法
    }
}

// ✅ 子类抛父类异常的子类 (更窄)
class Child2 extends Parent {
    @Override
    public void method() throws FileNotFoundException {  // FileNotFoundException 是 IOException 的子类
        // 合法
    }
}

// ✅ 子类抛同样的异常
class Child3 extends Parent {
    @Override
    public void method() throws IOException {
        // 合法
    }
}

// ❌ 子类抛父类异常的父类 (更宽)
class Child4 extends Parent {
    @Override
    public void method() throws Exception {  // Exception 比 IOException 更宽
        // 编译错误!
    }
}

// ❌ 子类抛父类没有声明的 checked 异常
class Child5 extends Parent {
    @Override
    public void method() throws SQLException {  // SQLException 与 IOException 没有继承关系
        // 编译错误!
    }
}
```

这是里氏替换原则在异常上的体现：既然子类对象应该能在任何使用父类的地方替换，那么它的行为就不应该比父类更加出格。

注意：这条规则只对 checked 异常有效，子类可以随便抛出任何 unchecked 异常，父类也不会管（因为 unchecked 异常本来就不在契约内）。

```java
class Parent {
    public void method() {
        // 父类没声明任何异常
    }
}

class Child extends Parent {
    @Override
    public void method() {
        throw new RuntimeException("随便抛");  // ✅ unchecked 不受约束
    }
}
```

## 常见误解

还是整理一下常见的误解：

1. 把 throw 写为 throws 或者反过来，IDE 会报错，但是语义错误一定要分清楚，throw 是动词，throws 是声明
2. 在 throws 后面写的是对象，而不是类型
3. 不要以为 `throws Exception` 是好的兜底，这是反模式，相当于什么都没说
4. 重写方法时不小心扩大了异常范围
5. 在构造方法里 throws，需要注意，一旦抛出错误，那么这个对象就是不成立的
6. throw 一个异常时，堆栈信息是在 `new XxxException()` 时填充的，不是在 throw 时，所以不建议提前创建异常对象
7. throws 声明的异常不会影响方法的返回值类型或参数列表，所以不能用 throws 区分重载
