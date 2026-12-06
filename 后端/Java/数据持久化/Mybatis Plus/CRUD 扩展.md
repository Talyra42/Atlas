## :mi-icons/favicon: 插入操作

我们可以尝试写一个插入的代码，然后看看它返回什么：

```java
package com.kaede.mybatisplusstudy;

import com.kaede.mapper.UserMapper;
import com.kaede.pojo.User;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class MybatisPlusStudyApplicationTests {
    @Autowired
    private UserMapper userMapper;

    @Test
    void contextLoads() {
        // 为了插入，需要准备一个用户
        User user = new User();

        // 设置除了ID的属性
        user.setAge(18);
        user.setEmail("kaedeshimizu@qq.com");
        user.setName("Kaede");

        // 直接插入
        int userRes = userMapper.insert(user);

        // 输出看看
        System.out.println("userRes is " + userRes);
        System.out.println(user);
    }
}
```

这里输出如下：

```txt
userRes is 1
User(id=2032689704685961218, name=Kaede, age=18, email=kaedeshimizu@qq.com)
```

可以看到，userRes 是 1，也就代表成功的操作了数据库的一行数据；另外，下方的 id 我们没有设置，但是它出现了，说明它实现了 ID 自动回填的功能。

## 主键生成策略

### 雪花算法

这里的 ID 很奇怪，不是按照我们一开始建表的时候规定的 auto increment，而是出现了一个特别长的完全随机的数字。

这里的随机 ID 其实是由雪花算法生成的。

> SnowFlake，由 Twitter 开源的分布式 ID 生成算法，结果是一个 Long 类型的 ID，核心思想是使用 41bit 作为毫秒数，10bit 作为机器码的 ID（5 个 bit 是数据中心地址，5 个 bit 是机器 ID），12bit 作为毫秒内流水号（每秒可以生成 4096 个 ID），最后还有一个符号位，永远是 0。

通过这种复杂的算法，可以保证 ID 几乎不会出现重复的情况。

### 其他策略

我们可能需要使用别的策略来创建数据，这里需要使用一个 `@TableId` 注解，在实体类上；其次就是数据库也一定是自增的，否则报错。

首先设置数据库的自增，不然肯定报错：

```sql
ALTER TABLE user MODIFY COLUMN id BIGINT NOT NULL AUTO_INCREMENT;
```

然后修改实体类：

```java
package com.kaede.pojo;

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class User {
    // 设置自增
    @TableId(type = IdType.AUTO)
    private Long id;
    private String name;
    private Integer age;
    private String email;
}
```

现在再次插入，新的用户的 ID 就是自增的了：

![image](../../../../_attachments/image-20260314134024-rrj6qxq.png)

还有别的类型的 `IdType`，含义如下：

```java
public enum IdType {
    AUTO(0),        // 数据库 ID 自增
    NONE(1),        // 未设置主键
    INPUT(2),       // 手动输入主键，这个时候的ID是null
    ASSIGN_ID(3),   // 默认的全局ID
    ASSIGN_UUID(4); // 全局唯一ID
}
```

## :mi-icons/favicon: 更新操作

同理，直接编写测试代码：

```java
package com.kaede.mybatisplusstudy;

import com.kaede.mapper.UserMapper;
import com.kaede.pojo.User;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class MybatisPlusStudyApplicationTests {
    @Autowired
    private UserMapper userMapper;

    @Test
    void contextLoads() {
        // 为了插入，需要准备一个用户
        User user = new User();

        // 设置除了ID的属性
        user.setAge(18);
        user.setEmail("kaedeshimizu@qq.com");
        user.setName("Kaede");

        // 直接插入
        int userRes = userMapper.insert(user);

        // 输出看看
        System.out.println("userRes is " + userRes);
        System.out.println(user);
    }

    @Test
    void testUpdate() {
        // 更新的时候，也是直接传入一个用户，然后会自动根据用户的ID进行修改
        User user = new User(1L, "KKKKK", 100, "SSS@qq.com");
        int res = userMapper.updateById(user);

        // 同理，返回修改的行数
        System.out.println(res);
        System.out.println(user);

        /*
         * 1
         * User(id=1, name=KKKKK, age=100, email=SSS@qq.com)
         */
    }
}
```

控制台中，生成的 SQL 如下，看来 MyBatis Plus 已经根据条件生成了动态的 SQL：

```txt
==>  Preparing: UPDATE user SET name=?, age=?, email=? WHERE id=?
==> Parameters: KKKKK(String), 100(Integer), SSS@qq.com(String), 1(Long)
<==    Updates: 1
```

