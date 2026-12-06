## 初始化项目

这里使用 IDEA 进行开发，直接在创建项目的时候，选择这个面板就可以创建了：

![image](../../../../_attachments/image-20260313133648-ff09wup.png)

然后点击下一步，这里需要选择下面对应的技术，我们可以不选，后面需要的时候进行配置即可。

![image](../../../../_attachments/image-20260313133717-4491fvm.png)

创建后刷新一下 Maven 依赖，等待 Maven 初始化项目，随后就可以查看这个项目自带的 Application 代码了：

```java
package com.kaede.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SpringBootTestApplication {

    public static void main(String[] args) {
        SpringApplication.run(SpringBootTestApplication.class, args);
    }

}
```

这里什么都不需要改，直接点击 IDEA 边上的运行按钮，我们的 SpringBoot 项目就启动成功了！

![image](../../../../_attachments/image-20260313134025-k7qnmz7.png)

这里直接结束是因为我们这个项目就是个空壳子，没有引入 SpringMVC，啥都没有，所以启动后就自动关闭了。

## 配置文件

查看目录，resources 中有一个 `application.properties` 文件，这就是 SpringBoot 的配置文件，不过并不是用来实例化对象的。

现代来说，我们更喜欢使用 yml 文件，可以将后缀改为 `.yml`，然后清空其中内容即可（反正默认也没什么配置）。
