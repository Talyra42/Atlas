## 引入 JWT 依赖

我们使用 `jjwt`​ 这个库来生成和解析 JWT，在 `pom.xml` 中加入：

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.11.5</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
```

添加后记得刷新 Maven 包，这三个包分别用来：api 是接口，impl 是实现，jackson 用来做 JSON 序列化。

## 编写 JwtUtil 工具类

这个类负责三件事：Token 生成、Token 解析和判断是否有效、过期。

```java
package com.example.util;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.security.Keys;
import org.springframework.stereotype.Component;

import javax.crypto.SecretKey;
import java.util.Date;

@Component
public class JwtUtil {
    // 固定密钥字符串（至少32字节，即至少32个英文字符）
    private final String SECRET = "MySecretKeyMySecretKeyMySecretKey123";
    // 通过字节数组生成 Key，不再用 secretKeyFor
    private final SecretKey key = Keys.hmacShaKeyFor(SECRET.getBytes());
    // 过期时间：2小时
    private final long EXPIRATION = 1000 * 60 * 60 * 2;

    // 生成 Token
    public String generateToken(String username) {
        return Jwts.builder()
                .setSubject(username)
                .setIssuedAt(new Date())
                .setExpiration(new Date(System.currentTimeMillis() + EXPIRATION))
                .signWith(key, SignatureAlgorithm.HS256)
                .compact();
    }

    // 解析 Token
    public Claims parseToken(String token) {
        return Jwts.parserBuilder()
                .setSigningKey(key)
                .build()
                .parseClaimsJws(token)
                .getBody();
    }

    // 从 Token 中获取用户名
    public String getUsername(String token) {
        return parseToken(token).getSubject();
    }

    // 判断 Token 是否过期
    public boolean isExpired(String token) {
        return parseToken(token).getExpiration().before(new Date());
    }
}
```

## 编写登录接口

现在我们需要一个接口，用户传入用户名和密码，验证通过后返回 Token。

首先创建一个请求体类：

```java
package com.example.dto;

import lombok.Data;

@Data
public class LoginRequest {
    private String username;
    private String password;
}
```

随后编写对应的 Controller：

```java
package com.example.controller;

import com.example.dto.LoginRequest;
import com.example.util.JwtUtil;
import lombok.RequiredArgsConstructor;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
public class AuthController {
    private final AuthenticationManager authenticationManager;
    private final JwtUtil jwtUtil;

    @PostMapping("/login")
    public Map<String, String> login(@RequestBody LoginRequest request) {
        Authentication authentication = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getUsername(),
                        request.getPassword()
                )
        );

        // 验证通过
        String token = jwtUtil.generateToken(authentication.getName());
        return Map.of("token", token);
    }
}
```

这里的 AuthenticationManager 会自动调用之前写的东西查数据库，然后使用 BCrypt 比对密码，我们不需要写逻辑。

## 注册 AuthenticationManager

这个东西它是不会自动注册的，需要我们在 `SecurityConfig` 中手动注册：

```java
@Bean
public AuthenticationManager authenticationManager(AuthenticationConfiguration configuration) {
    return configuration.getAuthenticationManager();
}
```

这样上面第三部分就没有报错了。

## 放行路由

别忘了放行登录的这个路径，以及告诉 Spring Security 我们用的是什么算法：

```java
package com.example.config;

import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        http
                // 关闭 csrf
                .csrf(csrf -> csrf.disable())
                // 所有请求都需要认证
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/login").permitAll()
                        .anyRequest().authenticated()
                )
                // 关闭表单登录
                .formLogin(form -> form.disable())
                // 补充这一行：不创建 Session，完全依赖 Token
                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS));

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

## 增加用户数据

别忘了我们的用户数据格式，需要一个 username 和 password，直接在数据库中执行：

```sql
ALTER TABLE users ADD COLUMN username VARCHAR(50) NOT NULL UNIQUE;
ALTER TABLE users ADD COLUMN password VARCHAR(255) NOT NULL;

UPDATE users SET username = 'tom', password = '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy' WHERE name = 'Tom';
```

确保用户格式如下：

```java
package com.example.model;

import lombok.Data;

@Data
public class User {
    private Long id;
    private String name;
    private Integer age;
    private String username;
    private String password;
}
```

并且对应的 Mapper 存在：

```java
@Select("SELECT * FROM users WHERE username = #{username}")
User findByUsername(String username);
```

以及 UserDetailsServiceImpl 存在：

```java
package com.example.service;

import com.example.mapper.UserMapper;
import com.example.model.User;
import lombok.RequiredArgsConstructor;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

import java.util.Collections;

@Service
@RequiredArgsConstructor
public class UserDetailsServiceImpl implements UserDetailsService {
    private final UserMapper userMapper;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        User user = userMapper.findByUsername(username);
        if (user == null) {
            throw new UsernameNotFoundException("User IS NOT FOUND");
        }

        return org.springframework.security.core.userdetails.User
                .withUsername(user.getUsername())
                .password(user.getPassword())
                .authorities(Collections.emptyList())
                .build();
    }
}
```

## 尝试登录

至此，我们就可以去 APIFox 发送请求啦！

![image](../../../../../_attachments/image-20260402221602-a0a0dut.png)

我们成功的得到了最终的 Token！
