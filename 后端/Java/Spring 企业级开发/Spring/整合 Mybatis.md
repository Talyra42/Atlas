## 初始化环境

其实 Mybatis 也是 new 了一堆的对象的，我们自然可以想到通过 Spring 进行整合。

首先进行导包：

```xml
<dependencies>
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>3.8.1</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>5.1.46</version>
    </dependency>
    <dependency>
        <groupId>org.mybatis</groupId>
        <artifactId>mybatis-spring</artifactId>
        <version>3.0.3</version>
    </dependency>
    <dependency>
        <groupId>org.mybatis</groupId>
        <artifactId>mybatis</artifactId>
        <version>3.5.16</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>6.2.16</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-jdbc</artifactId>
        <version>6.2.16</version>
    </dependency>
    <dependency>
        <groupId>org.aspectj</groupId>
        <artifactId>aspectjweaver</artifactId>
        <version>1.9.4</version>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.34</version>
    </dependency>
</dependencies>
```

> [!info]
> 这里的版本号很重要，如果报错，99% 是因为版本不匹配导致的，可能新版旧版存在一些差异

我们回顾一下 Mybatis 的使用方式：

1. 编写实体类
2. 编写核心配置文件
3. 编写接口
4. 编写 Mapper.xml
5. 测试

实体类比如 User 类：

```java
package com.lc.pojo;

import lombok.Data;

@Data
public class User {
    private int id;
    private String name;
    private String pwd;
}
```

顺手建个表：

```sql
use mybatis;

create table user (
    id int auto_increment primary key,
    name varchar(50),
    pwd varchar(50)
);
```

然后创建配置文件 `mybatis-config.xml`：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>

    <typeAliases>
        <package name="com.lc.pojo"/>
    </typeAliases>

    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="com.mysql.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://localhost:3306/mybatis?useSSL=false"/>
                <property name="username" value="root"/>
                <property name="password" value="root"/>
            </dataSource>
        </environment>
    </environments>

    <mappers>
        <mapper resource="com/lc/mapper/UserMapper.xml"/>
    </mappers>
</configuration>
```

编写接口：

```java
package com.lc.mapper;

import com.lc.pojo.User;

import java.util.List;

public interface UserMapper {
    List<User> selectUsers();
}
```

以及对应的 Mapper.xml：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.lc.mapper.UserMapper">
    <select id="selectUsers" resultType="com.lc.pojo.User">
        select * from mybatis.user;
    </select>
</mapper>
```

最后，编写我们的测试类：

```java
import com.lc.mapper.UserMapper;
import com.lc.pojo.User;
import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;
import org.junit.jupiter.api.Test;

import java.io.IOException;
import java.io.InputStream;
import java.util.List;

public class MyTest {

    @Test
    public void testSelectUsers() throws IOException {
        String resources = "mybatis-config.xml";
        InputStream inputStream = Resources.getResourceAsStream(resources);
        SqlSession sqlSession = new SqlSessionFactoryBuilder().build(inputStream).openSession(true);

        // 使用
        UserMapper userMapper = sqlSession.getMapper(UserMapper.class);
        List<User> users = userMapper.selectUsers();

        System.out.println(users);

        sqlSession.close();
    }
}
```

然后就可以输出了：

```txt
[User(id=1, name=Kaede, pwd=123)]
```

## Mybatis-spring

既然要整合，那么我们就需要使用一个新的 Maven 库了，这个东西官网有介绍：

![image](../../../../_attachments/image-20260310084714-0yzoipx.png)

### 拆解配置文件

上面我们已经引入了，这里直接配置刚才手动初始化的一个 Factory 和其他我们手动 new 的东西，这里创建 `spring-dao.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- 创建数据源 替换mybatis的数据源配置 -->
    <bean id="datasource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
        <property name="url" value="jdbc:mysql://localhost:3306/mybatis?useSSL=false"/>
        <property name="username" value="root"/>
        <property name="password" value="root"/>
    </bean>

</beans>
```

目前已经配置好了数据源，那么原来的配置文件的这个部分可以直接删掉了，目前的 mybatis 配置文件如下：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <mappers>
        <mapper resource="com/lc/mapper/UserMapper.xml"/>
    </mappers>
</configuration>
```

### 拆分 Factory

随后，我们还要把对象拆出来；甚至其实所有东西都可以拆过来：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- 创建数据源 替换mybatis的数据源配置 -->
    <bean id="datasource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
        <property name="url" value="jdbc:mysql://localhost:3306/mybatis?useSSL=false"/>
        <property name="username" value="root"/>
        <property name="password" value="root"/>
    </bean>

    <!--配置Factory-->
    <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="dataSource" ref="datasource"/>
        <!-- 可以绑定mybatis配置文件 -->
        <property name="configLocation" value="classpath:mybatis-config.xml"/>

        <!--甚至可以配置mapper-->
        <property name="mapperLocations" value="classpath:com/lc/mapper/UserMapper.xml"/>
    </bean>

</beans>
```

这样原本的 `mybatis-config.xml` 就没什么东西了，一般可以保留一下，方便扩展：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>

    <typeAliases>
        <package name="com.lc.pojo"/>
    </typeAliases>
</configuration>
```

### 拆分 Session

这里需要使用到模板来实现 bean：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- 创建数据源 替换mybatis的数据源配置 -->
    <bean id="datasource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
        <property name="url" value="jdbc:mysql://localhost:3306/mybatis?useSSL=false"/>
        <property name="username" value="root"/>
        <property name="password" value="root"/>
    </bean>

    <!--配置Factory-->
    <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="dataSource" ref="datasource"/>
        <!-- 可以绑定mybatis配置文件 -->
        <property name="configLocation" value="classpath:mybatis-config.xml"/>

        <!--甚至可以配置mapper-->
        <property name="mapperLocations" value="classpath:com/lc/mapper/UserMapper.xml"/>
    </bean>

    <!--这里的Template就是我们使用的SqlSession-->
    <bean id="sqlSession" class="org.mybatis.spring.SqlSessionTemplate">
        <!--需要设置对应的Factory-->
        <constructor-arg ref="sqlSessionFactory"/>
    </bean>

</beans>
```

### 测试类

然后就可以在测试类中进行使用了，直接上代码：

```java
import com.lc.mapper.UserMapper;
import com.lc.pojo.User;
import org.apache.ibatis.session.SqlSession;
import org.junit.jupiter.api.Test;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

import java.util.List;

public class MyTest {

    @Test
    public void testSelectUsers() {
        ApplicationContext context = new ClassPathXmlApplicationContext("spring-dao.xml");
        SqlSession sqlSession = context.getBean("sqlSession", SqlSession.class);

        // 调用
        UserMapper userMapper = sqlSession.getMapper(UserMapper.class);
        List<User> users = userMapper.selectUsers();

        System.out.println(users);
    }
}
```

输出一切正常！

> [!tip]
> 我们不能手动关闭 Spring 托管的 SqlSession，否则会报错