这就是更新的使用方法。

> [!note]
> 注意，虽然是 updateById，但是传入的可不是 ID，而是一个对象

## 自动填充

我们创建数据，自然还有别的字段，必须创建时间、修改时间这种。

这些操作一般都是自动化完成的，而不是我们手动的进行更新。

我们有两种方式可以实现这种功能。

### 数据库级别

就是在表中增加字段，然后设置默认值，比如：

```sql
ALTER TABLE user
    ADD COLUMN create_time DATETIME DEFAULT CURRENT_TIMESTAMP NOT NULL COMMENT '创建时间' AFTER id,
    ADD COLUMN update_time DATETIME DEFAULT CURRENT_TIMESTAMP NOT NULL COMMENT '最后更新时间' ON UPDATE CURRENT_TIMESTAMP AFTER `create_time`;
```

随后，还需要同步修改一下实体类：

```java
package com.kaede.pojo;

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.Date;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class User {
    private Long id;
    private String name;
    private Integer age;
    private String email;

    // 新增字段
    private Date createTime;
    private Date updateTime;
}
```

再进行测试就可以看到效果了：

![image](../../../../_attachments/image-20260314140926-0dscg5y.png)

更新时间已经同步的进行了更新了。

### 代码级别

首先，我们不需要默认值之类的东西了，修改一下之前的两个时间字段，去掉默认值和更新效果：

```sql
ALTER TABLE user
    MODIFY COLUMN create_time DATETIME NOT NULL COMMENT '创建时间',
    MODIFY COLUMN update_time DATETIME NOT NULL COMMENT '最后更新时间';
```

随后，还是修改实体类，直接增加注解：

```java
package com.kaede.pojo;

import com.baomidou.mybatisplus.annotation.FieldFill;
import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableField;
import com.baomidou.mybatisplus.annotation.TableId;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.Date;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class User {
    private Long id;
    private String name;
    private Integer age;
    private String email;

    // 让 Mybatis Plus 帮我们实现
    @TableField(fill = FieldFill.INSERT)
    private Date createTime;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private Date updateTime;
}
```

接下来，我们需要编写处理器来处理这个注解，不需要从头编写，直接继承，然后实现插入和更新的填充策略即可：

```java
package com.kaede.handler;

import com.baomidou.mybatisplus.core.handlers.MetaObjectHandler;
import org.apache.ibatis.reflection.MetaObject;
import org.springframework.stereotype.Component;

import java.util.Date;

// 为了识别，放到SpringBoot里面
@Component
public class MyMetaObjectHandler implements MetaObjectHandler {
    @Override
    public void updateFill(MetaObject metaObject) {
        // 直接调用一个方法
        // 传入属性、值和自己
        this.setFieldValByName("updateTime", new Date(), metaObject);
    }

    @Override
    public void insertFill(MetaObject metaObject) {
        // 同理，不过需要记得设置两次
        this.setFieldValByName("updateTime", new Date(), metaObject);
        this.setFieldValByName("createTime", new Date(), metaObject);
    }
}
```

另外，因为我们创建了一个 Handler 包，所以别忘了在主类中扫描所有的 Component：`@ComponentScan("com.kaede")`，接下来就运行成功了：

![image](../../../../_attachments/image-20260314142358-g3mxknp.png)

这就是代码级别的更新，不需要直接修改数据库的字段类型。

## 乐观锁

### 介绍

啥是乐观锁？啥又是悲观锁？其实都是一些概念而已。

> [!tip]
> 乐观锁，顾名思义，十分乐观，它总是认为代码不会出现问题，无论干什么都不上锁；如果出现了问题，再次更新值测试。
>
> 其中有一个 version 版本号来判断一个东西是否更新。
>
> 对应的悲观锁，就是做所有的事情，都会先上锁，再操作。

