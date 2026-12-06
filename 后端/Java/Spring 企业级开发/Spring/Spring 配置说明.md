其实这里的配置还是很有限的，可以直接看看有的配置都有什么：

![image](../../../../_attachments/image-20260308204340-c423ed8.png)

这些是 beans 里面可以放的配置，描述什么的这里不多说，最重要的就是 alias、bean 以及 import。

## alias

也就是别名，我们可以设置一个对象的名字为 `user`，但是也可以给一个别名，让这个对象可以通过多种方式进行访问：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="myUser" class="com.lc.pojo.User">
        <constructor-arg name="name" value="Kaede"/>
    </bean>

    <!-- 起别名 -->
    <alias name="myUser" alias="xxxxTestUser"/>
</beans>
```

接下来代码中既可以通过名称访问，也可以通过别名访问，这两个是一个东西。

```java
import com.lc.pojo.User;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class MyTest {
    public static void main(String[] args) {
        ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");
        User user1 = (User) context.getBean("myUser");
        User user2 = (User) context.getBean("xxxxTestUser");
        user1.show();
        System.out.println(user1 == user2);
        /*
         * name is Kaede
         * true
         */
    }
}
```

这个东西主要是后面 user 太多了或者什么情况，我们就可以直接定义一个别名来获取这个对象了。

## bean

我们基本都已经用过它的配置了：

- `id`：bean 的唯一标识符，相当于它的名字；类比我们学过的 对象名
- `class`：bean 对象对应的全限定名，也就是包名 + 类名
- `name`：其实也是一种别名，同样可以用来获取对象；另外，name 可以有多个别名，使用英文逗号或者空格进行分割就行

另外还有一些高级一些的配置：

- `scope`：默认来说就是单例模式，也就是全局仅仅获取一个；其实也可以设置别的，不过一般来说就是单例模式了（默认）

## import

一般用于团队开发使用，它可以将多个配置文件导入合并为一个配置文件。

我们目前创建的 `beans.xml`​ 其实只是一部分而已，完整的叫做 `applicationContext.xml`​，我们可以在这种文件中引入我们的 `beans.xml`。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- 引入已有的Benas -->
    <import resource="beans.xml"/>
</beans>
```

然后在代码中直接引入这一个配置文件即可。
