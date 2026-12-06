从简单到复杂，我们过一遍所有常用的注解！

## `@Getter`​ 与 `@Setter`

### 基础使用

最简单的两个注解，对应了我们手写的 Getter 和 Setter，例如：

```java
package com.kaede.pojo;

import lombok.Getter;
import lombok.Setter;

public class User {
    @Getter
    private Long id;

    @Getter
    @Setter
    private String name;

    @Setter
    private String email;
}
```

这段代码等效于给 ID 写了一个 getter，给 name 都写，给 email 只有 setter 方法。

### 类级 & 属性级

这个注解不仅仅可以写在字段上，也可以写在类上，例如：

```java
package com.kaede.pojo;

import lombok.AccessLevel;
import lombok.Getter;
import lombok.Setter;

@Setter // 所有字段生成 Setter
@Getter // 所有字段生成 Getter
public class User {
    // 覆盖字段 不生成Setter，则只生成Getter
    @Setter(AccessLevel.NONE)
    private Long id;
    private String name;
    private String email;
}
```

如上，存在覆盖机制，这个时候 id 的 setter 就没了：

![image](../../../../_attachments/image-20260316135019-l0lu8d9.png)

这样就可以方便的管理不同的权限，其中的访问控制还有下面这些：

```java
public class Demo {
    @Getter(AccessLevel.PUBLIC)    // public getId() 默认值
    private Long id;

    @Getter(AccessLevel.PROTECTED) // protected getName()
    private String name;

    @Getter(AccessLevel.PACKAGE)   // 包访问级别
    private String internal;

    @Getter(AccessLevel.PRIVATE)   // private getSecret()
    private String secret;

    @Getter(AccessLevel.NONE)      // 不生成 getter，常用于覆盖类级别注解
    private String ignored;
}
```

### 懒加载

如果我们的一个字段是连接数据库这种耗时大、消耗大的操作，则可以设置一个懒加载。

```java
package com.kaede.pojo;

import lombok.Getter;

import java.util.List;

public class HeavyResource {
    // 第一次调用 getData() 时才计算，之后缓存结果
    @Getter(lazy = true)
    private final List<String> data = loadFromDatabase();

    private List<String> loadFromDatabase() {
        // 假设这里是耗时操作
        return List.of("a", "b", "c");
    }
}
```

第一次调用 `getData()` 时才计算，之后缓存结果。

## `@ToString`

如果没有这个， 直接打印对象会输出地址；为了好看，我们一般会重载对象的 toString 方法。

当然，Lombok 也提供了注解，可以直接生成人类可读的字符串：

```java
package com.kaede.pojo;

import lombok.AccessLevel;
import lombok.Getter;
import lombok.Setter;
import lombok.ToString;

@Setter
@Getter
@ToString
public class User {
    @Setter(AccessLevel.NONE)
    private Long id;
    private String name;
    private String email;
}
```

输出就可以得到：

```java
import com.kaede.pojo.User;
import org.junit.jupiter.api.Test;

public class MyTest {
    @Test
    public void test() {
        User user = new User();
        System.out.println(user); // User(id=null, name=null, email=null)
    }
}
```

---

另外，如果我们的对象有一些字段不想要展示出来，比如用户的密码，我们也可以给注解传参：

```java
package com.kaede.pojo;

import lombok.AccessLevel;
import lombok.Getter;
import lombok.Setter;
import lombok.ToString;

@Setter
@Getter
@ToString(exclude = {"password"})
public class User {
    @Setter(AccessLevel.NONE)
    private Long id;
    private String name;
    private String email;
    private String password;
}
```

输出中就不会出现对应的密码字段了。

> [!tip]
> 实际工作中，类似于 token、密码、信用卡号等等信息，我们一般都会进行排除。

## `@EqualsAndHashCode`

### 基础使用

Java 里每个对象都继承自 Object，Object 默认的 equals 是比较内存值，hashCode 是基于内存地址生成的，这通常意味着：

```java
User u1 = new User(1L, "张三");
User u2 = new User(1L, "张三");

System.out.println(u1 == u2);        // false（不同对象）
System.out.println(u1.equals(u2));   // false（默认比内存地址）
```

但是业务上，我们通常认为这两个是同一个用户，所以需要重写 equals，而 `@EqualsAndHashCode` 就是做这个事情的。

当然，由于重写 equals 就必须重写 hashCode，所以这个注解有一个 `And` 并列。

### 仅比较部分字段

默认来说，它会对所有的字段进行比较：

```java
@EqualsAndHashCode
public class User {
    private Long id;
    private String name;
    private String email;
}
```

如果我们仅仅需要根据其中的一个或部分字段进行比较，则可以设置仅仅考虑 Include 的，并且对字段设置：

```java
package com.kaede.pojo;

import lombok.*;

@EqualsAndHashCode(onlyExplicitlyIncluded = true)
public class User {
    @EqualsAndHashCode.Include
    private Long id;
    private String name;
    private String email;
}
```

这个时候，只要 ID 一样，我们就认为两个对象是同一个对象，equals 返回 true。

### 排除部分字段

对应的，我们可以排除部分字段，比如排除更新时间这种没有必要的字段：

```java
package com.kaede.pojo;

import lombok.*;

import java.util.Date;

@EqualsAndHashCode(exclude = {"updateTime", "createTime"})
public class User {
    private Long id;
    private String name;
    private String email;
    private Date updateTime;
    private Date createTime;
}
```

不过需要注意，它==不能==和 Include 一起使用。

### 继承

假如有一个父类，其子类继承后，就算子类有自己的字段，比较的时候仍然为 true。

这个时候需要设置 callSuper，父类还是不用动：

```java
@EqualsAndHashCode
public class Animal {
  private String name;
}
```

子类需要设置调用父类：

```java
@EqualsAndHashCode(callSuper = true)
public class Dog extends Animal {
  private String breed;
}
```

## 三种构造器

其实就是构造方法，这里分为三个：

- `@NoArgsConstructor`：框架需要先创建空对象时可以使用无参
- `@RequiredArgsConstructor`：强制必填字段在构造时传入，避免对象处于半初始化状态
- `@AllArgsConstructor`：快速用一行代码构建完整对象

三种构造器可以叠加使用，互不冲突。

## `@Data`

最常用的注解，如果对一个类使用了这个注解，相当于同时使用了：

- `@Getter`
- `@Setter`
- `@ToString`
- `@EqualsAndHashCode`
- `@RequiredArgsConstructor`

可以直接快速的对一个类进行完整的修饰，例如：

```java
package com.kaede.pojo;

import lombok.*;

@Data
public class User {
    private Long id;
    private String name;
    private String email;
}
```

这个时候，我们可以直接使用对应字段的 getter 和 setter 方法，以及 toString 以及各种比较方式。

但是，使用的时候需要注意：

1. 有继承关系的时候，`@Data`​ 的 equals 不包含父类字段，这个时候需要增加一个 `callSuper`
2. JPA 实体类慎用 `@Data`，因为 equals 和 hashCode 会基于所有字段，可能导致懒加载字段的意外加载
3. 循环引用会导致 `toString`​ 移除，比如 `Order`​ 包含 `List<Item>`​，`Item`​ 又引用了 `Order`。

## `@Value`

它是 `@Data`​ 的不可变版本，所有的字段都自动变为 `private final`，仅仅生成对应的 getter，没有 setter。

```java
package com.kaede.pojo;

import lombok.*;

@Value
public class User {
    // 自动private，所以这里可以省略
    Long id;
    String name;
    String email;
}
```

相当于修饰了一个常量。
