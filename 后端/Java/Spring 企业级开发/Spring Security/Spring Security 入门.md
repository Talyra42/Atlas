## 引入依赖 & 默认行为

> 为了快速开始，前面的项目结构可以参考 从零快速实现 CRUD API 这个文章，后面的代码都是基于它进行开发的。

首先，我们需要在项目中引入依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

这个时候，什么都不配置，直接启动项目，可以看到控制台里面出现了一个这个东西：

```txt
Using generated security password: 0947a497-785d-40f1-9fcd-35d773a30de8

This generated password is for development use only. Your security configuration must be updated before running your application in production.
```

如果我们尝试在浏览器中访问 `http://localhost:8080/api/users`，则会出现下面的情况：

![image](../../../../_attachments/image-20260402194443-929x9v1.png)

没错，自动跳转到这个登录页面了，即便我们没写过这个登录页面。

结合刚才生成的临时密码，配合用户名 `user`，就可以登录了：

![image](../../../../_attachments/image-20260402194924-b3qcgbl.png)

## SecurityFilterChain 配置

但是，我们不可能每次都在 UI 里面登录，因为我们的 APIFox 是不能这样的；我们需要关掉默认的表单登录，改为我们自己的配置。

这里需要写一个 `SecurityConfig` 类，其中写一个方法，并且在其中使用链式调用。

```java
package com.example.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
                // 关闭 csrf
                .csrf(csrf -> csrf.disable())
                // 所有请求都需要认证
                .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
                // 关闭表单登录
                .formLogin(form -> form.disable());

        return http.build();
    }
}
```

随后，我们可以在 APIFox 中调用了，尝试访问，可以看到 403 报错！

![image](../../../../_attachments/image-20260402195552-o2idt03.png)

这说明，Security 已经在拦截请求了，返回 403 是因为我们还没有配置异常处理，后面再说。

## 配置放行与拦截路径

如果我们有一个登录接口，那么自然是不需要认证的，其他接口才需要。

这里放行的逻辑是，将需要放行的放在前面，不允许的在最后面统一处理：

```java
package com.example.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
                // 关闭 csrf
                .csrf(csrf -> csrf.disable())
                // 所有请求都需要认证
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/users").permitAll()
                        .anyRequest().authenticated()
                )
                // 关闭表单登录
                .formLogin(form -> form.disable());

        return http.build();
    }
}
```

这个时候再次尝试访问，即便 APIFox 没有登录，也可以获取数据了！

![image](../../../../_attachments/image-20260402200453-8a4ovg8.png)

> [!tip]
> 如果这里限制了一个不存在的路径，那么不管是否允许了，都会返回 403 错误，而不会返回 404！
