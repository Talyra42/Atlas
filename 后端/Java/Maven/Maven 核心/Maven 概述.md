![image](../../../../_attachments/image-20260307182454-w8c25qo.png)

如果感兴趣，可以直接前往 [Maven 官网](https://maven.apache.org/) 进行查看。

---

我们主要需要知道 Maven 的结构，首先是一个叫做 `pom.xml` 的文件，它描述了当前项目的信息，比如下面这些：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 项目信息 -->
    <groupId>org.example</groupId>
    <artifactId>test-java</artifactId>
    <version>1.0-SNAPSHOT</version>

    <!-- 当前项目的版本和字符集 -->
    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <!-- 当前项目的依赖 -->
    <dependencies>
        <!-- 可以使用多个依赖 -->
        <dependency>
            <groupId>commons-io</groupId>
            <artifactId>commons-io</artifactId>
            <version>2.16.1</version>
        </dependency>
    </dependencies>
</project>
```

这里的依赖会去本地目录和 Maven 的中央仓库进行寻找，本地没有就下载下来然后再关联；或者，还有私有仓库，配置私服以后，优先从私服进行下载，最后才是中央仓库。

私服就是私有服务器，由于是国内自己的服务器，所以下载的速度会快很多。

总结下，Maven 的仓库是用来储存和管理 jar 包的，并且其中有三类仓库，查找顺序分别为：

- 本地仓库
- 远程仓库（私服）
- 中央仓库

至于 Maven 的安装，由于 IDEA 目前都自带 Maven，这里就不多赘述了，直接用就行。
