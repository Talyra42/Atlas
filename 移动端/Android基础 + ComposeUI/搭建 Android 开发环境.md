> [!tip]
> 学习目标
>
> - 快速搭建 Android 开发环境，编写第一个 helloworld 程序
> - 熟悉 Android studio 软件

## Android studio 开发环境

- Android studio 版本：**Panda 4**
- JDK 版本：17

> [!warning]
> 📢提示：尽量使用和课程一致的版本，以避免不必要的问题

## 下载 Android Studio

- AndroidStudio: [下载地址](https://developer.android.google.cn/studio?hl=zh-cn)
- 安装细节: [电脑配置说明](https://developer.android.google.cn/studio/install?hl=zh-cn)
- Android studio 特别占用内存，所以请确保你的电脑的内存大于 16 个 G
- 官网版本更新很快，可能当你在官网看到的最新版本已经不是这个版本，如果需要课程对应的版本，这里提供百度网盘地址，[点此获取](https://pan.baidu.com/s/1ViwDFI3EzLubKOj5Zur5-w?pwd=59tw)

> [!warning]
> 📢注意事项：
>
> - 软件安装路径，SDK 路径，项目路径，都不要包含中文

## 安装 Android studio

- 欢迎面板

![](../../_attachments/android01-fig00-20261113111631-7nc1qxs.png)

![](../../_attachments/android01-fig01-20261113111631-q9ab88m.png)

- 安装路径

![](../../_attachments/android01-fig02-20261113111631-4iptkew.png)

![](../../_attachments/android01-fig03-20261113111631-w4y34si.png)

- 安装完成

![](../../_attachments/android01-fig04-20261113111631-76asimn.png)

- 是否发送统计信息到 Google

![](../../_attachments/android01-fig05-20261113111631-yx67e3r.png)

- 如果出现 Proxy 弹窗，一定记得要选择 cancel

![](../../_attachments/android01-fig06-20261113111631-jadeodu.png)

- 设置面板

![](../../_attachments/android01-fig07-20261113111631-lom91vk.png)

- 修改 SDK 路径

![](../../_attachments/android01-fig08-20261113111632-ttweipt.png)

- 同意协议

![](../../_attachments/android01-fig09-20261113111632-zzljc97.png)

> [!warning]
> 说明：关于 Java(JDK)
> 早期学习 Android 开发的时候，必须先自己安装好 Java(JDK)，并配置好环境变量，现在 Android studio 已经内置了 JDK，不需要我们自己安装 JDK，也不需要配置 JDK 环境变量。

![](../../_attachments/android01-fig10-20261113111632-ahk7dbr.png)

![](../../_attachments/android01-fig11-20261113111632-yxdp3ur.png)

## 新建项目

- Android studio 内置了很多模板，不同的模板新建的项目功能有所不同
- 选择 ​`New Project`​，开发传统 xml 布局的 Android 项目，模板选择 ​`Empty Views Activity`, 如下所示:

![](../../_attachments/android01-fig12-20261113111632-nwuj6no.png)

- 进入项目配置面板

> [!warning]
> 很多小伙伴在项目配置面板发现无法切换语言选项，是因为在上一步的配置中，模板选成了​ `composer`​，这是区别于​ `xml` ​布局开发的另外一种安卓开发方式，​`composer` ​只能使用​ `kotlin`​，所以如果要使用​ `Java` ​语言或者​ `xml` ​布局开发，请选对模板

![](../../_attachments/android01-fig13-20261113111632-amz8ezy.png)

点击 finish，则新建项目完成

- **proxy 代理**

选择 cancel

![](../../_attachments/android01-fig14-20261113111632-pglgkqb.png)

## 编译项目

![](../../_attachments/android01-fig15-20261113111632-8go5z7m.png)

- 如图所示，等待项目同步(sync)，同步的过程中会下载大量的依赖或者 gradle
- 第一次安装的过程中，时间可能会比较漫长，特别是所使用的网络不好的时候，因为 Android 的很多资源都在国外

> [!warning]
> **问题来了: Gradle 是什么?**
> **Gradle 是 Android Studio 项目里的“自动打包工” + “库管家”。**
> **它主要干两件大事：**
>
> 1. **自动打包成 App：**
>
> - 把你写的代码（Java/Kotlin）、图片、布局文件等“原材料”。
> - 按照你设定的规则（在 ​`build.gradle` 文件里写的）。
> - 自动**编译、处理、组合、签名**，最终生成能在手机上安装运行的 ​`APK`​ 或 ​`AAB` 安装包文件。
>
> 1. **自动管库（依赖管理）：**
>
> - 当你的项目需要用别人的代码库（比如网络请求库、图片加载库）时。
> - 你只需要在 ​`build.gradle`​ 里写一行，告诉它库的名字和版本（例如：​`implementation 'com.squareup.retrofit2:retrofit:2.9.0'`）。
> - Gradle 就会**自动去网上下载**这个库，**并把它放进你的项目里**，不用你手动找、手动拷。
>   **简单总结：**
> - **没有 Gradle：**  你得自己一步步手动编译、处理资源、找库、拷库、签名打包... 非常麻烦易错。
> - **有了 Gradle：**  你点一下“运行”按钮，它就自动把上面所有步骤搞定，把 App 装到手机或生成安装包。它还帮你轻松管理项目中用到的各种第三方库。
>   **所以，Gradle 就是 Android 开发中负责“自动化构建”和“依赖管理”的核心工具。**
>   那个 ​`build.gradle` 文件就是指挥它工作的“任务清单”。

![](../../_attachments/android01-fig16-20261113111632-qnhzvw1.png)

### Gradle 下载慢解决办法

> [!warning]
> - 方式一：手动下载 gradle 版本，并放到本机电脑 gradle 目录指定位置
> - 方式二：直接使用国内的镜像地址

项目中的 gradle 配置文件：​`gradle-wrapper.properties`

![](../../_attachments/android01-fig17-20261113111632-xxmqyfn.png)

修改方式：

**手动配置：** 将地址复制到浏览器下载 gradle，下载完成后放到 gradle 目录指定路径下(不能自己解压)，再次 同步项目会自动解压

**自动配置：** 直接将镜像地址替换原始地址

国内常用的 gradle 镜像地址:

```json
//原始地址
distributionUrl=https\://services.gradle.org/distributions/gradle-8.0-bin.zip

//腾讯云镜像
distributionUrl=https\://mirrors.cloud.tencent.com/gradle/gradle-8.10.2-all.zip

//腾讯云镜像手动下载
https://mirrors.cloud.tencent.com/gradle/gradle-7.5-bin.zip
https://mirrors.cloud.tencent.com/gradle/gradle-8.10.2-all.zip

//阿里云镜像
distributionUrl=https\://mirrors.aliyun.com/macports/distfiles/gradle/gradle-6.9.1-all.zip
https://mirrors.aliyun.com/macports/distfiles/gradle/gradle-8.10.2-bin.zip

//华为云镜像
https://repo.huaweicloud.com/gradle/gradle-8.0-bin.zip
https://repo.huaweicloud.com/gradle/gradle-7.6.3-all.zip
```

或者下载压缩包到本地：

```bash
distributionUrl=file:///D:/android-studio/gradle/gradle-9.4.1-bin.zip
```

### 修改镜像, 开始下载

- 修改 gradle 的下载路径

![](../../_attachments/android01-fig18-20261113111632-ld54u7r.png)

- 修改镜像开始下载

![](../../_attachments/android01-fig19-20261113111632-2jzsvin.png)

![](../../_attachments/android01-fig20-20261113111632-ze9noe3.png)

## **maven 国内仓库**

### 什么是 maven？

Maven 仓库，简单来说，类似于前端里面的“包管理工具”。开发 Android 项目得有各种工具和库。

这 Maven 仓库，就是专门存这些“工具和库”的地方。

它把各种开源库、第三方工具都整合好了，啥时候需要，就去拿，非常方便！

### 为啥 Android 开发需要用 maven？

开发 Android，你得用各种库，比如: 网络请求、图片加载。

要是没有 Maven 仓库，你得一个个去网上找、下载，还得手动配置。

有了 Maven 仓库，你只要在​ `build.gradle` ​里写上一句:

比如: ​`implementation ("com.squareup.retrofit2:retrofit:2.9.0")`

它就自动帮你把东西拿过来，省心省力！

### 为什么要添加 Maven 国内仓库？

国内的 Maven 仓库（如阿里云、华为云、清华大学等）将常用的依赖库缓存到国内服务器上，相比直接访问国外的 Maven 中央仓库，下载速度大幅提升

### 在 Android studio 中如何配置？

新版本 Android studio，我们需要在​ `setting.gradle.kts` ​中配置 Maven 仓库，同时需要区分 gradle 的版本，Gradle8.0 前后的写法有点不同:

- Gradle8.0 以下写法

```kotlin
maven { url 'https://maven.aliyun.com/repository/google' }
maven { url 'https://maven.aliyun.com/repository/central' }
maven { url 'https://maven.aliyun.com/repository/public' }
maven { url 'https://maven.aliyun.com/repository/gradle-plugin' }
maven { url 'https://maven.aliyun.com/repository/apache-snapshots' }
maven { url "https://maven.aliyun.com/nexus/content/groups/public/" }
maven { url "https://mvnrepository.com"}
maven { url 'https://jitpack.io' }
```

- Gradle 8.0 新版写法

```kotlin
maven { url = uri("https://maven.aliyun.com/repository/google") }
maven { url = uri("https://maven.aliyun.com/repository/releases") }
maven { url = uri("https://maven.aliyun.com/repository/central") }
maven { url = uri("https://maven.aliyun.com/repository/public") }
maven { url = uri("https://maven.aliyun.com/repository/gradle-plugin") }
maven { url = uri("https://maven.aliyun.com/repository/apache-snapshots") }
maven { url = uri("https://maven.aliyun.com/nexus/content/groups/public/") }
maven { url = uri("https://jitpack.io") }
```

- 项目中配置

```kotlin
pluginManagement {
    repositories {
        maven { url = uri("https://maven.aliyun.com/repository/google") }
        maven { url = uri("https://maven.aliyun.com/repository/releases") }
        maven { url = uri("https://maven.aliyun.com/repository/central") }
        maven { url = uri("https://maven.aliyun.com/repository/public") }
        maven { url = uri("https://maven.aliyun.com/repository/gradle-plugin") }
        maven { url = uri("https://maven.aliyun.com/repository/apache-snapshots") }
        maven { url = uri("https://maven.aliyun.com/nexus/content/groups/public/") }
        maven { url = uri("https://jitpack.io") }

        google {
            content {
                includeGroupByRegex("com\\.android.*")
                includeGroupByRegex("com\\.google.*")
                includeGroupByRegex("androidx.*")
            }
        }
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        maven { url = uri("https://maven.aliyun.com/repository/google") }
        maven { url = uri("https://maven.aliyun.com/repository/releases") }
        maven { url = uri("https://maven.aliyun.com/repository/central") }
        maven { url = uri("https://maven.aliyun.com/repository/public") }
        maven { url = uri("https://maven.aliyun.com/repository/gradle-plugin") }
        maven { url = uri("https://maven.aliyun.com/repository/apache-snapshots") }
        maven { url = uri("https://maven.aliyun.com/nexus/content/groups/public/") }
        maven { url = uri("https://jitpack.io") }

        google()
        mavenCentral()
    }
}

rootProject.name = "DemoOne"
include(":app")
```

## 安卓模拟器

### 安装模拟器

模拟器主要分为两种，Android studio 自带模拟器和第三方模拟器，推荐使用第三方模拟器，对新手友好，不容易出问题

> [!tip]
> [雷电模拟器](https://www.ldmnq.com/?n=6000)
> Android studio 无法识别模拟器的问题
>
> - 有时候会出现无法识别到模拟器，可以重启模拟器或者 Android studio 试试
> - 端口号占用，比如电脑上安装了一些手机助手，360 等手机助手进程，需要关闭这些软件

### 模拟器加速

如下图所示，如果安装或者创建模拟器的过程中出现这个弹窗，点击 OK

可以提供模拟器的性能

![](../../_attachments/android01-fig23-20261113111633-igu6c6k.png)

## 模拟器语言切换

**切换系统语言**

打开模拟器，找到 **settings - System - Languages - System Languages - add a language**

滑动到底部，找到简体中文，长按拖动和英文交换顺序

![](../../_attachments/android01-fig24-20261113111634-isf1oac.png)

![](../../_attachments/android01-fig25-20261113111634-1phzff9.png)

弹窗提示是否切换到简体中文，点击 change 进行切换，至此完成系统语言的切换。

## 运行 helloworld

准备工作做完后，我们就可以运行项目了

![](../../_attachments/android01-fig26-20261113111634-cusknkr.png)

## 切换预览视图

在开发环境中，最常使用的两种预览视图：

1. **Android 视图**：

- 以模块化的结构展示项目文件
- 便于开发者快速定位和管理与 Android 开发相关的资源和代码文件

2. **Project 视图**：

- 提供项目的完整文件目录结构
- 能够清晰地展示整个项目的文件组织全貌
- 方便开发者全面了解项目布局和文件层级关系

![](../../_attachments/android01-fig27-20261113111634-5lru6lg.png)

![](../../_attachments/android01-fig28-20261113111634-icy6b4l.png)

## 熟悉 Android studio 项目目录结构

有时候我们拿到一些 Android 项目，发现无法成功编译。原因在于这些源代码最初是基于 Eclipse 开发的，而 Android Studio 无法直接识别其为 Android Studio 项目。

所以, 我们需要先了解 Android Studio 项目的基本目录结构：

> [!tip]
> **主要目录结构:**
>
> 1. **app 文件夹**
>
> - 这是最主要的模块目录，包含了应用的全部源代码和资源文件
>
> 2. **app/src/main**
>
> - java/ - 存放 Java/Kotlin 源代码文件
> - res/ - 存放所有资源文件
> - layout/ - XML 布局文件
> - drawable/ - 图片和图形资源
> - values/ - 字符串、颜色、主题等配置
> - mipmap/ - 应用图标文件
> - AndroidManifest.xml - 应用配置文件
>
> 3. **app/build**
>
> - 编译生成的文件目录
> - 包含应用的构建输出，如 APK 文件
>
> 4. **gradle**
>
> - Gradle 包装器文件
> - 确保项目使用正确版本的 Gradle **重要配置文件:**
>
> 5. **build.gradle (Project)**
>
> - 项目级别的构建配置
> - 定义项目共用的仓库和依赖
>
> 6. **app/build.gradle**
>
> - 模块级别的构建配置
> - 定义应用的具体配置，如：
> - 编译 SDK 版本
> - 最小支持 SDK 版本
> - 应用依赖库
>
> 7. **settings.gradle**
>
> - 项目设置文件
> - 定义项目包含的模块
>
> ---
>
> **开发中最常用的目录**
>
> 1. **app/src/main/java/**
>
> - 这里是主要工作目录
> - 存放所有的 Java/Kotlin 代码文件
>
> 2. **app/src/main/res/layout/**
>
> - 存放所有的界面布局文件
> - 使用 XML 定义用户界面
>
> 3. **app/src/main/res/values/**
>
> - strings.xml - 字符串资源
> - colors.xml - 颜色定义
> - themes.xml - 应用主题样式

## 代码补全

在 Android studio 中，有一个功能是默认启用的，那就是代码补全（Code Completion），通俗的理解，就是当我们写代码时，Android studio 提供的代码提示，这个提示规则有如下两种：

Match case(匹配规则):

- First letter only 第一个字母必须匹配，包括大小写
- All letters 所有字母必须匹配，包括大小写

我们一定要取消勾选“Match Case”选项，意思就是不需要仅匹配首字母，更不需要匹配所有字母

![](../../_attachments/android01-fig29-20261113111634-j1j0tp0.png)

## Android Studio 插件

**概念**：简单理解，插件就是给 Android Studio 添加“超能力”的小工具包。

**安装插件：**

打开 settings - Plugins，搜索需要的插件

![](../../_attachments/android01-fig30-20261113111634-usd1dk1.png)

## AI 代码辅助插件

插件中心搜索：tongyi ，安装通义灵码插件，安装完成后，重启 Android studio

![](../../_attachments/android01-fig31-20261113111634-zlceog1.png)

登录后，可以查看状态，建议勾选本地模型补全

![](../../_attachments/android01-fig32-20261113111634-n3rqrvu.png)

## 真机调试

> [!tip]
> **为什么需要真机调试？**
> 在 Android 开发中，真机调试通常是必要的，主要原因在于 Android 模拟器（如 Android Studio 的 AVD）无法完全模拟真实设备的硬件和系统特性
>
> - 摄像头：模拟器无物理摄像头，无法测试拍照/录像功能。
> - 传感器（重力感应、陀螺仪、气压计等）：模拟器仅支持基础传感器模拟，精度和实时性不足。
> - GPS 定位：模拟器依赖虚拟定位（需手动配置），无法完全模拟真实 GPS 信号漂移或环境干扰。
> - NFC/蓝牙：模拟器需通过软件模拟，实际测试需真机。
> - 生物识别（指纹/人脸识别）：模拟器不支持硬件级生物识别功能。

真机调试分为两种：

- USB 调试，即通过数据线连接安卓手机进行调试 **(讲这个)**
- WiFi 调试 ( android 手机的系统版本必须大于等于 11 )

### 开发者选项

**Android 设备上打开开发者选项**

1. **找到“关于手机”**

- 打开设备的​ `设置`
  - 在设置菜单中，找到​ `关于手机`​**或**​`关于平板电脑` ​选项

2. **找到构建号**

- 在“关于手机”页面中，找到​ `软件版本` ​选项

3. **连续点击**​`软件版本`

- 快速连续点击​ `软件版本`​**选项** 7 次。每次点击后，屏幕会提示“您已点击 X 次”，直到提示“您已处于开发者模式”。
- 完成后，开发者选项就会被解锁。

如下图所示:

![](../../_attachments/android01-fig33-20261113111634-9xf2z8m.png)

### usb 调试

以下是具体步骤：

1. 连接设备：首先使用 USB 线将你的 Android 设备连接到电脑。
2. 启用 USB 调试：
3. 回到设置菜单，你现在应该能看到一个新的选项：​`开发者选项`​。(有的手机在二级菜单下，如其他设置)，进入​ `开发者选项`​，然后向下滚动找到并启用​ `USB调试`。
4. 允许 USB 调试：
5. 当你首次通过 USB 将设备连接到电脑时，设备会弹出一个对话框询问是否允许 USB 调试。勾选并点击确定，允许使用这台计算机进行调试。

![](../../_attachments/android01-fig34-20261113111634-fh746hf.png)

> [!warning]
> **没有出现授权弹窗，Android studio 无法识别到手机**
> 常见的已知情况有：
>
> - 数据线有问题，我就遇到过，更换数据线后就能识别到手机
> - 部分手机可以在开发者选项中或者手机下拉通知栏，找到 USB 的配置，选择 MIDI 或者 USB 充电
