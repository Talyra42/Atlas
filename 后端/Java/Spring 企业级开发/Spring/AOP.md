## 什么是 AOP

AOP，意为面向切面编程，通过预编译的方式和运行时动态代理，实现程序功能统一维护的一种技术。

AOP 是 OOP 的延续，是软件开发中的一个热点，也是 Spring 中的一个重要内容，是函数式编程的一种衍生特性。

利用 AOP 可以对业务逻辑的各个部分进行隔离，从而使得业务逻辑各部分之间的耦合度降低，提高程序的可重用性，提升开发效率。

## AOP 在 Spring 的作用

提供了声明式的事务，允许用户自定义切面。

- 横切关注点：跨越应用程序多个模块的方法或者功能，与业务逻辑无关，但是是我们需要关注的部分（日志、安全、缓存、事务等）
- 切面：横切关注点被模块化的特殊对象，一个类
- 通知：切面必须要完成的工作，类中的一个方法
- 目标：被通知对象
- 代理：向目标对象应用通知之后创建的对象
- 切入点：切面通知执行的地点的定义
- 连接点：与切入点匹配的执行点

![image](../../../../_attachments/image-20260309104320-u08p7c4.png)

SpringAOP 中，通过 Advice 定义横切逻辑，Spring 中支持 5 种类型的 Advice：

- 前置通知
- 后置通知
- 环绕通知
- 异常抛出通知
- 引介通知

## 使用 Spring 实现 AOP

### 环境搭建

这里需要导入一个依赖包：

```xml
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
    <version>1.9.4</version>
</dependency>
```

然后就可以使用了，创建一个 UserService:

```java
package com.lc.service;

public interface UserService {
    public void add();

    public void delete();

    public void update();

    public void query();
}
```

然后来实现它，创建 UserServiceImpl：

```java
package com.lc.service;

public class UserServiceImpl implements UserService {

    @Override
    public void add() {
        System.out.println("增加了一个用户");
    }

    @Override
    public void delete() {
        System.out.println("删除了一个用户");
    }

    @Override
    public void update() {
        System.out.println("修改了一个用户");
    }

    @Override
    public void query() {
        System.out.println("查询了一个用户");
    }
}
```

### Spring 接口实现

比如我们现在需要日志，那么可以写一个 Log 类出来：

```java
package com.lc.log;

import org.springframework.aop.MethodBeforeAdvice;
import org.springframework.lang.Nullable;

import java.lang.reflect.Method;

public class Log implements MethodBeforeAdvice {
    @Override
    public void before(Method method, Object[] args, @Nullable Object target) throws Throwable {
        // method: 要执行的目标对象的方法；args: 参数；target: 目标对象
        System.out.println(target.getClass().getName() + "的" + method.getName() + "被执行了");
    }
}
```

可以看到，这个代码就很纯粹了，没有写太多的代理之类的，就是专注于业务部分。

同理，可以写一个 AfterLog 类，还是只需要实现对应接口就好：

```java
package com.lc.log;

import org.springframework.aop.AfterReturningAdvice;
import org.springframework.lang.Nullable;

import java.lang.reflect.Method;

public class AfterLog implements AfterReturningAdvice {

    @Override
    public void afterReturning(@Nullable Object returnValue, Method method, Object[] args, @Nullable Object target) throws Throwable {
        // 可以看到参数基本一致，就是多了一个返回值而已
        System.out.println("执行了方法" + method.getName() + ", 返回结果为" + returnValue);
    }
}
```

接下来，我们需要把这些类注册到 Spring 中，使用熟悉的配置文件：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/aop
       http://www.springframework.org/schema/aop/spring-aop.xsd
">

    <!-- 注册类 -->
    <bean id="userService" class="com.lc.service.UserServiceImpl"/>
    <bean id="log" class="com.lc.log.Log"/>
    <bean id="afterLog" class="com.lc.log.AfterLog"/>

    <!-- 配置AOP -->
    <aop:config>
        <!-- 切入点 后弥漫的参数就是作用范围，目标对象的什么方法 -->
        <aop:pointcut id="point" expression="execution(* com.lc.service.UserServiceImpl.*(..))"/>

        <!-- 执行环绕增强 需要设置环绕和对应的切入点 -->
        <aop:advisor advice-ref="log" pointcut-ref="point"/>
        <aop:advisor advice-ref="afterLog" pointcut-ref="point"/>
    </aop:config>
