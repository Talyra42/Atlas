之前所有的属性都是我们手动装配的，我们都需要手动的设置属性的值，访问才不会出错。

自动装配是 Spring 满足 bean 依赖的一种方式，它会自动的在上下文进行寻找，并自动给 bean 装配属性。

Spring 中有三种装配的方式：

1. 在 xml 中显示的配置（之前的写法）
2. 在 Java 中显示配置
3. 隐式的自动装配

## 环境搭建

每次都以一个全新的环境开始，有助于我们进行练习。

这里创建一个小猫、小狗进和人类，代码如下：

```java
package com.lc.pojo;

public class Cat {
    public void shout() {
        System.out.println("Meow");
    }
}
```

```java
package com.lc.pojo;

public class Dog {
    public void shout() {
        System.out.println("Woff");
    }
}
```

对于人来说，拥有猫和狗：

```java
package com.lc.pojo;

public class People {
    private Cat cat;
    private Dog dog;
    private String name;

	// 省略getter、setter以及toString，直接生成即可
}
```

随后就是配置文件了，这里我们按照正常的写法先实现：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="cat" class="com.lc.pojo.Cat"/>
    <bean id="dog" class="com.lc.pojo.Dog"/>

    <bean id="people" class="com.lc.pojo.People">
        <property name="name" value="Lc"/>
        <property name="dog" ref="dog"/>
        <property name="cat" ref="cat"/>
    </bean>
</beans>
```

随后测试文件就正常实例化之类的：

```java
import com.lc.pojo.People;
import org.junit.jupiter.api.Test;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class MyTest {
    @Test
    public void test1() {
        ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");
        // 第二个参数，直接设置类型，就不需要强制转换了
        People people = context.getBean("people", People.class);
        people.getCat().shout();
        people.getDog().shout();
        System.out.println(people);

        /*
         * Meow
         * Woff
         * People{cat=com.lc.pojo.Cat@6d026701, dog=com.lc.pojo.Dog@78aa1f72, name='Lc'}
         */
    }
}
```

环境搭建完成，目前都是手动装配的，一切正常。

## 自动装配

### ByName

现在的 xml 其实可以感觉优点冗余，这里的 cat 和 dog 应该直接绑定才对，而不是分开。

直接删掉下面的，使用 autowire 即可：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="cat" class="com.lc.pojo.Cat"/>
    <bean id="dog" class="com.lc.pojo.Dog"/>

    <bean id="people" class="com.lc.pojo.People" autowire="byName">
        <property name="name" value="Lc"/>
    </bean>
</beans>
```

但是，一旦改了这里的上面的 id，就找不到了。因为 ByName 的意思就是自动查找和自己对象 set 方法后面的值对应的 BeanId，找不到自然报错。

### ByType

顾名思义，如果上面的 Id 不一样，但是有符合类型的 Bean，那么可以使用 ByType，它也会自动查找。

```xml
<bean id="people" class="com.lc.pojo.People" autowire="byType">
    <property name="name" value="Lc"/>
</bean>
```

但是，如果有两个 Dog 或者 Cat，直接报错，压根跑不动，和 ByName 一样，要求都是全局唯一的。

### 注解实现 Autowire

其实在这里直接写自动是不推荐的，我们更喜欢使用注解；因为这样不容易被忘记。

另外，JDK 1.5 支持注解，Spring 2.5 就支持注解了，这个东西还是很好用的。

---

要使用注解，需要注意：

1. 导入约束
2. 配置注解的支持

这里的支持其实就是多了一个 `xmlns:context`，在 beans 标签中以及下面添加一条：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context.xsd
">

    <!--开启注解支持-->
    <context:annotation-config/>
</beans>
```

> 其实就是复制一份原本的，然后改一下最后面的 beans 为 context 而已，后面的 AOP 也是一样的原理。

#### @Autowired

既然要使用注解，那么我们的 xml 文件保留最基本的东西即可：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context.xsd
">

    <!--开启注解支持-->
    <context:annotation-config/>

    <bean id="dog" class="com.lc.pojo.Dog"/>
    <bean id="cat" class="com.lc.pojo.Cat"/>
    <bean id="people" class="com.lc.pojo.People"/>
</beans>
```

随后，修改一下我们的代码，使用注解实现自动装配。

```java
package com.lc.pojo;

import org.springframework.beans.factory.annotation.Autowired;

public class People {
    // 使用注解
    @Autowired
    private Cat cat;
    @Autowired
    private Dog dog;
    private String name;
	// 省略非必要代码
}
```

现在就可以正常运行了，和之前一样。

![image](../../../../_attachments/image-20260308223114-kn8y0x9.png)

---

另外，由于我们使用了这个注解，甚至都不需要写 set 方法了，因为注解是通过反射实现的，就很棒。

当然，前提是我们自动装配的属性在 IoC 容器中存在，且符合 ByName 要求。

> [!tip]
> 科普一下，这个注解后面可以跟一个 required，
>
> 默认是 true，如果设置为了 false，则这个属性可以为 null，否则不能为空：
>
> ```java
> @Autowired(required = false)
> private Cat cat;
> ```
>
> 这种情况下，代表允许这个属性为空。

#### @Qualifier

默认来说，我们的 Autowired 也是根据名字走的，但是如果我们的名字肯定不是很简单的呢？那么我们可以配合使用这个注解。

```java
@Autowired
Qualifier(value = "dog222")
private Dog dog;
```

这个时候，Spring 的自动装配就会去找这个叫做 dog222 的 Bean 了，不存在仍然会报错。

![image](../../../../_attachments/image-20260308223900-vtarb51.png)
