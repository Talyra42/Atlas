## Swagger 是什么

当我们写完了一堆的 RESTful 接口之后，前端同事或者是自己需要测试，一般需要 APIFox 之类的，手动敲 URL。

接口一旦变多，这个过程就变得非常痛苦了，可能会出现参数记不住、路径搞混、返回结构不清晰的各种问题。

Swagger 就是用来解决这个问题的，它能够自动扫描 Controller，生成一个可交互的 API 文档页面，在浏览器里面就可以直接看到所有接口的路径、参数、返回值，甚至可以直接请求。

这里需要弄明白几个名字：

- OpenAPI：一套描述 RESTful API 的规范，本质是一份 JSON 格式的说明书
- Swagger：最早实现 OpenAPI 规范的工具集
- SpringDoc OpenAPI：目前 Spring Boot 生态中最主流的集成库，替代了老旧的 springfox

现在的项目用的基本上都是 SpringDoc。

## 集成到 Spring Boot

只需要一步，加上依赖就行：

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.8.8</version>
</dependency>
```

没有额外的配置了，Spring Boot 会自动装配，启动项目以后访问：

```txt
http://localhost:8080/swagger-ui/index.html
```

> [!tip]
> 如果启用了 JWT 认证之类的东西，这个页面也是需要鉴权的，所以需要开放权限：
>
> ```java
> auth
> .requestMatchers("/swagger-ui/**").permitAll()
> .requestMatchers("/v3/api-docs/**").permitAll()
> .requestMatchers("/swagger-ui.html").permitAll()
> ```
>
> 如果没有开放，访问就会直接 403

就可以直接看到这个页面了，比如：

![image](../../../../../_attachments/image-20260406174143-5royvh1.png)

可以看到，所有的被 `@RestController` 标注的接口都直接展示在这里了。

## 基础配置

如果我们需要自定义文档的标题、描述、版本号之类的信息，可以创建一个配置类，比如 `OpenApiConfig.java`：

```java
package com.example.config;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class OpenApiConfig {
    @Bean
    public OpenAPI openAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("这是自定义标题")
                        .description("这是一个自定义描述")
                        .version("6.6.6 Alpha"));
    }
}
```

随后重启项目，刷新网页，就可以看到变化了：

![image](../../../../../_attachments/image-20260406174411-ejq5em5.png)

这就是 Swagger API 文档的基础使用方法。
