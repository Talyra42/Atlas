## 默认创建方式

我们既然都用到对象了，那肯定是 new 了才能使用的，不可能直接使用一个对象。

假设我们有这样的一个类：

```java
package com.lc.pojo;

public class User {
    private String name;

    public User() {
        System.out.println("无参构造函数");
    }


    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void show() {
        System.out.println("name is " + name);
    }
}
```

可以注册一下看看情况：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="myUser" class="com.lc.pojo.User">
        <property name="name" value="Kaede Shimizu"/>
    </bean>
</beans>
```

随后还是在 Test 中正常获取一下这个对象：

```java
import com.lc.pojo.User;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class MyTest {
    public static void main(String[] args) {
        System.out.println("程序开始");

        // 获取上下文的时候，初始化对象，按照无参构造进行初始化
        ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");
        User user = (User) context.getBean("myUser");
        user.show();
    }
}
```

这里输出的是：

```plaintext
程序开始
无参构造函数
name is Kaede Shimizu
```

这么看，它似乎是通过无参构造初始化的，那么我们改一下对象，增加一个有参构造，让默认的无参构造失效：

![image](../../../../_attachments/image-20260308201802-wlxavy2.png)

然而，直接报错，压根不允许这么做；这里我们可以得到第一个结论：

> [!note]
> Spring 默认通过无参构造进行对象创建。

## 其他方式创建

如果我们需要使用有参构造进行初始化，则可以使用其他的方法。

### 下标赋值

这里可以根据参数的位置进行创建，不需要默认构造函数，直接修改 beans 文件：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="myUser" class="com.lc.pojo.User">
        <!-- 使用构造函数构建 按照参数位置传递参数 -->
        <constructor-arg index="0" value="Kaede"/>
    </bean>
</beans>
```

然后这个 User 类可能会报错，但是最后输出是正常的；后面我们换一种方式就不会出现这个问题了，这是 IDEA 的误报。

### 类型赋值

差不多，刚才我们通过 index 进行设置，我们也可以根据 type 进行设置：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="myUser" class="com.lc.pojo.User">
        <!-- 按照参数类型进行初始化 -->
        <constructor-arg type="java.lang.String" value="Kaede Shimizu"/>
    </bean>
</beans>
```

不过由于我们的构造方法可能有多个字符串参数，所以这种方式不建议使用。

### 参数名赋值

就是直接使用参数名来进行设置：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="myUser" class="com.lc.pojo.User">
        <!-- 直接引用对应名字的参数进行设置，这种最为直观 -->
        <constructor-arg name="name" value="Kaede"/>
    </bean>
</beans>
```

这种比较直观，比较易懂。

## 额外说明

如果我们注册了一个 bean，但是我们根本没有使用到这个 bean，那么其实这个 bean 也是会正常被注册的。

可以理解为就是直接全部注册了，并不会按照是否使用来决定是否注册，并且一个 bean 就是一个对象，多次获取得到的也是同一个对象。

并且只要读取配置文件，也就是读取 Context 的时候，所有的 Bean 就都被初始化了。