我们这里主要讲解乐观锁；如果查看官网，其实有这样的一个 [乐观锁插件](https://baomidou.com/plugins/optimistic-locker/)：

![image](../../../../_attachments/image-20260314142831-92lpnkt.png)

比如我们需要修改用户名，首先它会获取版本号，假设为 1；然后更新的时候，带上 id 的同时，加上一个 version，只有版本还是 version，才会更新；否则就更新失败。

如果同一个数据库有多个人修改，就会出现抢数据的情况，这个时候版本号被修改了，导致我们修改失败。

### 使用乐观锁插件

为了使用乐观锁，我们的数据库肯定得有一个 version 字段，所以首先添加一个 version 字段：

```sql
ALTER TABLE user
    ADD COLUMN version INT COMMENT '乐观锁' DEFAULT 1;
```

这里设置默认为 1，代表默认的版本为 1，别的数据库就不需要动了。

随后，修改一下实体类，增加这个 version 字段以及增加对应的 Version 注解：

```java
package com.kaede.pojo;

import com.baomidou.mybatisplus.annotation.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.Date;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class User {
    private Long id;
    private String name;
    private Integer age;
    private String email;

    // 乐观锁注解
    @Version
    private Integer version;

    @TableField(fill = FieldFill.INSERT)
    private Date createTime;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private Date updateTime;
}
```

此外，还需要注册一下组件，否则仍然不可以使用。

注册的话，还是写一个配置：

```java
package com.kaede.config;

import com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.OptimisticLockerInnerInterceptor;
import org.mybatis.spring.annotation.MapperScan;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.transaction.annotation.EnableTransactionManagement;

@Configuration // 代表这是一个配置类
@EnableTransactionManagement// 开启事务，不过默认就是开启的
@MapperScan("com.kaede.mapper") // 既然Mybatis有单独的配置，就提出来，不要和主代码写在一个地方了
@ComponentScan("com.kaede")
public class MyBatisPlusConfig {
    // 注册插件
    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor());
        return interceptor;
    }
}
```

> [!tip]
> 由于进行了抽象，现在的主程序代码如下，没有 MyBatis 的配置了：
>
> ```java
> package com.kaede.mybatisplusstudy;
>
> import com.kaede.config.MyBatisPlusConfig;
> import org.springframework.boot.SpringApplication;
> import org.springframework.boot.autoconfigure.SpringBootApplication;
> import org.springframework.context.annotation.Import;
>
> @SpringBootApplication
> @Import(MyBatisPlusConfig.class)
> public class MybatisPlusStudyApplication {
>     public static void main(String[] args) {
>         SpringApplication.run(MybatisPlusStudyApplication.class, args);
>     }
> }
> ```

接下来就可以进行测试了。

```java
package com.kaede.mybatisplusstudy;

import com.kaede.mapper.UserMapper;
import com.kaede.pojo.User;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class MybatisPlusStudyApplicationTests {
    @Autowired
    private UserMapper userMapper;

    @Test
    public void testOptimisticLocker() {
        // 查询用户，这里就获取到一个version了
        User user = userMapper.selectById(1L);

        // 修改用户信息
        user.setName("Gooooooooood");
        user.setEmail("KAAAAAEDE@qq.com");

        // 更新操作
        userMapper.updateById(user);
    }
}
```

如果查看日志，可以看到这样的操作：

```txt
==>  Preparing: SELECT id,name,age,email,version,create_time,update_time FROM user WHERE id=?
==> Parameters: 1(Long)
<==    Columns: id, name, age, email, version, create_time, update_time
<==        Row: 1, New Name, 6, newemail@qq.com, 1, 2026-03-14 14:06:20.0, 2026-03-14 14:09:11.0
<==      Total: 1

==>  Preparing: UPDATE user SET name=?, age=?, email=?, version=?, create_time=?, update_time=? WHERE id=? AND version=?
==> Parameters: Gooooooooood(String), 6(Integer), KAAAAAEDE@qq.com(String), 2(Integer), 2026-03-14 14:06:20.0(Timestamp), 2026-03-14 14:43:47.711(Timestamp), 1(Long), 1(Integer)
<==    Updates: 1
```

可以看到，其中已经对 version 进行了比较：`WHERE id=? AND version=?`，防止了线程冲突。

另外查看数据库，这里的 version 已经不是 1 了：

![image](../../../../_attachments/image-20260314144517-1r9fg1r.png)

这就是乐观锁的机制，只要版本号对不上，直接不允许更新。

## :mi-icons/favicon: 查询操作

### 基础查询操作

之前我们已经写过很多遍了，就是 select 的各种用法：

```java
package com.kaede.mybatisplusstudy;

import com.kaede.mapper.UserMapper;
import com.kaede.pojo.User;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@SpringBootTest
class MybatisPlusStudyApplicationTests {
    @Autowired
    private UserMapper userMapper;

    // 根据ID查找
    @Test
    public void testSelect() {
        User user = userMapper.selectById(1L);
        System.out.println(user);

        /*
         * ==>  Preparing: SELECT id,name,age,email,version,create_time,update_time FROM user WHERE id=?
         * ==> Parameters: 1(Long)
         * <==    Columns: id, name, age, email, version, create_time, update_time
         * <==        Row: 1, Gooooooooood, 6, KAAAAAEDE@qq.com, 2, 2026-03-14 14:06:20.0, 2026-03-14 14:43:48.0
         * <==      Total: 1
         */
    }

    // 查询多个用户
    @Test
    public void testSelectMore() {
        List<User> user = userMapper.selectBatchIds(Arrays.asList(1, 2, 3));
        user.forEach(System.out::println);

        /*
         * ==>  Preparing: SELECT id,name,age,email,version,create_time,update_time FROM user WHERE id IN ( ? , ? , ? )
         * ==> Parameters: 1(Integer), 2(Integer), 3(Integer)
         * <==    Columns: id, name, age, email, version, create_time, update_time
         * <==        Row: 1, Gooooooooood, 6, KAAAAAEDE@qq.com, 2, 2026-03-14 14:06:20.0, 2026-03-14 14:43:48.0
         * <==        Row: 2, New Name, 6, newemail@qq.com, 1, 2026-03-14 14:06:20.0, 2026-03-14 14:22:44.0
         * <==        Row: 3, Tom, 28, test3@baomidou.com, 1, 2026-03-14 14:06:20.0, 2026-03-14 14:06:20.0
         * <==      Total: 3
         */
    }

    // 多条件查询
    @Test
    public void testSelectWhere() {
        Map<String, Object> map = new HashMap<>();

        // 定义复杂查询条件
        // 其实就是什么为什么，自动进行查询了
        map.put("name", "kaede");

        List<User> users = userMapper.selectByMap(map);

        users.forEach(System.out::println);

        /*
         * ==>  Preparing: SELECT id,name,age,email,version,create_time,update_time FROM user WHERE (name = ?)
         * ==> Parameters: kaede(String)
         * <==    Columns: id, name, age, email, version, create_time, update_time
         * <==        Row: 2032689704685961218, Kaede, 18, kaedeshimizu@qq.com, 1, 2026-03-14 14:06:20.0, 2026-03-14 14:06:20.0
         * <==        Row: 2032689704685961219, Kaede, 18, kaedeshimizu@qq.com, 1, 2026-03-14 14:06:20.0, 2026-03-14 14:06:20.0
         * <==        Row: 2032689704685961220, Kaede, 18, kaedeshimizu@qq.com, 1, 2026-03-14 14:06:20.0, 2026-03-14 14:06:20.0
         * <==      Total: 3
         */
    }
}
```

具体直接看上面的代码。

### 分页查询

稍微高级一些了，之前我们可以使用 limit 进行分页，或者第三方插件进行分页。

Mybatis Plus 内置了 [分页插件](https://baomidou.com/plugins/pagination/)，可以直接拿过来用。

![image](../../../../_attachments/image-20260314150626-f7l5o3c.png)

首先进行安装，新版本中，这个插件被单独拆分到了另外的包里面，这里的版本号保持一致。

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-jsqlparser</artifactId>
    <version>3.5.15</version>
</dependency>
```

配置方法和前面的配置差不多，继续放到前面创建的 MyBatisPlusConfig 类中即可：

```java
package com.kaede.config;

import com.baomidou.mybatisplus.annotation.DbType;
import com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.OptimisticLockerInnerInterceptor;

import com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor;
import org.mybatis.spring.annotation.MapperScan;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.transaction.annotation.EnableTransactionManagement;

@Configuration
@EnableTransactionManagement
@MapperScan("com.kaede.mapper")
@ComponentScan("com.kaede")
public class MyBatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();

        // 乐观锁
        interceptor.addInnerInterceptor(new OptimisticLockerInnerInterceptor());

        // 分页插件
        interceptor.addInnerInterceptor(new PaginationInnerInterceptor(DbType.MYSQL));

        return interceptor;
    }
}
```

随后，就可以写测试类了：

```java
package com.kaede.mybatisplusstudy;

