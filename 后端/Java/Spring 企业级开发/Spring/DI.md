依赖注入，官方提供了三种注入的方式：构造器注入、Set 方式注入和第三方注入。

构造器注入就是提供构造函数，然后让 Spring 在需要的时候直接传入参数进行实例化，这里不多说了。

我们主要研究一下另外的注入方式。

## Set 方式注入

这里的 <u>依赖注入</u>，可以分为两个部分：

- 依赖：Bean 对象的创建依赖于容器
- 注入：Bean 对象中的所有属性，由容器来注入

就拿学生举例子，这里准备一个 Address 和 Student 类：

```java
package com.lc.pojo;

public class Address {
    private String address;


    public String getAddress() {
        return address;
    }

    public void setAddress(String address) {
        this.address = address;
    }
}
```

并且 Student 中使用这个 Address 类：

```java
package com.lc.pojo;

import java.util.List;
import java.util.Map;
import java.util.Properties;
import java.util.Set;

public class Student {
    // 普通的类型
    private String name;
    private Address address;

    // 数组类型
    private String[] books;
    private List<String> hobbies;

    // Map类型
    private Map<String, String> card;

    // Set集合
    private Set<String> games;

    // Props 配置类
    private Properties info;

    // 空指针
    private String wife;
}
```

前两个我们掌握了，后面的注入会复杂一些；首先还是先生成标准的 Java Bean，就是他们的 getter 和 setter，以及对应的 `toString` 方法，这里不多说了。

接下来，创建一个标准的配置文件 `applicationContext.xml`，其中就可以开始进行注入操作了。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!--address-->
    <bean id="address" class="com.lc.pojo.Address">
        <property name="address" value="中国"/>
    </bean>

    <!-- 学生类 -->
    <bean id="student" class="com.lc.pojo.Student">
        <!-- 普通值注入，直接使用value即可 -->
        <property name="name" value="Kaede"/>

        <!-- bean 注入 一个对象，首先需要先在前面进行定义 -->
        <property name="address" ref="address"/>

        <!-- 数组注入 -->
        <property name="books">
            <!--由于是数组，所以是Array-->
            <array>
                <value>红楼梦</value>
                <value>水浒传</value>
                <value>西游记</value>
            </array>
        </property>

        <!-- List 注入，和上面差不多 -->
        <property name="hobbies">
            <list>
                <value>唱</value>
                <value>跳</value>
                <value>Rap</value>
            </list>
        </property>

        <!--Map同理，不过使用的是叫做实体的东西-->
        <property name="card">
            <map>
                <entry key="1" value="Kaede"/>
                <entry key="2" value="Good"/>
                <entry key="3" value="Job"/>
            </map>
        </property>

        <!--Set 直接注入value-->
        <property name="games">
            <set>
                <value>Ni Hao</value>
                <value>Shi Jie</value>
            </set>
        </property>

        <!-- 空值注入 -->
        <property name="wife">
            <!--不是空串，空串就是空字符串，和第一个一样-->
            <null/>
        </property>

        <!-- 特殊类型 -->
        <property name="info">
            <!--通过props进行配置，其中的key在外面，值在里面-->
            <props>
                <prop key="studentNumber">202400200000</prop>
                <prop key="studentId">oIa17sdz</prop>
            </props>
        </property>
    </bean>
</beans>
```

然后直接在测试类进行输出看看效果：

```java
import com.lc.pojo.Student;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

import java.util.Arrays;

public class MyTest {
    public static void main(String[] args) {
        ApplicationContext context = new ClassPathXmlApplicationContext("applicationsContext.xml");
        Student student = (Student) context.getBean("student");
        System.out.println(student.getName());
        System.out.println(student.getAddress().getAddress());
        System.out.println(Arrays.stream(student.getBooks()).toList());
        System.out.println(student.getHobbies());
        System.out.println(student.getCard().toString());
        System.out.println(student.getGames());
        System.out.println(student.getWife());
        System.out.println(student.getInfo());
    }

    /*
     * Kaede
     * 中国
     * [红楼梦, 水浒传, 西游记]
     * [唱, 跳, Rap]
     * {1=Kaede, 2=Good, 3=Job}
     * [Ni Hao, Shi Jie]
     * null
     * {studentId=oIa17sdz, studentNumber=202400200000}
     */
}
```

可以看到，所有的东西都已经注入成功了，Set 方式注入完美落幕。

## 扩展方式注入

这里还有叫做 p 命名空间和 c 命名空间注入的方式。

Spring 支持通过命名空间来进行一些配置，可以引入一些约束之类的东西。

> [!info]
> 一定要先在头部引入这些命名空间才能使用！

### p 命名空间注入

比如这里我们的实体类为：

```java
package com.lc.pojo;

public class User {
    private String name;
    private int age;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    @Override
    public String toString() {
        return "User{" +
                "name='" + name + '\'' +
                ", age=" + age +
                '}';
    }
}
```

那么我们可以这么写对应的 `xml` 文件：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="user" class="com.lc.pojo.User" p:age="18" p:name="Kaede Shimizu"/>
</beans>
```

并且使用了这个标签，可以直接获取完善的代码提示：

![image](../../../../_attachments/image-20260308214032-0g6lqrl.png)

这就是 p 命名空间，也就是 Props 的意思，可以更方便的对一些参数进行注入。

### c 命名空间

可以理解为专门用来给构造器进行注入的一个东西，之前我们的构造器可能需要在里面写各种标签，但现在可以直接用 c 标签了。

```java
public User(String name, int age) {
    this.name = name;
    this.age = age;
}
```

那么 xml 可以这么用：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:c="http://www.springframework.org/schema/c"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="user" class="com.lc.pojo.User" c:age="18" c:name="Kaede"/>
</beans>
```

## Bean 的作用域

如果查询官网，可以看到这样的一个作用域表：

![image](../../../../_attachments/image-20260308214952-3n82tu3.png)

无论如何，后面四个一看就是 JavaWeb 的东西，我们都没有 Web，哪来的 request 这些东西呢；所以目前我们主要了解前面两个。

### Singleton

单例模式，就是全局仅仅有一个这个对象，无论用多少个 DAO 去拿，都仅仅有这一个实例，也是默认的方式。

这里我们可以在对应的 Bean 的部分进行设置：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:c="http://www.springframework.org/schema/c"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="user" class="com.lc.pojo.User" c:age="18" c:name="Kaede" scope="singleton"/>
</beans>
```

### Prototype

原型模式，就是只要获取一次，那么每次都是单独的对象了；使用的时候也是直接把scope改一下就行，并且输出的话是不相等的。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:c="http://www.springframework.org/schema/c"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="user" class="com.lc.pojo.User" c:age="18" c:name="Kaede" scope="prototype"/>
</beans>
```
