## 纯注解 SSM 整合

当我们全部整合到一起的时候，最重要的就是 **父子容器。**

纯注解驱动的 SSM 项目中，通常有两个配置类，分别启动两个 IoC 容器：

- Spring 父容器：
  - 管辖范围：由 `@Configuration`​ 配合 `@ComponentScan`​ 扫描 `@Service`​ 和 `@Repository` 以及配置数据库连接池、事务管理器
  - 角色：负责底层业务和数据流转
- SpringMVC 子容器：
  - 管辖范围：专门扫描 `@Controller`​、`@RestControllerAdvice`，配置拦截器、视图解析器等 Web 层组件
  - 角色：对外的迎宾员，只负责 HTTP 请求的转发

其中最重要的：

1. 子容器可以无缝注入父容器的 Bean
2. 父容器绝对不能看到子容器中的 Bean
3. 如果配置不当，让 Spring 父容器也扫描了 `@Controller`，会导致事务失效

## CORS 处理

本地开发的时候，前端在 `localhost:3000`​，后端在 `localhost:8080`，这个时候前端请求的时候，浏览器会直接提示 CORS 错误。

前端不需要改任何东西，后端直接解决就行。

SpringMVC 中，我们可以重写 `addCorsMappings` 方法，给所有接口通行：

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**") // 拦截所有请求
                .allowedOrigins("http://localhost:3000", "https://yourdomain.com") // 允许的域
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS") // 允许的请求方式
                .allowedHeaders("*") // 允许携带的请求头
                .allowCredentials(true) // 是否允许携带 Cookie/Token
                .maxAge(3600); // 预检请求 (OPTIONS) 的缓存时间，减少网络消耗
    }
}
```

这也是企业级的一种开发方式。

## 拥抱 SpringBoot

当我们终于学完了 Spring 的各种东西，我们终于发现了：现代开发中大家都在使用 SpringBoot。

那么为什么我们还要学习 Spring？

这是因为 SpringBoot 并不是一个颠覆性的新技术，它本质上就是对 Spring + SpringMVC 的自动化组装。

- 之前手写的 WebMvcConfigurer 在 SpringBoot 中已经被搭建好了架子
- 之前需要手动配置 Tomcat 插件，而 SpringBoot 直接把 Tomcat 嵌入了 jar 包中，一键启动

只要在不断地研究中掌握了这套路线的底层逻辑，以后遇到的任何黑盒报错，我们就能够一眼看出其中的本质了！
