## 创建 Maven 项目

由于现代的 IDEA 基本都直接捆绑 Maven 了，所以我们啥都不需要配置；如果发现没有 Maven，可以在这个页面看一下，是否是已捆绑：

![image](../../../../_attachments/image-20260307183425-v8a9zmt.png)

捆绑了就不用管了，直接创建 Maven 项目即可：（一定不要选错了，不然可能就不是 Maven 项目）

![image](../../../../_attachments/image-20260307183536-7a1akss.png)

随后，我们的项目就创建好了，并且默认打开这个 `pom.xml` 文件。

## Hello World

主程序一般放在 `main/java` 目录中，可以带着包一起创建：

![image](../../../../_attachments/image-20260307183909-scf1e4a.png)

随后就是和普通的开发一样，psvm 走起：

```java
package com.kaede;

public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello World from maven!");
    }
}
```

然后点击运行就可以了；同时可以看到，左边多了一个 Target 目录，它保存了编译的字节码文件和包文件之类的：

![image](../../../../_attachments/image-20260307184042-fpfjs5s.png)

至此，我们成功的使用 Maven 输出 Hello World 了！

## Maven 的坐标

在 `pom.xml` 中，有一段这个代码：

```xml
<groupId>org.example</groupId>
    <artifactId>test-java</artifactId>
<version>1.0-SNAPSHOT</version>
```

其实这个东西就是 Maven 的坐标，即：

- 资源的唯一标识，通过该坐标可以唯一定位资源的位置
- 使用坐标来定义项目或者引入项目中需要的依赖

它主要由三个部分组成：

1. `groupId`：定义当前 Maven 项目隶属组织的名称，一般都是域名反写
2. `artifactId`：定义当前 Maven 项目名称，通常是模块名称
3. `version`：定义当前项目版本号（一种规范：后缀为 SNAPSHOT 代表当前为不稳定、开发中的版本；为 RELEASE 则代表功能稳定，发行版本）

## 导入 Maven 项目

在 IDEA 中，推荐使用右边的 Maven 面板来导入项目：

![image](../../../../_attachments/image-20260307184724-je1dndy.png)

点击以后，选择目标项目的 `pom.xml` 文件即可导入。

> [!tip]
> 导入项目的过程中，建议把目标项目复制到自己的项目里面再导入，不建议从别的地方随便导入
>
> 不然后面管理会有些麻烦