import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import com.kaede.mapper.UserMapper;
import com.kaede.pojo.User;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;


@SpringBootTest
class MybatisPlusStudyApplicationTests {
    @Autowired
    private UserMapper userMapper;

    // 分页查询
    @Test
    public void testPage() {
        // 两个参数，Page可以直接设置第几页和多少个
        Page<User> page = new Page<>(1, 5);
        userMapper.selectPage(page, null);

        // 这样就分页了，可以进行获取
        // getRecords 就是获取所有的记录，也就是用户列表
        page.getRecords().forEach(System.out::println);

        /*
         * ==>  Preparing: SELECT COUNT(*) AS total FROM user
         * ==> Parameters:
         * <==    Columns: total
         * <==        Row: 8
         * <==      Total: 1
         * ==>  Preparing: SELECT id,name,age,email,version,create_time,update_time FROM user LIMIT ?
         * ==> Parameters: 5(Long)
         * <==    Columns: id, name, age, email, version, create_time, update_time
         * <==        Row: 1, Gooooooooood, 6, KAAAAAEDE@qq.com, 2, 2026-03-14 14:06:20.0, 2026-03-14 14:43:48.0
         * <==        Row: 2, New Name, 6, newemail@qq.com, 1, 2026-03-14 14:06:20.0, 2026-03-14 14:22:44.0
         * <==        Row: 3, Tom, 28, test3@baomidou.com, 1, 2026-03-14 14:06:20.0, 2026-03-14 14:06:20.0
         * <==        Row: 4, Sandy, 21, test4@baomidou.com, 1, 2026-03-14 14:06:20.0, 2026-03-14 14:06:20.0
         * <==        Row: 5, Billie, 24, test5@baomidou.com, 1, 2026-03-14 14:06:20.0, 2026-03-14 14:06:20.0
         * <==      Total: 5
         */
    }
}
```

查看日志，本质上还是 LIMIT，只不过 Mybatis Plus 进行了封装，让我们使用的时候和 OOP 一样简单了。

> [!tip]
> 当然，仔细看日志，其实这里的效率不高，因为一开始走了一个获取总数
>
> 但是分页基本都会这么做就是了

## :mi-icons/favicon: 删除操作

### 基础删除

总体大差不差吧，就是根据 ID 删除，批量删除这些；直接上代码吧：

```java
package com.kaede.mybatisplusstudy;

