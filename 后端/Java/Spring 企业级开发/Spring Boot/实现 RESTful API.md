## 什么是 RESTful API

其实就是一种规范而已，比如 POST、GET、PUT、DELETE 这些请求。

我们的接口路径可以是同一个，不过请求的方法不同而已，而不是修改的路径为 `/user/edit`​，增加是 `/user/add`。

这可以让我们使用名字作为请求路径，很好看易懂。

## GET

### 无参 GET

这里需要使用一个 `GetMapping` 注解，就可以实现 GET 请求了。

```java
package com.kaede.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
@RequestMapping("/user")
public class SpringBootTestApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootTestApplication.class, args);
    }

    // GET 请求
    @GetMapping
    public String index() {
        return "Get Method with no args";
    }
}
```

这里没有写路径，是因为以当前路径为准，实现 GET 请求。

按照上面的，其实就是 GET 请求 `/api/user` 路径，APIFox 请求一下试试：

![image](../../../../_attachments/image-20260313141039-y0dvkom.png)

### 有参 GET

#### 路径参数

上面的方法显然是没有参数的，我们也可以接收参数。

这里需要通过 GetMapping 对值进行标识：

```java
package com.kaede.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
@RequestMapping("/user")
public class SpringBootTestApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootTestApplication.class, args);
    }

    // 无参
    @GetMapping
    public String index() {
        return "Get Method with no args";
    }

    // 有参
    @GetMapping("/{id}")
    public String index(@PathVariable Long id) {
        return "Your ID is " + id;
    }
}
```

这样就可以通过路径参数来获取数据了：

![2602101620](../../../../_attachments/2602101620-20260313141500-60uqtay.gif)

同时可以看到，只要参数错误，也会出现对应的报错，方便前端排查。

#### 查询参数

类似于 `?id=xxx` 的路径请求，这种也可以实现，不过 GetMapping 里面就没有参数了：

```java
package com.kaede.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;

@SpringBootApplication
@RestController
@RequestMapping("/user")
public class SpringBootTestApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootTestApplication.class, args);
    }

    // 查询参数
    @GetMapping
    public String index(@RequestParam Long id, @RequestParam String name) {
        return "Hello " + name + ", Your id is " + id;
    }
}
```

接下来就可以通过查询参数传递数据啦：

![image](../../../../_attachments/image-20260313141900-vwvhm16.png)

## POST

一般来说，我们的 Post 请求，会接收前端传递的一个 JSON 数据，然后我们再进行解析，所以这里需要使用 RequestBody 注解。

参考 GetMapping，POST 请求自然就是 PostMapping 了，可以写出如下 Post 代码：

```java
package com.kaede.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@SpringBootApplication
@RestController
@RequestMapping("/user")
public class SpringBootTestApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootTestApplication.class, args);
    }

    // POST 请求
    @PostMapping
    public String save(@RequestBody Map<String, String> map) {
        return map.toString();
    }
}
```

访问的时候，就可以看到数据已经成功传递了：

![image](../../../../_attachments/image-20260313142426-yk71fvk.png)

## PUT

一般来说，PUT 请求是使用参数 +JSON 数据的形式，也就是上面两种混在一起；原理还是一样的：

```java
package com.kaede.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@SpringBootApplication
@RestController
@RequestMapping("/user")
public class SpringBootTestApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootTestApplication.class, args);
    }

    // PUT
    @PutMapping("/{id}")
    public String updateUser(@PathVariable Long id, @RequestBody Map<String, String> map) {
        return "{\"method\": \"PUT\", \"ID\": " + id + ", \"MAP\": \"" + map.toString() + "\"}";
    }
}
```

> [!note]
> 记录一下，其实就是使用 `@RequestBody`​ 注解来接收 Body 参数进行解析，然后使用 `@PathVariable` 接收路径参数。

这个时候访问，就可以看到结果了：

![image](../../../../_attachments/image-20260313142851-ymmgbc7.png)

混合参数其实都是这么传递的，只要混合在一起就行，SpringBoot 会自动帮我们进行处理。

## DELETE

同理，就是换成 DeleteMapping，然后还是可以获取各种类型的参数而已：

```java
package com.kaede.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;

@SpringBootApplication
@RestController
@RequestMapping("/user")
public class SpringBootTestApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootTestApplication.class, args);
    }

    // Delete
    @DeleteMapping("/{id}")
    public String updateUser(@PathVariable Long id) {
        return "You want to delete the user with id " + id;
    }
}
```

调用也是，只需要修改请求方法为 DELETE 就可以接收到了：

![image](../../../../_attachments/image-20260313143106-9u5kacj.png)
