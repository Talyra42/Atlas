# 引言

之所以写这篇文章，是因为自从使用了类似于 Claude Code、Codex 之类的编程工具以后，由于 Java 的代码一般也是 AI 直接写了，所以我一般也就直接让 AI 运行了；这个时候，AI 会自动去调用系统的 Maven 来跑整个项目。

既然都是让 AI 来跑了，我们也不怎么主动去写代码，为什么我们还需要安装 IDEA 以及其他的那么重的编辑器呢？能不能直接在 VSCode 配置好所有需要的东西，然后不再安装 IDEA 呢？

我觉得是肯定可以的，下面是我的实践过程。（以下操作均在 Linux 环境下执行）

# 配置 Java 环境

一般来说，在 Linux 上配置 Java 环境，我们会使用 SDKMAN 来配置；如果还没有安装，则先执行：

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

随后安装 Java 和 Maven 环境：

```bash
# 看看有哪些 Java 版本(可选)
sdk list java

# 装一个 LTS,比如 Temurin 21
sdk install java 21.0.7-tem

# 装 Maven
sdk install maven
```

验证一下是否安装成功：

```bash
java -version
mvn -version
echo $JAVA_HOME # SDKMAN 会自动设置好,类似 ~/.sdkman/candidates/java/current
```

# 装 VSCode 和 Java 扩展

对于 VSCode，这里就不多说了，直接说需要安装的扩展：

![image](../../../_attachments/image-20260719173549-5rtxk9l.png)

认准微软，微软这块做的还是很好的，直接安装就好。

# 让 VSCode 找到 Java

在 IDEA 中，我们可以显式地配置 Java，但是在 VSCode 中，则有一些不太一样。

首先，如果直接打开一个 Java 项目，那么 VSCode 会默认使用环境变量中的 `JAVA_HOME` ​作为使用的 Java。

但是如果需要额外配置，比如我们希望，某个项目使用的 Java 是另外一个版本的 Java，则需要在项目中告诉 VSCode 这个 Java 的路径是什么：

```json
{
  "java.configuration.runtimes": [
    {
      "name": "JavaSE-21",
      "path": "/home/username/.sdkman/candidates/java/21.0.7-tem",
      "default": true
    }
  ]
}
```

后续就会出现一个数组了，需要切换 Java 选择就好。

# 创建一个新的项目

虽然没了 IDEA，但是我们仍然可以通过类似于脚手架的方式创建项目。

直接在 VSCode 中使用快捷键 `Ctrl + Shift + P`​，然后输入 `Java: Create Java Project`：

![image](../../../_attachments/image-20260719174038-a49ws0w.png)

这里会让我们选择一个构建工具，这里只是练手，就创建一个 Maven 项目了，点击以后，我们也可以选择一些需要的工件，VSCode 会帮我们顺手安装好：

![image](../../../_attachments/image-20260719174152-8tuq3bi.png)

这里由于我们还是测试，就选择无工件了；之后配置一下项目的包名之类的东西，就可以看到右下角出现的提示信息了：

![image](../../../_attachments/image-20260719174256-5lj9y53.png)

点击以后，就会打开项目所在的目录了：

![image](../../../_attachments/image-20260719174320-l3oh09f.png)

之后打开一个 Java 文件，就可以看到在 main 方法上的 Run 和 Debug 了：

![image](../../../_attachments/image-20260719174517-nuwduhf.png)

至此，我们就打通了 VSCode 的完整运行流程啦！
