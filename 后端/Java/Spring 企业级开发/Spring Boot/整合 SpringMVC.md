## 引言

之前我们还需要手动的设置 Servlet 之类的东西，但是代码量太多了，没有必要。

于是我们学习了 SpringMVC，这个时候我们还需要写一些配置文件，仍然有点麻烦。

到了现在，我们学习 SpringBoot，我们已经可以完全不写注解了。

## 快速上手

### 添加依赖

为了使用 SpringMVC，自然需要添加对应的依赖，这里直接修改 `pom.xml`，增加依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

> [!tip]
> 这里没有版本，是因为当前项目的父项目已经进行了管理，这里只要使用就会自动使用的。
>
> 这成功的防止了版本号引发的冲突问题

### 创建 API

随后就可以直接添加了，现在啥配置都不需要写，直接在启动类写一个注解即可：

```java
package com.kaede.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController // 增加一个注解
public class SpringBootTestApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootTestApplication.class, args);
    }
}
```

这里注意：

- RestController 返回的东西都是 JSON 格式的，适合前后端分离的项目
- Controller 可以返回更多的类型

反正前后端分离用 RestController，否则使用 Controller。

接下来，我们需要创建一个方法：

```java
package com.kaede.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController // 增加一个注解
public class SpringBootTestApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootTestApplication.class, args);
    }

    @RequestMapping("/hello")
    public String hello() {
        return "Hello World";
    }
}
```

这里为了能够和网络有关联，所以增加一个 `RequestMapping`​ 注解，这里的意思就是访问 `/hello`，就会执行这个方法。

启动项目后，直接访问 8080 端口的 hello 路径，就可以看到返回的值了：

![image](../../../../_attachments/image-20260313135512-1g55zp0.png)

### 增加 API 前缀

如果这个时候，我们希望一个类里面的所有路由，前面再增加一个字符串，比如我希望 User 这个类访问的时候，前面增加一个 `/user`​，最后变成 `/user/hello`，则还是使用这个注解，不过给类添加就好。

```java
package com.kaede.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
@RequestMapping("/user")
public class SpringBootTestApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootTestApplication.class, args);
    }

    @RequestMapping("/hello")
    public String hello() {
        return "Hello World";
    }
}
```

重启项目，现在访问原来的 hello 就不行了，需要访问 `/user/hello`：

![image](../../../../_attachments/image-20260313135808-9sogo8y.png)

### 全局增加 API 前缀

比如说，我们希望所有的 API，前面都增加一个前缀，我们肯定不能一个个类去设置，自然也是有方法的。

这里我们一般在配置文件进行配置，修改 yml 文件：

```yml
server:
  servlet:
    context-path: /api
```

这个时候重启项目，访问的时候就必须再增加一个 api 前缀了。

![image](../../../../_attachments/image-20260313140133-6xpz16l.png)

### 修改项目端口

既然我们都修改配置文件了，那么直接记录一下如何修改端口。

端口自然是 server 的工作，所以在 server 配置：

```yml
server:
  servlet:
    # 自定义全局前缀
    context-path: /api

  # 自定义端口
  port: 90
```

现在访问就需要通过 90 端口了（如果端口没有被占用的话）：

![image](../../../../_attachments/image-20260313140335-0f8jr8d.png)
