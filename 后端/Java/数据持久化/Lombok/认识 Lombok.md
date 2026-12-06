## 为什么需要 Lombok

之前我们写一个 POJO 类，一般需要写下面这些：

```java
package com.kaede.pojo;

public class User {
    private Long id;
    private String name;
    private String email;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    @Override
    public String toString() {
        return "User{" +
                "id=" + id +
                ", name='" + name + '\'' +
                ", email='" + email + '\'' +
                '}';
    }
}
```

虽然说可以 Alt + Insert 快速插入，但是每次都要写还是非常麻烦的。

而如果我们使用 Lombok，则可以简化到下面这些代码：

```java
package com.kaede.pojo;

import lombok.Data;

@Data
public class User {
    private Long id;
    private String name;
    private String email;
}
```

这就是为什么我们要学习 Lombok。

## Lombok 工作原理

理解原理非常重要；首先明确，Lombok 不是运行时框架，而是编译时框架。

整体执行流程如下：

```mermaid
graph LR
a[包含注解的 Java 源代码]
b[Javac 生成 AST]
c[APT 注解处理器，Lombok 介入且注入 getter/setter]
d[字节码文件]
a --> b
b --> c
c --> d
```

总结一下：

- Lombok 仅仅在编译阶段起作用，生产环境不需要打包它的 jar 文件。
- Lombok 修改的是 AST，最后生成的代码和我们自己写的是一样的。

## 安装与配置

这里还是使用 Maven 进行安装：

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.42</version>
    <!--仅编译时-->
    <scope>provided</scope>
</dependency>
```

另外使用 IDEA 的时候，一定记得开启一下注解支持，否则可能有问题：

![image](../../../../_attachments/image-20260316093105-ugz5nq6.png)

这样就安装好啦。

## 第一个 Lombok 程序

还是以上面的那个 User 为例，这里直接编写测试代码：

```java
import com.kaede.pojo.User;
import org.junit.jupiter.api.Test;

public class MyTest {
    @Test
    public void test() {
        User user = new User();

        // 没有手动写方法，但仍然可以调用
        user.setId(666896411L);
        user.setName("Lc");
        user.setEmail("kaedeshimizu@qq.com");

        // 也可以直接输出
        System.out.println(user); // User(id=666896411, name=Lc, email=kaedeshimizu@qq.com)
    }
}
```

虽然没有定义这些方法，但是仍然可以使用，这就是 Lombok。

## Lombok 配置文件

可以在项目根目录创建一个 `lombok.config` 作为配置文件。

虽然用的很少，但是可以了解一下其中的配置方法：

```properties
# 禁止在生成的代码中加 @Generated 注解（某些代码覆盖率工具需要此配置）
lombok.addLombokGeneratedAnnotation = true

# 禁用某个注解（团队统一规范用，比如不允许用 @Data）
# lombok.data.flagUsage = error

# 让 @Builder.toBuilder 默认开启
# lombok.builder.toBuilder = true

# 配置向上传播（子目录继承父目录配置）
config.stopBubbling = true
```

纯了解就行。
