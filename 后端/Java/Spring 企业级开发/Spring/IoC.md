## IoC 理论推导

### 原始写法

IoC 是一种思想，早期来说，我们可以这样创建，首先创建 UserDao 和 UserDaoImpl：

```java
// src/main/java/com.kaede.dao/UserDao.java
package com.kaede.dao;

public interface UserDao {
    void getUser();
}
```

```java
// src/main/java/com.kaede.dao/UserDaoImpl.java
package com.kaede.dao;

public class UserDaoImpl implements UserDao {
    @Override
    public void getUser() {
        System.out.println("默认获取用户的数据");
    }
}
```

还有实现层：

```java
// src/main/java/com.kaede.service/UserService.java
package com.kaede.service;

public interface UserService {
    void getUser();
}
```

```java
// src/main/java/com/kaede/service/UserServiceImpl.java
package com.kaede.service;

import com.kaede.dao.UserDao;
import com.kaede.dao.UserDaoImpl;

public class UserServiceImpl implements UserService {
    private UserDao userDao = new UserDaoImpl();

    @Override
    public void getUser() {
        userDao.getUser();
    }
}
```

然后可以编写一个测试类：

```java
// src/test/java/MyTest.java
import com.kaede.service.UserServiceImpl;

public class MyTest {
    public static void main(String[] args) {
        // 用户实际调用业务层 DAO不需要接触
        UserServiceImpl userService = new UserServiceImpl();
        userService.getUser();
    }
}
```

然后就可以运行测试类了，这就是之前我们写代码的方式。

> [!note]
> 这些代码是后端经典的三层架构：
>
> **DAO 层 (Data Access Object，数据访问层)：**  `UserDao`​ 和 `UserDaoImpl`。在实际开发中，这一层是专门用来和数据库打交道的。代码中模拟了它去拿数据，打印了一句 "默认获取用户的数据"。
>
> **Service 层 (业务逻辑层)：**  `UserService`​ 和 `UserServiceImpl`​。这一层是处理核心业务的，它需要用到 DAO 层的数据。所以你在代码里看到它调用了 `userDao.getUser()`。
>
> **测试/用户调用层：**  `MyTest`。这是程序的入口。用户只需要接触业务层（Service），不需要去管底层的数据是怎么获取的（DAO）。它创建了 Service 的实例并执行了方法。

但是如果这个时候我们需要增加实现，比如通过 MySQL 获取用户数据：

```java
// src/main/java/com/kaede/dao/UserDaoMysqlImpl.java
package com.kaede.dao;

public class UserDaoMysqlImpl implements UserDao {
    @Override
    public void getUser() {
        System.out.println("MySQL 获取用户数据");
    }
}
```

那么后面为了能够使用，我们必须必须要修改之前的实现层，也就是牵一发而动全身。

这改动了原有的代码，这是非常不好的，可能会对我们的代码造成可怕的打击；显然，现在我们的代码的耦合度太高了，所以我们才需要使用控制反转。

### 动态注入

我们可以修改一下实现类，让外部来进行控制：

```java
// src/main/java/com/kaede/service/UserServiceImpl.java
package com.kaede.service;

import com.kaede.dao.UserDao;

public class UserServiceImpl implements UserService {
    private UserDao userDao;

    // 提供一个Set方法
    public void setUserDao(UserDao userDao) {
        this.userDao = userDao;
    }

    @Override
    public void getUser() {
        userDao.getUser();
    }
}
```

现在调用的时候，直接想用什么用什么就好：

```java
// src/test/java/MyTest.java

import com.kaede.dao.UserDaoImpl;
import com.kaede.dao.UserDaoMysqlImpl;
import com.kaede.service.UserServiceImpl;

public class MyTest {
    public static void main(String[] args) {
        UserServiceImpl userService = new UserServiceImpl();

        // 根据用户设置
        userService.setUserDao(new UserDaoMysqlImpl());
        userService.getUser();

        userService.setUserDao(new UserDaoImpl());
        userService.getUser();

        /*
        * MySQL 获取用户数据
        * 默认获取用户的数据
        * */
    }
}
```

这就直接产生了一个本质的变化了：选择权交给了用户。

> 总结一下：
>
> - 之前，程序是主动创建对象，控制权在程序员手上
> - 使用 set 注入口，程序交出了主动性，成为了被动接收对象

这种思想降低了耦合度，可以更加专注于业务的实现，这就是 IOC 的原型。

## IoC 本质

控制反转 IoC，是一种设计思想，DI 依赖注入是实现 IoC 的一种方法，也有人认为 DI 只是 IoC 的另一种个说法。没有 IoC 的程序中，我们使用面向对象编程，对象的创建与对象间的依赖关系完全硬编码在程序中，对象的创建由程序自己控制，控制反转后，对象的创建转移给了第三方。

后面我们可以直接使用 XML 方式进行配置，或者使用注解，直接使用这种 IoC 容器，最终达到零配置的目的。
