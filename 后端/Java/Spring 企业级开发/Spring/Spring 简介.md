## 初识 Spring

Spring，顾名思义，就是春天，给我们的 Java 开发带来了春天。

Spring 其实是一个家族，可以前往 [Spring 官网](https://spring.io/) 看看：

![image](../../../../_attachments/image-20260308122347-62p1oy2.png)

Spring 包含了非常多的东西，可以在 Projects 里面看到它所有的技术：

![image](../../../../_attachments/image-20260308122434-i7i4rzd.png)

这里越靠前就是越重要，使用度越高的项目，可以看到：目前的 Spring 已经不仅仅是一个项目了，而是一整个完整的生态，我们可以根据自己的需要选择不同的 Spring 技术，组合起来开发项目。

这也叫做 **Spring 全家桶**。

一般来说，我们主要学习下面这些：

- Spring Framework：一切的基石，所有的其他技术都依赖于这个。
- Spring Boot：可以在简化开发的基础上，加速开发，主要用来提高开发速度。
- Spring Cloud：分布式开发相关的技术。

这三个技术，基本就可以应对企业级开发的几乎所有技术了。

Spring 的理念就是：向后兼容，代码标准，针对企业应用开发而实现；简单说，就是使现有的技术更加易用，它本身就是一个大杂烩，整合了现有的技术框架。

## Spring 的历史

最早开始是 2002 年，推出了 Interface 21，后来经过很多很多次的迭代，才成为了 Spring（2004.3.24）；开发者为 Rod Johnson，音乐学博士，他的理论是不要重复造轮子，所以开发了 Spring 框架。

## Spring 的优点

优点很多，第三点尤为重要，这也是学习的重点：

- Spring 是免费开源的容器框架
- Spring 是一个轻量级的、非入侵式的框架
- 控制反转、面向切面编程
- 支持事务处理，对框架整合的支持

> [!note]
> 总结的话：Spring 就是一个轻量级的控制反转和面向切面编程的框架。

## Spring 系统架构

Spring Framework 是 Spring 生态圈中最基础，也是最顶级的项目，其他的项目都是基于这个项目进行的，它的系统架构经过了若干个版本的演进。

![image](../../../../_attachments/image-20260308123118-o908wiy.png)

对于新版本来说，没有新的架构图了，因为 Spring 4 系列的架构已经趋于稳定了。

后面真正开发的时候，我们使用的最多的还是下面这些：

- Spring Boot：快速开发脚手架，可以快速开发单个微服务，约定大于配置
- Spring Cloud：基于 Spring Boot 实现

现在大多数公司都基于 Spring Boot 和 Spring Cloud 实现，学习 Spring Boot 的前提是完全掌握 Spring 和 Spring MVC。
