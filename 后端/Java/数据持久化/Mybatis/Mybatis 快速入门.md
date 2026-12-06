## 需求分析

我们可以根据需求来学习：查询 user 表中所有的数据。

这里我们的步骤如下：

1. 创建 user 表，添加数据
2. 创建模块，导入坐标
3. 编写 Mybatis 核心配置文件，替换连接信息，解决编码问题
4. 编写 SQL 映射文件，统一管理 SQL 语句，解决硬编码问题
5. 编码
   1. 定义 Pojo 类
   2. 加载核心配置文件，获取 SqlSessionFactory 对象
   3. 获取 SqlSession 对象，执行 SQL
   4. 释放资源

## 建表 & 添加数据

这里直接使用 SQL 建表就行：

```sql
create database mybatis;
use mybatis;

drop table if exists tb_user;

create table tb_user (
    id int primary key auto_increment,
    username varchar(20),
    password varchar(50),
    gender char(1),
    addr varchar(30)
);

insert into tb_user values (1, 'zhang san', '123', 'm', 'beijin');
insert into tb_user values (2, 'li si', '234', 'w', 'shanghai');
insert into tb_user values (3, 'wang wu', '456', 'm', 'guangdong');
```

创建成功后可以通过数据库工具查看数据：

![image](../../../../_attachments/image-20260309195520-0eqksye.png)

## 创建模块 & 导入坐标

创建一个 Maven 项目，然后设置一下坐标；当然，为了连接数据库，还需要导入 MySQL 的驱动：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.kaede</groupId>
        <artifactId>java-test</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>

    <artifactId>mybatis-study</artifactId>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <!--导入坐标-->
    <dependencies>
        <!--导入MyBatis-->
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>3.5.5</version>
        </dependency>

        <!--导入MySQL驱动-->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>5.1.46</version>
        </dependency>
    </dependencies>
</project>
```

## 编写 Mybatis 配置文件

这里的名字无所谓，官网推荐叫做 `mybatis-config.xml` 就行：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <!--这些就是数据库的连接信息-->
                <property name="driver" value="com.mysql.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://localhost:3306/mybatis?useSSL=false"/>
                <property name="username" value="root"/>
                <property name="password" value="root"/>
            </dataSource>
        </environment>
    </environments>
    <mappers>
        <mapper resource="UserMapper.xml"/>
    </mappers>
</configuration>
```

## 编写 SQL 映射文件

一般来说，这个文件操作什么，就叫做什么 Mapper，比如操作 User，则叫做 `UserMapper.xml`：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">

<!--首先要有一个根标签 其中有名称空间，目前随便改一下就行-->
<mapper namespace="test">
    <!--里面可以写语句 id是唯一标识-->
    <select id="selectAll" resultType="com.lc.pojo.User">
        select * from tb_user;
    </select>
</mapper>
```

上面我们需要的类型是 User，所以顺便创建一下 User 类，方便上面进行使用：

```java
package com.lc.pojo;

public class User {
}
```

## 加载映射文件

就是在上面编写配置文件的最后面，加载一下：

```xml
<mappers>
    <mapper resource="UserMapper.xml"/>
</mappers>
```

## 编码

自然就是写代码了。

### 定义 POJO 类

回到刚才定义的 User，根据一开始创建的数据进行完善：

```java
package com.lc.pojo;

public class User {
    private Integer id;
    private String username;
    private String password;
    private String gender;
    private String addr;
	// 省略getter、setter和toString
}
```

### 编写测试类

直接开始进行测试：

```java
import com.lc.pojo.User;
import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

import java.io.IOException;
import java.io.InputStream;
import java.util.List;

public class MyTest {
    public static void main(String[] args) throws IOException {
        // 首先加载核心配置文件 获取SqlSession
        // 这部分都是官网提供的代码，直接复制过来改一改就能用了
        String resource = "mybatis-config.xml";
        InputStream inputStream = Resources.getResourceAsStream(resource);
        SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);

        // 随后，获取对应的SqlSession
        SqlSession sqlSession = sqlSessionFactory.openSession();

        // 执行Sql语句 传入命名空间+唯一标识符即可
        List<User> users = sqlSession.selectList("test.selectAll");

        // 这样就可以了
        System.out.println(users);

        // 最后释放资源
        sqlSession.close();
    }
}
```

运行以后，可以看到输出：

```plaintext
[User{id=1, username='zhang san', password='123', gender='m', addr='beijin'}, User{id=2, username='li si', password='234', gender='w', addr='shanghai'}, User{id=3, username='wang wu', password='456', gender='m', addr='guangdong'}]
```

至此，我们已经成功的使用了 Mybatis。