import com.kaede.mapper.UserMapper;
import com.kaede.pojo.User;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;


@SpringBootTest
class MybatisPlusStudyApplicationTests {
    @Autowired
    private UserMapper userMapper;

    // 根据ID删除
    @Test
    public void testDel1() {
        int res = userMapper.deleteById(1L);
        System.out.println(res); // 成功就是 1，也就是修改的行数

        /*
         * ==>  Preparing: DELETE FROM user WHERE id=?
         * ==> Parameters: 1(Long)
         * <==    Updates: 1
         */
    }

    // 批量删除
    @Test
    public void testDel2() {
        int res = userMapper.deleteByIds(Arrays.asList(1, 3, 5));
        System.out.println(res);

        /*
         * ==>  Preparing: DELETE FROM user WHERE id IN ( ? , ? , ? )
         * ==> Parameters: 1(Integer), 3(Integer), 5(Integer)
         * <==    Updates: 2
         */
    }

    // 根据条件删除
    @Test
    public void testDel3() {
        Map<String, Object> map = new HashMap<>();

        map.put("name", "kaede");

        int res = userMapper.deleteByMap(map);
        System.out.println(res);

        /*
         * ==>  Preparing: DELETE FROM user WHERE (name = ?)
         * ==> Parameters: kaede(String)
         * <==    Updates: 3
         */
    }
}
```

### 逻辑删除

直接 Delete 是物理删除，从数据库中彻底移除了；而逻辑删除，就是从数据库不移除，仅仅是通过变量让他失效。

就是查询查不到，但是仍然存在，这就是逻辑删除。

为了实现这个功能，我们一般会增加一个 `deleted` 字段，删除了就是 1，否则就是 0：

```sql
ALTER TABLE user
    ADD COLUMN deleted INT COMMENT '逻辑删除' DEFAULT 0;
```

随后编写实体类，还是通过注解来标明这个是逻辑删除：

```java
package com.kaede.pojo;

import com.baomidou.mybatisplus.annotation.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.Date;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class User {
    private Long id;
    private String name;
    private Integer age;
    private String email;

    // 乐观锁注解
    @Version
    private Integer version;

    @TableField(fill = FieldFill.INSERT)
    private Date createTime;

    @TableField(fill = FieldFill.INSERT_UPDATE)
    private Date updateTime;

    @TableLogic // 逻辑删除
    private Integer deleted;
}
```

到这里就可以了，不需要写别的任何配置。

然后再次尝试删除，就可以发现其中的被删除的变了：

![image](../../../../_attachments/image-20260314154405-ghyyn95.png)

这就是逻辑删除。
