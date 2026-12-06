## 为什么要 Mapper 代理

如果我们查看目前的代码，其实还是有很多硬编码的地方，比如：

![image](../../../../_attachments/image-20260309202446-moicy5b.png)

其实这样还是不好的，我们后面一旦改一个命名空间，可能会需要同时修改其余的数十个字符串，非常不友好。

学习了 Mapper 代理，我们就可以：

- 解决原生方式中的硬编码
- 简化后期执行 SQL

那么让我们开始研究吧！

## Mapper 代理规则

如果需要使用 Mapper 代理，则需要遵守：

1. 定义与 SQL 映射文件同名的 Mapper 接口，并且将 Mapper 接口和 SQL 映射文件放置在同一目录下
2. 设置 SQL 映射文件的 namespace 属性为 Mapper 接口全限定名
3. 在 Mapper 接口中定义方法，方法名就是 SQL 映射文件中 SQL 语句的 ID，并保持参数和返回值类型一致

## 使用代理完成入门案例

### 三步走

还是前面的快速入门案例，我们按照顺序一步一步进行。

一般来说，Mapper 单独新建一个包来写，并且写的是一个接口：

```java
package com.lc.mapper;

public interface UserMapper {
}
```

至于放在一起，其实编译以后，这些配置文件都默认在根目录，那么我们可以想到，只要在 resources 中也创建和类一样的包结构，他们最后就在一个地方了。

所以这里 Mapper 的包名为 `com.lc.mapper`，那么配置文件也创建这样的包进行保存。

> resources 中只能创建文件夹，这里就不是 `.`​ 了，而是 `/`，即目录层级

![image](../../../../_attachments/image-20260309203304-gfqujdp.png)

这样编译结果的两个东西就在一个地方了。

---

接下来，需要设置一下命名空间：

```xml
<mapper namespace="com.lc.mapper.UserMapper">
    <select id="selectAll" resultType="com.lc.pojo.User">
        select * from tb_user;
    </select>
</mapper>
```

这样第二步就做完了。

---

接下来是定义方法，保持各种东西一致，这里的 ID 是 selectAll，所以我们也创建对应的接口：

```java
package com.lc.mapper;

import com.lc.pojo.User;

import java.util.List;

public interface UserMapper {
    List<User> selectAll();
}
```

这样，基础的三个步骤就完成了。

> [!info]
> 别忘了，配置文件路径变了，所以 MyBatis 配置里面的路径也需要改。
>
> ```xml
> <mappers>
>     <mapper resource="com/lc/mapper/UserMapper.xml"/>
> </mappers>
> ```

### 优化硬编码

写好了，我们就可以修改原来的测试类了，这里就可以使用类了：

```java
import com.lc.mapper.UserMapper;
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

        // 获取Mapper的代理 传入类，返回代理对象
        UserMapper userMapper = sqlSession.getMapper(UserMapper.class);

        // 然后就可以执行方法了
        List<User> users = userMapper.selectAll();

        // 这样就可以了
        System.out.println(users);

        // 最后释放资源
        sqlSession.close();
    }
}
```

这样就可以替换原来的硬编码，并且能够拥有完整代码提示了。

## 拓展

如果我们的 Mapper 接口名称和 SQL 映射文件名称相同，并在同一个目录下，则可以使用包扫描的方式简化 SQL 映射文件的加载：

```xml
<mappers>
    <!--不需要这样太长的了，可以简化-->
    <!--<mapper resource="com/lc/mapper/UserMapper.xml"/>-->
    <package name="com.lc.mapper"/>
</mappers>
```

并且这样会扫描所有的映射文件，不需要一个一个引入了。