</beans>
```

> [!tip]
> 这里的 xsi 顺序绝对不能错，否则会由于顺序问题报错

接下来就可以进行使用了，创建测试类：

```java
import com.lc.service.UserService;
import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class MyTest {
    public static void main(String[] args) {
        ApplicationContext context = new ClassPathXmlApplicationContext("application.xml");
        UserService userService = (UserService) context.getBean("userService");

        userService.add();
        userService.delete();
    }
}
```

然后就可以正常输出了：

```plaintext
com.lc.service.UserServiceImpl的add被执行了
增加了一个用户
执行了方法add, 返回结果为null
com.lc.service.UserServiceImpl的delete被执行了
删除了一个用户
执行了方法delete, 返回结果为null
```

### 自定义类实现

刚才我们使用的是别人写好的接口，其实比较复杂；我们其实完全可以自定义实现，比如随便写一个包含方法的类：

```java
package com.lc.log;

public class DiyPointCut {
    public void before(){
        System.out.println("== 执行方法前 ==");
    }

    public void after(){
        System.out.println("== 执行方法后 ==");
    }
}
```

然后我们也可以直接使用这个东西：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/aop
       http://www.springframework.org/schema/aop/spring-aop.xsd
">

    <!-- 注册类 -->
    <bean id="userService" class="com.lc.service.UserServiceImpl"/>
    <bean id="log" class="com.lc.log.Log"/>
    <bean id="afterLog" class="com.lc.log.AfterLog"/>

    <!-- 自定义类 -->
    <bean id="diyPointCut" class="com.lc.log.DiyPointCut"/>

    <!-- 配置AOP -->
    <aop:config>
        <!--自定义切面-->
        <aop:aspect ref="diyPointCut">
            <!--切入点-->
            <aop:pointcut id="point" expression="execution(* com.lc.service.UserServiceImpl.*(..))"/>
            <!-- 通知 -->
            <aop:before method="before" pointcut-ref="point"/>
            <aop:after method="after" pointcut-ref="point"/>
        </aop:aspect>
    </aop:config>
</beans>
```

对比上面直接使用 adviser，这里就是单独的设置了前面和后面的方法，执行效果一样的：

```plaintext
== 执行方法前 ==
增加了一个用户
== 执行方法后 ==
== 执行方法前 ==
删除了一个用户
== 执行方法后 ==
```

这种方式相对来说比较简单，主要就是切面的定义。

### 注解实现

还是一样，创建一个 Diy 类，但是这个类可以使用注解：

```java
package com.lc.log;

import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;

@Aspect // 标注这个类为切面
public class AnnotationPointCut {
    // 可以写对应的方法
    // 通过注解标记执行的位置
    @Before("execution(* com.lc.service.UserServiceImpl.*(..))")
    public void before() {
        System.out.println("方法执行前");
    }

    @After("execution(* com.lc.service.UserServiceImpl.*(..))")
    public void after() {
        System.out.println("方法执行后");
    }
}
```

无论如何，我们还是需要用一下配置文件：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/aop
       http://www.springframework.org/schema/aop/spring-aop.xsd
">

    <!-- 注册类 -->
    <bean id="userService" class="com.lc.service.UserServiceImpl"/>
    <bean id="log" class="com.lc.log.Log"/>
    <bean id="afterLog" class="com.lc.log.AfterLog"/>

    <bean id="annotationPointCut" class="com.lc.log.AnnotationPointCut"/>

    <!-- 开启注解支持 -->
    <aop:aspectj-autoproxy/>
</beans>
```

> [!tip]
> 甚至如果我们直接加上 `@Component`，配置文件只写一个开启支持就行

运行结果也是保持一致：

```plaintext
方法执行前
增加了一个用户
方法执行后
方法执行前
删除了一个用户
方法执行后
```
