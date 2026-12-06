## 思路

我们虽然拿到了 Token，但是他目前其实没什么作用，其他的接口都不会验证它。

我们需要实现一个 Token 过滤器，让他每次请求的时候都校验 Token。

思路就是，我们写一个东西，在每次请求到达 Controller 之前，都走一遍这个过滤器。

```txt
请求进来 → JWT过滤器 → Spring Security → Controller
             ↓
         从 Header 中取 Token
         解析、验证签名、检查过期
         通过 → 告诉 Spring Security "这个用户已认证"
         失败 → 不管，交给后面处理
```

## 编写 JwtFilter

Filter 需要继承一个类 `OncePerRequestFilter`​，并且实现其中的一个方法 `doFilterInternal`：

```java
package com.example.filter;

import com.example.util.JwtUtil;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
@RequiredArgsConstructor
public class JwtFilter extends OncePerRequestFilter {
    private final JwtUtil jwtUtil;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
        // 从Header获取Token
        String authHEader = request.getHeader("Authorization");

        // 判断格式是否正确
        if (authHEader == null || !authHEader.startsWith("Bearer ")) {
            // 没有Token 放行，让后面的Spring Security处理
            filterChain.doFilter(request, response);
            return;
        }

        // 获取真正的Token部分
        String token = authHEader.substring(7);

        try {
            String username = jwtUtil.getUsername(token);

            // 如果没有，就去验证
            if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
                UserDetails userDetails = userDetailsService.loadUserByUsername(username);

                // 检查Token是否过期
                if (!jwtUtil.isExpired(token)) {
                    // 构造认证对象
                    UsernamePasswordAuthenticationToken authToken = new UsernamePasswordAuthenticationToken(
                            userDetails, null, userDetails.getAuthorities()
                    );
                    SecurityContextHolder.getContext().setAuthentication(authToken);
                }
            }
        } catch (Exception e) {
            // Token 无效，直接放行就好
            // Spring Security 发现没有信息会自动拒绝
        }

        // 继续执行后面的过滤器
        filterChain.doFilter(request, response);
    }
}
```

其中的注意点有：

- 继承 `OncePerRequestFilter`，保证每个请求只执行一次
- `Authorization: Bearer eyJhbG...` 是业界通用的格式，前端发请求时就按这个格式带 Token
- 核心就是：解析 Token → 拿用户名 → 加载用户 → 塞进 `SecurityContext`，这样后面 Spring Security 就认为这个人已经登录了
- 如果 Token 有问题，`catch` 住什么都不做，Spring Security 看到没有认证信息，会自动返回 403

## 注册 Filter

虽然写了 Filter，但是 Spring Security 其实还不知道，我们需要去配置文件中注册它。

```java
package com.example.config;

import com.example.filter.JwtFilter;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {
    // 让Spring自动注入过滤器
    private final JwtFilter jwtFilter;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        http
                .csrf(csrf -> csrf.disable())
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/login").permitAll()
                        .anyRequest().authenticated()
                )
                .formLogin(form -> form.disable())
                // 注册过滤器
                .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);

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

## 测试代码

随后重启项目，可以在 APIFox 中先登录：

![image](../../../../../_attachments/image-20260403111025-pg566k9.png)

随后复制这个 Token，在另外一个接口中进行测试：

![image](../../../../../_attachments/image-20260403111111-9qehx42.png)

可以看到，已经成功地实现了鉴权了！
