## 为什么需要 Knife4j

Swagger UI 虽然能用，但是体验上存在一些问题：

- 界面朴素，接口多了以后找起来麻烦
- 没有接口搜索功能
- 不能离线导出文档
- 中文支持一般

Knife4j 是国内开发者基于 OpenAPI 规范做的增强 UI，本质上它不改变底层逻辑，之前的所有 SpringDoc 依赖、注解之类的全部照用，Knife4j 只是换了一个更加强大的前端界面，并且加入了一些实用功能。

## 集成 Knife4j

只需要把之前的依赖直接替换为 Knife4j 的依赖就好，它内部包含了 Spring Doc，不需要重复引入：

```xml
<dependency>
    <groupId>com.github.xiaoymin</groupId>
    <artifactId>knife4j-openapi3-jakarta-spring-boot-starter</artifactId>
    <version>4.5.0</version>
</dependency>
```

随后重启项目，这个时候访问：

```txt
http://localhost:8080/doc.html
```

就可以看到一个全新的页面了！

> [!tip]
> 别放了放行路径，这里的路径有：`"/doc.html", "/webjars/**", "/v3/api-docs/**", "/swagger-ui.html"`。

![image](../../../../../_attachments/image-20260406182245-raq50sr.png)

可以看到，它多了很多新东西：

- 左边的导航栏，所有的接口都按照 Tag 进行了分组，树状图展示
- 顶部有搜索框，可以直接快速搜索某个接口
- 和 Swagger 一样可以调试，但是体验更好，支持请求头全局设置
- 支持离线文档导出，更加方便

这就是 Knife4j 的好处。

## 常用配置

我们可以在 `application.yml` 中做一些定制：

```yml
knife4j:
  enable: true
  setting:
    language: zh_cn                    # 界面语言设为中文
    swagger-model-name: 实体类列表       # 底部模型区域的标题
```

又或者是在生产环境，我们需要关闭这个 API 文档，防止 API 泄漏：

```yml
# application-prod.yml
knife4j:
  production: true    # 开启后访问 doc.html 会返回 403
```

又或者，我们的接口太多了，那么可以对接口按照模块进行分组，让文档更加清晰：

```java
@Configuration
public class OpenApiConfig {

    @Bean
    public GroupedOpenApi userApi() {
        return GroupedOpenApi.builder()
                .group("用户模块")
                .pathsToMatch("/user/**")
                .build();
    }

    @Bean
    public GroupedOpenApi orderApi() {
        return GroupedOpenApi.builder()
                .group("订单模块")
                .pathsToMatch("/order/**")
                .build();
    }
}
```

至此，Knife4j 的使用差不多就是这些啦。
