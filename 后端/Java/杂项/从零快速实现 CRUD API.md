## 引言

为什么我要写这个呢，因为我有的时候不会一直写 Java 或者什么吧，为了可以在回来的时候快速上手，我记录一下一个快速起步的过程。

在这篇文章中，我会使用 SpringBoot + MyBatis 快速实现一个标准的 CRUD 流程。

考虑到我回来看的时候，应该是已经忘差不多了，我直接写的详细一些吧，应该会有大用处。

## 创建项目

可以直接使用 Spring 官方提供的在线工具：[start.spring.io](https://start.spring.io/)，进入以后，在右边选择三个框架：

- Spring Web
- MyBatis Framework
- MySQL Driver

![image](../../../_attachments/image-20260402160804-911cha6.png)

考虑到虽然现在 Gradle 之类的包管理器也很好用，但是我们最习惯的还是 Maven，所以这里记得选择 Maven 作为包管理器，并且下面的配置选择更加现代化的 YAML 配置方式。

选择完毕，点击 EXPLORE 即可，会下载一个压缩文件，也可以直接从这里快速开始：[quick-start-demo.zip](../../../_attachments/quick-start-demo-20260402160926-vp1xzd1.zip)。

随后使用 IDEA 打开，并且同步 Maven 依赖，让我们开始吧。

## 项目目标

我们的目标是实现一个简单的用户管理功能，对于用户 `User`：

- 类名：`User`
- 字段：`id`​（Long）、`name`​（String）、`age`（Integer）
- 不要手写 getter / setter

我们会使用其他的方式来快速实现这个类。

## 创建 User 实体类

考虑到我们不要手写 getter 和 setter，我们可以使用 Lombok 快速帮我们实现，首先在依赖里面添加一下：

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
</dependency>
```

这里的一个父包已经包含了 Lombok，所以这里我们不需要指定版本，设置后同步 Maven。

随后，我们回顾一下标准的 Java 项目格式：

```txt
com.example
├── controller    # 接收请求
├── service       # 业务逻辑
├── mapper        # 数据库操作
├── model         # 数据库实体类（对应表结构）
└── dto           # 数据传输对象（前端传进来 / 返回给前端的结构）
```

那么，我们的 `User.java`​ 就放在这个 `model` 中：

```java
package com.example.model;

import lombok.Data;

@Data
public class User {
    private Long id;
    private String name;
    private Integer age;
}
```

由于使用了 Lombok，所以代码量确实是非常少，Lombok 还是太好用了。

## 实现 UserMapper

什么是 Mapper 呢，其实就是一个接口，我们需要告诉 MyBatis 我们如何操作数据库，告诉它我们的 SQL 语句。

这里创建 mapper 包，然后创建 `UserMapper.java`，其中别忘了是一个接口：

```java
package com.example.mapper;

import com.example.model.User;
import org.apache.ibatis.annotations.Delete;
import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

import java.util.List;

@Mapper
public interface UserMapper {
    @Select("SELECT * FROM users WHERE id = #{id}")
    User findById(Long id);

    @Select("SELECT * FROM users")
    List<User> findAll();

    @Insert("INSERT INTO users(name, age) VALUES(#{name}, #{age})")
    void insert(User user);

    @Delete("DELETE FROM users WHERE id = #{id}")
    void deleteById(Long id);
}
```

其中有几个注意点：

1. 接口顶部写 `@Mapper`
2. 接口的方法字段前面不需要 public，因为默认就是 public
3. 方法上方需要添加对应的方法注解，查询就是 `@Select`​，插入就是 `@Insert`​，删除就是 `@Delete`
4. SQL 语句中，使用 `#{xxx}`，进一步防止 SQL 注入
5. 如果需要传入对象，SQL 语句中可以直接使用对象的字段，它会自动对应

但是到此，其实还没完，因为我们的 MyBatis 不知道去哪里寻找我们的 Mapper，这里需要给主程序添加一个注解：

```java
package com.example.demo;

import org.mybatis.spring.annotation.MapperScan;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@MapperScan("com.example.mapper")
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

这样，MyBatis 才会正常的寻找到我们的 Mapper。

## 实现 UserService

Service，简单说就是一个服务层，我们可以对上面的东西进行一个封装，将它封装为方法，毕竟上面的东西是接口。

这里创建 service 包，并且创建 `UserService.java`：

```java
package com.example.service;

import com.example.mapper.UserMapper;
import com.example.model.User;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
@RequiredArgsConstructor
public class UserService {
    private final UserMapper userMapper;

    public User findById(Long id) {
        return userMapper.findById(id);
    }

    public List<User> findAll() {
        return userMapper.findAll();
    }

    public void insert(User user) {
        userMapper.insert(user);
    }

    public void deleteById(Long id) {
        userMapper.deleteById(id);
    }
}
```

这里面，顶部使用了 Lombok 的 `@RequiredArgsConstructor`​，自动注入 userMapper，另外注意这里的 userMapper 是 `private final` 的，防止外部修改。

下面的方法就不多说了，就是正常的创建（建议和 interface 的方法名保持一致，方便后期维护）

## 实现 UserController

最后的一层啦，和 UserService 的思想差不多，其实也算是封装。

不过这里我们一定记住，我们写的是前后端分离项目，所以需要使用 `@RestController`​ + `@RequestMapping` 来设置请求。

后面还是一样，四个方法对应前面的四个 Service，创建 `UserController.java`：

```java
package com.example.controller;

import com.example.model.User;
import com.example.service.UserService;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {
    private final UserService userService;

    @GetMapping("{id}")
    public User findById(@PathVariable Long id) {
        return userService.findById(id);
    }

    @GetMapping()
    public List<User> findAll() {
        return userService.findAll();
    }

    @PostMapping()
    public void insert(@RequestBody User user) {
        userService.insert(user);
    }

    @DeleteMapping("{id}")
    public void deleteById(@PathVariable Long id) {
        userService.deleteById(id);
    }
}
```

同理，这里使用自动注入，注入 userService。

这里还有几个注意点：

1. 路径参数通过 `{}`​ 包裹起来，然后在方法参数中，通过 `@PathVariable` 进行获取
2. `@GetMapping`​ 之类的注解中，不要随便写 `@GetMapping("/")`​，这会导致无法通过 `/api/users`​ 访问（404），而是必须 `/api/users/` 访问
3. 一定记得 `@RequiredArgsConstructor`，不然无法正常使用

---

另外，和前面配置 Mapper 一样，我们的 Spring Boot 并不知道我们的这个 Controller，我们需要告诉主程序。

这里给主程序再增加一个注解：

```java
package com.example.demo;

import org.mybatis.spring.annotation.MapperScan;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication(scanBasePackages = "com.example")
@MapperScan("com.example.mapper")
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

这样，他就会正常的获取这个 Controller 了。

## 配置数据库

还记得前面我们写的 users 表吗，我们现在其实连数据库都没有呢，这里需要修改默认的配置文件，增加如下配置：

```yml
spring:
  application:
    name: demo
  datasource:
    url: jdbc:mysql://localhost:3306/users?useSSL=false&serverTimezone=UTC
    username: root
    password: root
  mybatis:
    configuration:
      map-underscore-to-camel-case: true
```

最重要的是 `datasource` 字段，别的删掉问题不大。

---

这里我使用的是本地的数据库，所以我可以直接链接本地数据库，并且创建表：

```sql
CREATE DATABASE IF NOT EXISTS users;

USE users;

CREATE TABLE users (
    id   BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50)  NOT NULL,
    age  INT          NOT NULL
);
```

至此，我们的代码就写完了，可以启动服务，在 APIFox 或者浏览器中请求一下 `localhost:8080/api/users` 获取所有用户信息。

当然，默认是空的，调用创建的接口，然后再调用就有东西了：

![image](../../../_attachments/image-20260402162934-s2d1far.png)

至此，我们就实现了从啥都不会，到独立写出一个完整的 CRUD API 了，并且全部跑通！
