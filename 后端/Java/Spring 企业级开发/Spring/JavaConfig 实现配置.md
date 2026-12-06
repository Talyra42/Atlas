说白了还是注解，不过我们可以通过这些注解完全的代替之前的配置文件。

也就是说，我们现在完全不使用 Spring 的配置了，而是全部交给 xml 来做。

JavaConfig 是 Spring 的一个子项目，在 Spring4 之后，它成为了一个核心功能。

## 具体使用

这里还是创建一个子项目，不过不创建任何的 xml 文件了（除了默认的 `pom.xml`），直接创建一个 Config 类出来：

```java
package com.lc.config;


import org.springframework.context.annotation.Configuration;

@Configuration
public class MyConfig {
}
```

这个时候，就可以给我们的 Controller 添加 `@Component` 注解了。

```java
package com.lc.controller;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

@Component
public class User {
    private String name;

    public String getName() {
        return name;
    }

    @Value("Bai Ze")
    public void setName(String name) {
        this.name = name;
    }

    @Override
    public String toString() {
        return "User{" +
                "name='" + name + '\'' +
                '}';
    }
}
```

随后，我们需要手动的注册 Bean，继续修改配置类：

```java
package com.lc.config;


import com.lc.controller.User;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MyConfig {

    // 注册Bean
    @Bean
    public User getUser() {
        return new User();
    }
}
```

通过这个 `@Bean` 就可以实现了，然后就是正常的进行测试。

不过由于我们没有配置文件，所以这里就用的不是 CPX 了，而是另外一个：

```java
import com.lc.config.MyConfig;
import com.lc.controller.User;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class MyTest {
    public static void main(String[] args) {
        // 加载的是一个类
        ApplicationContext context = new AnnotationConfigApplicationContext(MyConfig.class);

        // 随后获取的时候，就是通过对应的方法名来获取
        User user = context.getBean("getUser", User.class);

        System.out.println(user); // User{name='Bai Ze'}
    }
}
```

这就实现了无配置文件实现配置。

## 扩展

既然我们都知道，JavaConfig 可以做到所有配置文件能做到的事情，那么其他的当然也可以。

比如显式的设置扫描的范围：

```java
package com.lc.config;


import com.lc.controller.User;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("com.lc") // 自定义扫描包
public class MyConfig {

    // 注册Bean
    // 获取的时候通过方法名获取
    @Bean
    public User getUser() {
        return new User();
    }
}
```

同时，假如我们有多个这种配置类，也可以通过 import 来引入多个配置：

```java
package com.lc.config;


import com.lc.controller.User;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Import;

@Configuration
@ComponentScan("com.lc") // 自定义扫描包
@Import(MyConfig2.class) // 引入别的配置文件
public class MyConfig {

    // 注册Bean
    // 获取的时候通过方法名获取
    @Bean
    public User getUser() {
        return new User();
    }
}
```

这里还是通过使用对应类的 class 来实现。

> [!note]
> Spring Boot 其实用的就是这个 JavaConfig，我们只要了解它的背景，就知道以后为什么要这么写了。
