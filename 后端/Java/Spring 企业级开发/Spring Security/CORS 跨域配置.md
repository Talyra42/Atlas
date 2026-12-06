## 为什么需要配置

如果前端和后端不再同一个地址，比如：

- 前端：`http://localhost:5173`（Vue/React 开发服务器）
- 后端：`http://localhost:8080`（Spring Boot）

这个时候浏览器会认为这是两个不同的源，出于安全考虑，浏览器会自动拦截前端发出的请求，这就是跨域问题。

需要注意，这不是后端拒绝了请求，而是浏览器拦截了请求，用 APIFox 测试时没问题的，但是用浏览器前端调接口就会报错，例如：

```txt
Access to fetch at 'http://localhost:8080/api/users' from origin 'http://localhost:5173' has been blocked by CORS policy
```

## Spring Security 跨域处理

一般来说，Spring Security 中配置 CORS 需要两步配合：

首先，创建 CorsConfig：

```java
package com.example.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import java.util.List;

@Configuration
public class CorsConfig {
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();

        // 允许哪些前端地址访问 开发阶段可以使用 *，但是生产环境建议写具体地址
        configuration.setAllowedOrigins(List.of("*"));
        // 允许请求的方法
        configuration.setAllowedMethods(List.of("*"));
        // 允许携带哪些Header
        configuration.setAllowedHeaders(List.of("*"));
        // 允许前端读取哪些响应Header
        configuration.setExposedHeaders(List.of("Authorization"));

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        // 对所有路径生效
        source.registerCorsConfiguration("/**", configuration);
        return source;
    }
}
```

总结一下其中的作用：

- `allowedOrigins`：白名单，只有这里列出的前端地址才允许跨域访问。5173 是 Vite 默认端口，3000 是 React 默认端口，按你实际情况改
- `allowedMethods`：允许哪些 HTTP 方法，一般把增删改查对应的都加上
- `allowedHeaders("*")`​：前端可以发任意 Header，包括我们的 `Authorization`
- `exposedHeaders`：默认情况下前端 JS 读不到响应里的自定义 Header，这里暴露出去
- `allowCredentials(true)`​：允许携带 Cookie，注意设了这个就不能用 `allowedOrigins("*")`，必须写具体地址

## 在 Spring Security 启用

在 filterChain 中增加一行：

```java
package com.example.config;

import com.example.filter.JwtFilter;
import com.example.handler.AuthEntryPoint;
import com.example.handler.MyAccessDeniedHandler;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.web.cors.CorsConfigurationSource;

@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
@EnableMethodSecurity
public class SecurityConfig {
    private final JwtFilter jwtFilter;
    private final AuthEntryPoint authEntryPoint;
    private final MyAccessDeniedHandler accessDeniedHandler;
    private final CorsConfigurationSource corsConfigurationSource;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        http
                // 启用 cors
                .cors(cors -> cors.configurationSource(corsConfigurationSource))
                .csrf(csrf -> csrf.disable())
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/login").permitAll()
                        .anyRequest().authenticated()
                )
                .formLogin(form -> form.disable())
                .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
                // 新增异常处理
                .exceptionHandling(ex -> ex
                        .authenticationEntryPoint(authEntryPoint)
                        .accessDeniedHandler(accessDeniedHandler)
                );

        return http.build();
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration configuration) {
        return configuration.getAuthenticationManager();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

这样跨域就配置好啦！
