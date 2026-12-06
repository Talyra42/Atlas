## 引言

配置文件其实就是那个 `mybatis-config.xml`，官网可以看到还有这么多的配置：

![image](../../../../_attachments/image-20260309204427-tdl9xcs.png)

我们目前已经用到了 mappers 部分，这里介绍一部分，剩下的用到了再说。

## environments

环境的意思，Mybatis 可以适应多个环境，方便适用于多种数据库。

比如我们的开发、生产和测试环境，数据库可能都不一样，这个时候就可以通过环境进行区分了。

```xml
<configuration>
    <!--配置数据库的环境信息 可以配置多了环境，用default切换-->
    <environments default="development">
        <environment id="development">
			<!--事务，后面会由Spring接管，这里不需要管-->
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
</configuration>
```

## typeAliases

也就是类型别名，之前我们的 resultType 需要写全，比如下面这样：

```xml
<mapper namespace="com.lc.mapper.UserMapper">
    <select id="selectAll" resultType="com.lc.pojo.User">
        select * from tb_user;
    </select>
</mapper>
```

但是其实可以直接在总体的配置文件中定义出来：

```xml
<typeAliases>
    <package name="com.lc.pojo"/>
</typeAliases>
```

这个时候，别名就是对应的类的名字，不区分大小写，我们用的时候就可以直接使用类了：

```xml
<mapper namespace="com.lc.mapper.UserMapper">
    <select id="selectAll" resultType="User">
        select * from tb_user;
    </select>
</mapper>
```

> [!info]
> 这里注意，Mybatis 对顺序有要求，如果出现了报错，typeAliases 一定要在 environment 前面配置！

具体的还是看官网吧，反正基础使用就是这样子了。
