## 导入相关 jar 包

首先我们需要导入一个包，这里可以在父项目添加一个引入：

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>6.2.16</version>
    </dependency>
</dependencies>
```

然后利用 Maven 进行同步一下，开始编写我们的 Hello 代码。

## 编写代码

这里直接写一个 Hello 类出来：

```java
package com.lc.pojo;

public class Hello {
    private String str;

    public String getStr() {
        return str;
    }

    public void setStr(String str) {
        this.str = str;
    }

    @Override
    public String toString() {
        return "Hello! The str is " + str;
    }
}
```

然后，需要配置一个配置文件，直接在对应的项目的 resources 文件夹创建一个 `beans.xml`。

> 这里可以直接在右键菜单中，选择 IDEA 的创建 Spring 配置文件来快速初始化外层代码。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- 使用Spring创建对象 -->
    <bean id="hello" class="com.lc.pojo.Hello">
        <!-- 设置它的属性 -->
        <property name="str" value="Spring"/>
    </bean>
</beans>
```

## 使用类

至此，我们啥都不需要做了，就可以直接使用上面写好的类，这里的代码在 Test 中编写：

```java
import com.lc.pojo.Hello;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class MyTest {
    public static void main(String[] args) {
        // 下面这个是固定写法 传入配置文件地址，可以传入多个配置文件
        // 这步叫做 获取Spring的上下文对象
        ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");

        // 直接使用对象，Spring帮我们弄好了，直接获取就行
        Hello hello = (Hello) context.getBean("hello");
        System.out.println(hello.toString());
        hello.setStr("Good Job");
        System.out.println(hello);
        /*
         * Hello! The str is Spring
         * Hello! The str is Good Job
         */
    }
}
```

可以看到，我们没有写任何一个 new，直接就可以获取了，强制类型转换一下就好。

这里的 Bean 其实就等同与对象，那个标签就代表了一个对象；这个对象有一个唯一的 ID 用来获取，可以把 ID 理解为变量名；中间的初始化就是这个对象的各种属性，相当于给对象初始化了。

总结一下，这个过程中：

- 控制：传统应用程序的对象是由程序本身控制创建的，使用 Spring 后，对象是 Spring 创建的
- 反转：程序本身不创建对象，而是被动的接收对象
- 依赖注入：利用 set 方法进行注入（没有 set 会直接报错）

> 另外，被托管的类会有一个小的标志，可以直接跳转过来：
>
> ![image](../../../../_attachments/image-20260308194053-97od5hv.png)
>
> 没有的话，说明还没有正常注册。

---

这里顺便可以改一下 IoC 中的项目，编写一个 `beans.xml` 文件：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- 直接实例化对象 -->
    <bean id="oracleImpl" class="com.kaede.dao.UserDaoImpl"/>
    <bean id="mysqlImpl" class="com.kaede.dao.UserDaoMysqlImpl"/>

    <!-- 可以使用ref引用创建好的对象 -->
    <bean id="userServiceImpl" class="com.kaede.service.UserServiceImpl">
        <property name="userDao" ref="mysqlImpl"/>
    </bean>
</beans>
```

然后测试的部分，就可以直接从这里面进行读取，而不需要手动创建对象了：

```java
import com.kaede.service.UserServiceImpl;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class MyTest {
    public static void main(String[] args) {
        // 拿到 Spring 容器
        // 太长了记不住，可以直接 CPX，然后应该就只有一个提示了
        ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");

        // 然后拿到里面的各种对象 需要什么Get什么就好
        UserServiceImpl userService = (UserServiceImpl) context.getBean("userServiceImpl");

        // 然后就可以直接用了
        userService.getUser();
    }
}
```

这里要改就太方便了，直接改配置文件就行，代码一行都不需要改，这就是 IOC 的好处：==对象由 Spring 创建、管理与装配==。
