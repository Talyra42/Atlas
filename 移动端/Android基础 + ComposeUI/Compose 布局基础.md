> [!tip]
> ## 本讲目标
>
> 掌握 Jetpack Compose 声明式 UI 的核心概念：​`@Composable`​、​`Modifier`、三大布局（Column/Row/Box）、基础组件（Text/Image/Icon/网络图片），能画出面试通中的静态界面。

## 一、什么是 Compose

### 1. 声明式 UI vs 命令式 UI

```plain
命令式（传统 XML）：
  1. 创建 TextView
  2. setText("你好")
  3. setColor(红色)
  4. 数据变了 → 再 setText、setColor...
  → 你告诉系统"怎么做"（一步步操作）

声明式（Compose）：
  Text("你好", color = 红色)
  → 你告诉系统"长什么样"，数据变了 UI 自动更新
```

### 2. @Composable 注解

所有 UI 组件都是带 ​`@Composable` 注解的函数：

```kotlin
@Composable
fun Greeting(name: String) {
    Text(text = "你好，$name！")
}
```

> 💡 **理解 @Composable**：

- 它是一个注解，告诉编译器"这个函数是 UI 组件"
- Compose 组件函数名首字母大写（如 ​`Greeting`​、​`HomeTopBar`）
- 不能有返回值（返回 Unit）
- 可以被其他 @Composable 函数调用

### 3. 第一个 Compose 界面

把 ​`Greeting`​ 组件放到 ​`setContent` 中，就能在手机上显示：

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            // MaterialTheme 提供 Material Design 默认样式
            MaterialTheme {
                Greeting("面试通")
            }
        }
    }
}

@Composable
fun Greeting(name: String) {
    Text(text = "你好，$name！")
}
```

运行后屏幕中央显示"你好，面试通！"。

> 💡 **setContent { }**  相当于传统开发的 ​`setContentView(R.layout.xxx)`，但里面直接写 Compose 组件，不需要 XML 文件。

## 二、Modifier 修饰符（重点）

`Modifier` 是 Compose 中最重要的概念，用于设置尺寸、间距、背景、点击等所有外观和行为。相当于 CSS 的集合。

### 1. 链式调用

```kotlin
@Composable
fun ModifierDemo() {
    Text(
        text = "你好",
        modifier = Modifier
            .fillMaxWidth()           // 填满宽度
            .padding(16.dp)           // 内边距
            .background(Color.Yellow) // 背景色
    )
}
```

运行后：一整行黄色背景的文字，文字四周有 16dp 的留白。

![](../../_attachments/android05-fig00-20261113112105-8cl99zy.png)

### 2. dp 和 sp 单位

```kotlin
@Composable
fun UnitDemo() {
    Column(modifier = Modifier.padding(16.dp)) {
        // dp = 密度无关像素，用于尺寸（宽高、间距、圆角）
        Box(modifier = Modifier
            .width(100.dp)            // 固定宽度 100dp
            .height(50.dp)            // 固定高度 50dp
            .background(Color(0xFF2196F3))  // 蓝色方块
        )

        Spacer(modifier = Modifier.height(8.dp))

        // sp = 缩放无关像素，用于字体大小
        Text("20sp字号", fontSize = 20.sp)
        Text("14sp字号", fontSize = 14.sp)
    }
}
```

![](../../_attachments/android05-fig01-20261113112105-awnl47c.png)

> 💡 **为什么用 dp 不用 px？**
>
> - 不同手机屏幕密度不同，用 px 会导致界面在不同手机上大小不一。
> - dp 会根据屏幕密度自动缩放，保证视觉一致。sp 和 dp 类似，但还会跟随系统字体大小设置缩放。

### 3. Color 颜色

```kotlin
@Composable
fun ColorDemo() {
    Column(modifier = Modifier.fillMaxWidth(), horizontalAlignment = Alignment.CenterHorizontally) {
        // 方式1：预设颜色
        Box(modifier = Modifier.size(60.dp).background(Color.Red))

        Spacer(modifier = Modifier.height(8.dp))

        // 方式2：ARGB 十六进制（最常用）
        // 0xFF=完全不透明，1A73E8=RGB色值
        Box(modifier = Modifier.size(60.dp).background(Color(0xFF1A73E8)))

        Spacer(modifier = Modifier.height(8.dp))

        // 方式3：带透明度
        Box(modifier = Modifier.size(60.dp).background(Color.Black.copy(alpha = 0.3f)))
    }
}
```

![](../../_attachments/android05-fig02-20261113112105-wc2phqm.png)

> 💡 **十六进制颜色格式**：​`0xAARRGGBB`
>
> - `AA` = Alpha（透明度），FF=不透明，00=全透明
> - `RR`​ = 红色，​`GG`​ = 绿色，​`BB` = 蓝色

**项目中的例子**：面试通中 ​`AppColors.MainColor = Color(0xFF1A73E8)`​（主色蓝），​`Color.Black.copy(alpha = 0.6f)` 用于加载弹窗遮罩。

### 4. 常用 Modifier 速查表

```kotlin
Modifier
    // 尺寸
    .width(100.dp)              // 固定宽度
    .height(50.dp)              // 固定高度
    .size(48.dp)                // 宽高相同
    .fillMaxWidth()             // 填满父容器宽度
    .fillMaxSize()              // 填满父容器
    .weight(1f)                 // 按比例分配空间（仅在 Row/Column 中）

    // 间距
    .padding(16.dp)             // 四周内边距
    .padding(horizontal = 16.dp, vertical = 8.dp)  // 分别设置

    // 外观
    .background(Color.White)    // 背景色
    .clip(RoundedCornerShape(8.dp))  // 圆角裁剪
    .border(1.dp, Color.Gray, RoundedCornerShape(8.dp))  // 边框

    // 交互
    .clickable { onClick() }    // 点击事件

    // 其他
    .aspectRatio(2.65f)         // 宽高比（宽:高 = 2.65:1）
    .offset(x = 10.dp, y = -4.dp)  // 偏移
```

### 5. Modifier 顺序很重要

```kotlin
@Composable
fun ModifierOrderDemo() {
    Row(modifier = Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceEvenly) {
        // padding 在 background 前面 → 外边距效果
        // 红色方块外面有 16dp 透明边距
        Box(modifier = Modifier
            .padding(16.dp)        // ← 外边距
            .background(Color.Red) // ← 红色背景
            .size(80.dp)
        )

        // padding 在 background 后面 → 内边距效果
        // 红色方块更大，文字内缩 16dp
        Box(modifier = Modifier
            .padding(16.dp)        // ← 和左边一样有外边距
            .background(Color.Red) // ← 红色背景（包含 padding 区域）
            .padding(16.dp)        // ← 内边距
            .size(80.dp),
            contentAlignment = Alignment.Center
        ) {
            Text("内", color = Color.White)
        }
    }
}
```

**规则**：Modifier 是**从左到右**依次应用的。先 ​`padding`​ 再 ​`background`​，padding 在背景外面；先 ​`background`​ 再 ​`padding`，padding 在背景里面。

> 💡 **项目中的例子**：面试通中搜索框的 ​`.clip(圆角).background(颜色)` 顺序——先裁剪圆角再设背景，背景才会跟着圆角走。

## 三、三大布局

### 1. Column — 垂直排列

```kotlin
@Composable
fun ColumnDemo() {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .background(color = Color.Red),
        horizontalAlignment = Alignment.CenterHorizontally,  // 水平居中
        verticalArrangement = Arrangement.spacedBy(16.dp)    // 子元素间距 16dp
    ) {
        Text("第一行", fontSize = 18.sp, modifier = Modifier.background(color = Color.Green))
        Text("第二行", fontSize = 18.sp, modifier = Modifier.background(color = Color.Green))
        Text("第三行", fontSize = 18.sp, modifier = Modifier.background(color = Color.Green))
    }
}
```

![](../../_attachments/android05-fig03-20261113112105-haatznp.png)

运行后：三行文字垂直排列，水平居中，每行之间间距 16dp。

|参数|作用|常用值|
| ----| --------| ------------------------------------|
|`horizontalAlignment`|水平对齐|Start / CenterHorizontally / End|
|`verticalArrangement`|垂直排列|Top / Center / Bottom / spacedBy(dp)|

> 💡 **项目中的例子**：面试通登录页整体布局 ​`Column { Logo区域; 输入框区域; 按钮区域 }` 就是垂直排列。

### 2. Row — 水平排列

```kotlin
@Composable
fun RowDemo() {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp),
        verticalAlignment = Alignment.CenterVertically,       // 垂直居中
        horizontalArrangement = Arrangement.SpaceBetween      // 两端对齐
    ) {
        Text("左", fontSize = 16.sp, color = Color.Red)
        Text("中", fontSize = 16.sp, color = Color.Green)
        Text("右", fontSize = 16.sp, color = Color.Blue)
    }
}
```

运行后：三个文字水平排列，垂直居中，左中右分别贴着两端和中间。

|参数|作用|常用值|
| ----| --------| ----------------------------------------------------------------|
|`verticalAlignment`|垂直对齐|Top / CenterVertically / Bottom|
|`horizontalArrangement`|水平排列|Start / Center / End / SpaceBetween / SpaceEvenly / spacedBy(dp)|

> 💡 **SpaceBetween vs SpaceEvenly**：
>
> - `SpaceBetween` → 第一个贴左，最后一个贴右，中间均匀分布
> - `SpaceEvenly` → 所有间距完全相同（包括两端到边缘的距离）

### 3. Box — 堆叠布局

```kotlin
@Composable
fun BoxDemo() {
    Box(
        modifier = Modifier.size(120.dp),
        contentAlignment = Alignment.Center  // 子元素居中
    ) {
        // 底层：蓝色背景方块
        Box(modifier = Modifier
            .size(120.dp)
            .background(Color(0xFF2196F3))
            .clip(RoundedCornerShape(8.dp))
        )
        // 上层：白色文字（后写的在上层）
        Text("叠加文字", color = Color.White, fontSize = 16.sp)
    }
}
```

运行后：蓝色圆角方块上面叠加白色文字，文字居中。

子元素按代码顺序**从下往上叠加**，后写的在上层。

> 💡 **项目中的例子**：面试通轮播图 ​`Box { HorizontalPager(...); Row(指示器) }`​ 就是 Box 堆叠——图片在底层，指示器在上层。加载弹窗 ​`Box { CircularProgressIndicator(); Text(提示) }` 也是。

### 4. Spacer — 间距

```kotlin
@Composable
fun SpacerDemo() {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("标题", fontSize = 20.sp, fontWeight = FontWeight.Bold)
        Spacer(modifier = Modifier.height(8.dp))  // 标题和内容之间 8dp 间距
        Text("这是内容文字", fontSize = 14.sp, color = Color.Gray)
    }
}
```

> 💡 **Spacer vs spacedBy**：​`spacedBy(8.dp)`​ 是在 Column/Row 参数中设置，自动给所有子元素加间距。​`Spacer` 是手动在两个元素之间插入间距，更灵活。

### 5. weight — 按比例分配

```kotlin
@Composable
fun WeightDemo() {
    Column(modifier = Modifier.fillMaxWidth()) {
        // 比例 1:1:1 → 各占 1/3
        Row(modifier = Modifier.fillMaxWidth().height(40.dp)) {
            Box(modifier = Modifier.weight(1f).fillMaxSize().background(Color.Red))
            Box(modifier = Modifier.weight(1f).fillMaxSize().background(Color.Green))
            Box(modifier = Modifier.weight(1f).fillMaxSize().background(Color.Blue))
        }

        Spacer(modifier = Modifier.height(8.dp))

        // 比例 2:1 → 左边占 2/3，右边占 1/3
        Row(modifier = Modifier.fillMaxWidth().height(40.dp)) {
            Box(modifier = Modifier.weight(2f).fillMaxSize().background(Color(0xFFFF9800)))
            Box(modifier = Modifier.weight(1f).fillMaxSize().background(Color(0xFF2196F3)))
        }
    }
}
```

运行后：第一行红绿蓝三等分，第二行橙色占 2/3、蓝色占 1/3。

> 💡 **项目中的例子**：
>
> - 面试通首页顶部栏 ​`Row`​ 中，扫码图标固定大小、搜索框 ​`weight(1f)` 撑满中间空间、打卡组件固定大小。

## 四、基础组件

### 1. Text 文本

```kotlin
@Composable
fun TextDemo() {
    Column(modifier = Modifier.padding(16.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
        // 基础文字
        Text("普通文字")

        // 设置字号、粗细、颜色
        Text(
            text = "标题样式",
            fontSize = 20.sp,
            fontWeight = FontWeight.Bold,
            color = Color(0xFF1A73E8)
        )

        // 超长文字省略
        Text(
            text = "这是一段非常非常非常非常非常非常长的文字，超出部分会显示省略号",
            fontSize = 14.sp,
            maxLines = 1,                        // 最多显示1行
            overflow = TextOverflow.Ellipsis     // 溢出显示省略号...
        )

        // 居中对齐
        Text(
            text = "居中文字",
            fontSize = 16.sp,
            textAlign = TextAlign.Center,
            modifier = Modifier.fillMaxWidth()
        )
    }
}
```

### 2. Image 图片（本地图片）

```kotlin
@Composable
fun ImageDemo() {
    Column(modifier = Modifier.padding(16.dp), horizontalAlignment = Alignment.CenterHorizontally) {
        // 加载本地 drawable 中的图片
        Image(
            painter = painterResource(R.drawable.ic_launcher_foreground),  // 用项目自带图标
            contentDescription = "应用图标",       // 无障碍描述（null表示纯装饰）
            modifier = Modifier.size(80.dp),
            contentScale = ContentScale.Fit       // 保持比例，完整显示
        )

        Spacer(modifier = Modifier.height(16.dp))

        // 带圆角裁剪的图片
        Image(
            painter = painterResource(R.drawable.ic_launcher_foreground),
            contentDescription = null,
            modifier = Modifier
                .size(80.dp)
                .clip(RoundedCornerShape(16.dp)),  // 圆角裁剪
            contentScale = ContentScale.Crop        // 保持比例，填满（可能裁剪）
        )
    }
}
```

|ContentScale|效果|使用场景|
| ------------| ------------------------------| ------------|
|`Fit`|保持比例，完整显示（可能留白）|图标、产品图|
|`Crop`|保持比例，填满容器（可能裁剪）|头像、轮播图|
|`FillBounds`|拉伸填满（可能变形）|不推荐|

### 3. 网络图片加载（Coil 库）

加载网络图片需要用第三方库 **Coil**（Compose 生态最流行的图片加载库）。面试通项目中已经集成了 Coil。

**第 1 步：添加依赖（面试通项目已配置，新建项目时需要）**

```kotlin
// app/build.gradle.kts 中添加
dependencies {
    implementation("io.coil-kt:coil-compose:2.5.0")
}
```

**第 2 步：用 AsyncImage 加载网络图片**

![](../../_attachments/android05-fig04-20261113112106-r0321uj.png)

```kotlin
@Composable
fun NetworkImageDemo() {
    Column(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        // 加载网络图片——只需传入 URL
        AsyncImage(
            model = "https://img01.yzcdn.cn/vant/cat.jpeg",  // 网络图片 URL
            contentDescription = "网络图片",
            modifier = Modifier
                .size(120.dp)
                .background(color = Color.Red)
                .clip(RoundedCornerShape(8.dp)),
            contentScale = ContentScale.Crop
        )

        Spacer(modifier = Modifier.height(16.dp))

        // 加载圆形头像
        AsyncImage(
            model = "https://img01.yzcdn.cn/vant/cat.jpeg",
            contentDescription = "头像",
            modifier = Modifier
                .size(80.dp)
                .background(color = Color.Red)
                .clip(CircleShape),   // 圆形裁剪
            contentScale = ContentScale.Crop
        )
    }
}
```

**运行效果**：从网络下载图片，显示为圆角方形和圆形头像。

**逐行解释**：

- `AsyncImage` → Coil 提供的 Compose 组件，自动处理网络下载、缓存、解码
- `model = "https://..."` → 传入图片 URL，Coil 自动异步加载
- `clip(CircleShape)` → 裁剪成圆形，常用于头像

**第 3 步：加载状态处理（占位图 + 错误图）**

![](../../_attachments/android05-fig05-20261113112106-7qf7516.png)

![](../../_attachments/android05-fig06-20261113112106-rejpvq1.png)

![](../../_attachments/android05-fig07-20261113112106-bssx3mc.png)

```kotlin
@Composable
fun NetworkImageWithState() {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .background(color = Color.Red)
            .clip(RoundedCornerShape(8.dp)),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        SubcomposeAsyncImage(
            model = "https://img01.yzcdn.cn/vant/cat.jpeg",
            contentDescription = "网络图片",
            modifier = Modifier.size(200.dp),
            contentScale = ContentScale.Crop,
            // 加载中显示的占位组件
            loading = {
                Box(
                    modifier = Modifier
                        .fillMaxSize()
                        .background(Color(0xFFF5F5F5)),
                    contentAlignment = Alignment.Center
                ) {
                    CircularProgressIndicator(modifier = Modifier.size(24.dp))
                }
            },
            // 加载失败显示的组件
            error = {
                Box(
                    modifier = Modifier
                        .fillMaxSize()
                        .background(Color(0xFFF5F5F5)),
                    contentAlignment = Alignment.Center
                ) {
                    Text("加载失败", fontSize = 12.sp, color = Color.Gray)
                }
            }
        )
    }
}
```

> ⚠️ **关键区别**：​`AsyncImage`​ **不支持** ​`loading`​/​`error`​ 这两个 Compose 内容参数，传了会编译报错。要自定义加载中、加载失败的 UI，必须改用 ​`SubcomposeAsyncImage`（如上代码所示），并添加导入：
>
> - `AsyncImage`​：性能更好，但只能用 drawable 资源做占位图（通过 ​`ImageRequest.Builder.placeholder(R.drawable.xxx)`）
> - `SubcomposeAsyncImage`：支持任意 Compose 组件作为加载中/失败 UI，但会多次组合，性能略低

```kotlin
import coil.compose.SubcomposeAsyncImage
```

**运行效果**：

1. 加载中 → 显示灰色背景 + 转圈
2. 加载成功 → 淡入显示图片
3. URL 错误 → 显示"加载失败"

> 💡 **Coil vs 传统方式**：
>
> - 传统方式：需要手写 ​`Glide.with(context).load(url).into(imageView)`，且 Glide 不是 Compose 原生组件
> - Coil 方式：​`AsyncImage(model = url)` 一行搞定，Compose 原生支持
> - Coil 自动处理：异步下载 → 内存缓存 → 磁盘缓存 → 图片解码 → 取消请求

> 💡 **项目中的例子**：面试通中用户头像、题目图片都是网络图片，用 Coil 的 ​`AsyncImage` 加载。

### 4. Icon 图标

![](../../_attachments/android05-fig08-20261113112106-d1ionob.png)

```bash
dependencies {
    implementation("androidx.compose.material:material-icons-core")
}
```

```kotlin
@Composable
fun IconDemo() {
    Row(
        modifier = Modifier.fillMaxWidth().padding(16.dp),
        horizontalArrangement = Arrangement.SpaceEvenly
    ) {
        // Material 预设图标
        Icon(
            imageVector = Icons.Default.Home,      // 首页图标
            contentDescription = "首页",
            tint = Color.Black,                     // 图标颜色
            modifier = Modifier.size(32.dp)
        )

        // 不同颜色的同款图标
        Icon(
            imageVector = Icons.Default.Search,    // 搜索图标
            contentDescription = "搜索",
            tint = Color(0xFF1A73E8),               // 蓝色
            modifier = Modifier.size(32.dp)
        )

        // 带背景的图标（类似底部导航栏选中状态）
        Box(
            modifier = Modifier
                .size(48.dp)
                .clip(RoundedCornerShape(8.dp))
                .background(Color(0xFF1A73E8)),
            contentAlignment = Alignment.Center
        ) {
            Icon(
                imageVector = Icons.Default.Favorite,  // 收藏图标
                contentDescription = "收藏",
                tint = Color.White,
                modifier = Modifier.size(24.dp)
            )
        }
    }
}
```

> 💡 **Image vs Icon**：
>
> - `Image`​ → 显示位图（PNG/JPG/WebP），用 ​`painterResource(R.drawable.xxx)`
> - `Icon`​ → 显示矢量图标（Material Icons），支持 ​`tint` 着色（随时换颜色）
> - `AsyncImage` → 加载网络图片，用 Coil 库

> 💡 **常用 Material Icons**：​`Home`​（首页）、​`Search`​（搜索）、​`Favorite`​（收藏）、​`Person`​（个人）、​`Settings`​（设置）、​`ArrowBack`​（返回）、​`Add`​（添加）、​`Close`（关闭）

### 5. Box + clickable 模拟按钮

![](../../_attachments/android05-fig09-20261113112106-2mlbvpf.png)

Compose 中常用 ​`Box + clickable`​ 自定义按钮样式（比 Material ​`Button` 更灵活）：

```kotlin
@Composable
fun CustomButtonDemo() {
    Column(
        modifier = Modifier.fillMaxWidth().padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        // 蓝色圆角按钮
        Box(
            modifier = Modifier
                .width(120.dp)
                .height(44.dp)
                .clip(RoundedCornerShape(22.dp))   // 圆角=高度/2 → 胶囊形
                .background(Color(0xFF1A73E8))      // 蓝色背景
                .clickable { /* 点击事件 */ },
            contentAlignment = Alignment.Center
        ) {
            Text("登录", color = Color.White, fontSize = 16.sp)
        }

        // 橙色圆角按钮
        Box(
            modifier = Modifier
                .width(120.dp)
                .height(44.dp)
                .clip(RoundedCornerShape(8.dp))    // 小圆角
                .background(Color(0xFFFF9800))      // 橙色背景
                .clickable { },
            contentAlignment = Alignment.Center
        ) {
            Text("打卡", color = Color.Black, fontSize = 16.sp)
        }

        // 带边框的透明按钮
        Box(
            modifier = Modifier
                .width(120.dp)
                .height(44.dp)
                .clip(RoundedCornerShape(22.dp))
                .border(1.dp, Color(0xFF1A73E8), RoundedCornerShape(22.dp))
                .clickable { },
            contentAlignment = Alignment.Center
        ) {
            Text("注册", color = Color(0xFF1A73E8), fontSize = 16.sp)
        }
    }
}
```

运行后：三个按钮垂直排列——蓝色胶囊"登录"、橙色小圆角"打卡"、蓝色边框透明"注册"。

## 五、@Preview 预览

在 AS 中实时预览组件，不需要运行到模拟器：

```kotlin
@Preview(showBackground = true)  // showBackground 显示白色背景
@Composable
fun GreetingPreview() {
    MaterialTheme {
        Column(
            modifier = Modifier.padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            Text("第一行", fontSize = 20.sp, fontWeight = FontWeight.Bold)
            Text("第二行", fontSize = 16.sp, color = Color.Gray)
            Text("第三行", fontSize = 14.sp)
        }
    }
}
```

在 Android Studio 右侧会出现预览面板，代码修改后自动刷新。

> 💡  **@Preview 要求**：
>
> - 函数必须加 ​`@Preview`​ 和 ​`@Composable` 注解
> - 函数**不能有参数**（有参数的组件需要在外层包装一个无参数函数）
> - `showBackground = true` 显示白色背景，方便看效果

**预览有参数的组件**：

```kotlin
// 有参数的组件
@Composable
fun Greeting(name: String) {
    Text("你好，$name！")
}

// 用无参数函数包装来预览
@Preview(showBackground = true)
@Composable
fun GreetingPreview() {
    MaterialTheme {
        Greeting("面试通")
    }
}
```

## 六、动手练习：画面试通首页顶部栏

结合本讲知识，画出面试通首页顶部栏（扫码 + 搜索框 + 打卡）。

![](../../_attachments/android05-fig10-20261113112106-usaq830.png)

**第 1 步：分析布局结构**

```plain
┌──────────────────────────────────────────┐
│  [扫]  [🔍 京东高频面试题    ]  [打卡]    │
│  24dp    weight(1f) 撑满中间     74x28dp  │
└──────────────────────────────────────────┘
  Row 水平排列，高度 64dp，水平间距 16dp
```

- 整体是 ​`Row` 水平排列
- 左边扫码图标：固定 24dp
- 中间搜索框：​`weight(1f)` 撑满剩余空间
- 右边打卡按钮：固定 74x28dp

**第 2 步：创建组件**

```kotlin
@Composable
fun HomeTopBar() {
    Column(
        modifier = Modifier
            .fillMaxSize()
    ) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .height(114.dp)
                .background(color = Color.LightGray)
                .padding(top = 50.dp, start = 16.dp, end = 16.dp),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.spacedBy(16.dp)
        ) {
            // 左：扫码图标（固定大小）
            Box(
                modifier = Modifier
                    .size(24.dp)
                    .clickable { },
                contentAlignment = Alignment.Center
            ) {
                Text("扫", fontSize = 14.sp)
            }

            // 中：搜索框（weight 撑满剩余空间）
            Box(
                modifier = Modifier
                    .weight(1f)                           // 占满中间空间
                    .height(32.dp)
                    .clip(RoundedCornerShape(16.dp))      // 圆角=高度/2 → 胶囊形
                    .background(Color(0xFFF5F5F5))         // 浅灰背景
                    .clickable { },
                contentAlignment = Alignment.CenterStart
            ) {
                Row(
                    modifier = Modifier.padding(horizontal = 8.dp),
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Text("🔍", fontSize = 14.sp)
                    Spacer(modifier = Modifier.width(5.dp))
                    Text(
                        "京东高频面试题",
                        fontSize = 14.sp,
                        color = Color.Gray
                    )
                }
            }

            // 右：打卡按钮（固定大小）
            Box(
                modifier = Modifier
                    .width(74.dp)
                    .height(28.dp)
                    .clip(RoundedCornerShape(14.dp))
                    .background(Color(0xFFFF9800))         // 橙色背景
                    .clickable { },
                contentAlignment = Alignment.Center
            ) {
                Text("打卡", fontSize = 16.sp, color = Color.Black)
            }
        }
    }
}
```

**第 3 步：预览**

```kotlin
@Preview(showBackground = true)
@Composable
fun HomeTopBarPreview() {
    MaterialTheme {
        HomeTopBar()
    }
}
```

**第 4 步：在 MainActivity 中运行**

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                HomeTopBar()
            }
        }
    }
}
```

> 💡 **验证点**：在 AS 预览面板中看到一行布局：左边扫码、中间浅灰搜索框（占满中间）、右边橙色打卡按钮。这就是面试通首页顶部栏的雏形。

**练习要点**：

1. `Row`​ 水平排列 + ​`verticalAlignment = CenterVertically` 垂直居中
2. `weight(1f)` 让搜索框撑满中间空间
3. `clip(圆角) + background(颜色)` 实现圆角背景
4. `Modifier` 链序：先 clip 再 background，背景才跟着圆角走

**进阶挑战**：

- 把扫码的 ​`Text("扫")`​ 换成 ​`Icon(Icons.Default.Search, ...)` 真实图标
- 给搜索框加上 ​`Icon` 替代 emoji 搜索图标
- 点击打卡按钮后弹出提示（需要第 5 讲的状态管理知识）

## 七、通用组件封装（课后练习）

> [!tip]
> ### 封装原则
>
> 什么时候该封装组件？
>
> - 同一段 UI 代码出现 **2 次以上** → 提取为组件
> - 有独立的业务逻辑（如轮播图自动滚动）→ 提取为组件
> - 需要在多个页面复用（如导航栏、加载弹窗）→ 提取为组件
>   命名规范：面试通中通用组件以 ​`Hc`​ 前缀命名（如 ​`HcNavBar`​、​`HcBanner`）。

### 1. HcNavBar 导航栏

面试通所有子页面（详情页、设置页等）顶部都有导航栏，包含返回按钮和标题。

**第 1 步：定义参数和基本结构**

```kotlin
@Composable
fun HcNavBar(
    title: String,               // 标题文字
    showRightIcon: Boolean = true, // 是否显示右侧图标
    showBorder: Boolean = true,    // 是否显示底部分割线
    onBack: () -> Unit = {}        // 返回按钮回调
) {
    Column(modifier = Modifier.statusBarsPadding()) {
        Row(
            modifier = Modifier
                .fillMaxWidth()
                .height(56.dp)
                .padding(horizontal = 16.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            // 内部内容下一步实现
        }
    }
}
```

**解释**：

- `statusBarsPadding()` → 自动留出状态栏空间，不被状态栏遮挡
- `height(56.dp)` → 导航栏高度 56dp（Material 设计标准）
- 参数都有默认值，调用时只需传 ​`title`​ 和 ​`onBack`

**第 2 步：添加返回按钮和标题**

```kotlin
Row(...) {
    // 左侧：返回按钮
    Icon(
        imageVector = Icons.AutoMirrored.Filled.ArrowBack,
        contentDescription = "返回",
        modifier = Modifier.clickable { onBack() },
        tint = AppColors.Black
    )

    // 中间：标题（weight 撑满中间空间）
    Text(
        text = title,
        modifier = Modifier.weight(1f).padding(horizontal = 8.dp),
        fontSize = 18.sp,
        textAlign = TextAlign.Center,
        maxLines = 1,
        overflow = TextOverflow.Ellipsis  // 超长显示省略号
    )

    // 右侧：更多图标（或占位）
    if (showRightIcon) {
        Icon(Icons.Default.MoreVert, contentDescription = "更多")
    } else {
        Spacer(modifier = Modifier.width(24.dp))  // 占位保持对称
    }
}

// 底部分割线
if (showBorder) {
    HorizontalDivider(color = AppColors.GrayBorder, thickness = 0.5.dp)
}
```

**解释**：

- `weight(1f)` → 标题撑满中间空间，让返回按钮和右侧图标在两端（第 4 讲学的）
- `overflow = TextOverflow.Ellipsis` → 标题太长时显示省略号
- 右侧图标用 ​`if-else`​ 控制，不显示时用 ​`Spacer` 占位保持左右对称

使用方式：

```kotlin
HcNavBar(
    title = "题目详情",
    showRightIcon = false,
    onBack = { navController.popBackStack() }
)
```

### 2. HcBanner 轮播图

面试通首页顶部的轮播图，支持无限轮播 + 自动播放 + 指示器。

**第 1 步：创建基本结构和无限轮播**

```kotlin
@Composable
fun HcBanner(
    images: List<Int>,                    // 图片资源列表
    autoScrollInterval: Long = 3000L      // 自动轮播间隔（毫秒）
) {
    val realCount = images.size
    if (realCount == 0) return

    // 无限轮播：虚拟页数为 Int.MAX_VALUE（第5讲学的）
    val virtualCount = Int.MAX_VALUE
    val startIndex = virtualCount / 2

    val pagerState = rememberPagerState(
        initialPage = startIndex,
        pageCount = { virtualCount }
    )
    val realIndex = pagerState.currentPage % realCount  // 当前实际显示第几张
}
```

**解释**：

- `Int.MAX_VALUE` → 虚拟页数设为最大值，实现无限滑动
- `startIndex = virtualCount / 2` → 从中间开始，可以向左也可以向右滑
- `pagerState.currentPage % realCount` → 把虚拟页码转成实际图片索引

**第 2 步：添加自动轮播**

```kotlin
// 自动轮播（第3讲的 while(true) + delay 模式）
LaunchedEffect(pagerState) {
    while (true) {
        delay(autoScrollInterval)  // 等待3秒
        pagerState.animateScrollToPage(pagerState.currentPage + 1)  // 滑到下一页
    }
}
```

**解释**：

- `while (true)`​ + ​`delay` → 第 3 讲学的协程循环模式
- `animateScrollToPage` → 带动画地滑到下一页

**第 3 步：添加轮播图片和指示器**

```kotlin
Box(modifier = Modifier.fillMaxWidth().padding(bottom = 16.dp)) {
    // 轮播图片
    HorizontalPager(state = pagerState, modifier = Modifier.fillMaxWidth()) { page ->
        val index = page % realCount
        Image(
            painter = painterResource(images[index]),
            contentDescription = null,
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = 16.dp)
                .clip(RoundedCornerShape(8.dp))
                .aspectRatio(2.65f),
            contentScale = ContentScale.Crop
        )
    }

    // 指示器（叠加在图片底部）
    Row(
        modifier = Modifier.align(Alignment.BottomCenter).padding(bottom = 8.dp),
        horizontalArrangement = Arrangement.Center
    ) {
        repeat(realCount) { index ->
            Box(
                modifier = Modifier
                    .size(8.dp)
                    .clip(RoundedCornerShape(2.dp))
                    .background(
                        if (realIndex == index) AppColors.Red
                        else AppColors.White.copy(alpha = 0.5f)
                    )
            )
            Spacer(modifier = Modifier.width(4.dp))
        }
    }
}
```

**解释**：

- `Box` → 图片和指示器叠放（第 4 讲学的层叠布局）
- `aspectRatio(2.65f)` → 宽高比 2.65:1
- `repeat(realCount)` → 重复创建指示器小圆点
- 当前页的圆点红色，其他半透明白色

### 3. HcLoadingDialog 加载弹窗

登录、打卡等操作时显示的加载动画：

```kotlin
@Composable
fun HcLoadingDialog(message: String = "加载中...") {
    Box(
        modifier = Modifier
            .size(120.dp)
            .clip(RoundedCornerShape(6.dp))
            .background(Color.Black.copy(alpha = 0.6f)),
        contentAlignment = Alignment.Center
    ) {
        Column(horizontalAlignment = Alignment.CenterHorizontally) {
            CircularProgressIndicator(
                modifier = Modifier.size(48.dp),
                color = Color.White
            )
            if (message.isNotEmpty()) {
                Spacer(modifier = Modifier.height(10.dp))
                Text(text = message, fontSize = 14.sp, color = Color.White)
            }
        }
    }
}
```

**解释**：

- `Color.Black.copy(alpha = 0.6f)` → 半透明黑色背景
- `CircularProgressIndicator` → Material3 的转圈加载动画

使用方式：

```kotlin
val loading by viewModel.loading.collectAsState()

if (loading) {
    // 全屏半透明遮罩 + 居中加载弹窗
    Box(
        modifier = Modifier.fillMaxSize().background(Color.Black.copy(alpha = 0.3f)),
        contentAlignment = Alignment.Center
    ) {
        HcLoadingDialog(message = "登录中...")
    }
}
```

### 4. HcSearchBox 搜索框

首页顶部的搜索框，圆角背景 + 搜索图标 + 占位文字：

```kotlin
@Composable
fun HcSearchBox(
    placeholder: String = "搜索题目",
    modifier: Modifier = Modifier,
    onClick: () -> Unit = {}
) {
    Row(
        modifier = modifier
            .height(32.dp)
            .clip(RoundedCornerShape(16.dp))       // 圆角=高度/2
            .background(AppColors.GrayBg)
            .clickable { onClick() }
            .padding(horizontal = 8.dp),
        verticalAlignment = Alignment.CenterVertically,
        horizontalArrangement = Arrangement.Center
    ) {
        Image(
            painter = painterResource(R.drawable.ic_common_search),
            contentDescription = "搜索",
            modifier = Modifier.size(14.dp)
        )
        Spacer(modifier = Modifier.width(5.dp))
        Text(text = placeholder, fontSize = 14.sp, color = AppColors.Gray02)
    }
}
```

**解释**：

- `RoundedCornerShape(16.dp)` → 圆角半径等于高度的一半，形成胶囊形状
- `.clickable { onClick() }` → 点击后通过回调通知外部（状态提升，第 5 讲学的）

### 5. HcTag 难度标签

题目列表中的难度标签，根据难度值显示不同颜色：

```kotlin
@Composable
fun HcTag(difficulty: Int = 0) {
    // when 表达式判断难度（第2讲学的）
    val tagInfo = when (difficulty) {
        1, 2 -> "简单" to AppColors.Green
        3, 4 -> "一般" to AppColors.Blue
        5    -> "困难" to AppColors.MainColor
        else -> "未知" to AppColors.Gray
    }

    Text(
        text = tagInfo.first,        // 文字："简单"/"一般"/"困难"
        fontSize = 10.sp,
        color = tagInfo.second,      // 颜色
        modifier = Modifier
            .defaultMinSize(minWidth = 34.dp)
            .height(18.dp)
            .clip(RoundedCornerShape(2.dp))
            .background(AppColors.GrayBg)
            .wrapContentWidth(Alignment.CenterHorizontally)
            .wrapContentHeight(Alignment.CenterVertically)
            .padding(horizontal = 6.dp)
    )
}
```

**解释**：

- `when (difficulty)` → 第 2 讲学的条件判断
- `"简单" to AppColors.Green`​ → ​`to`​ 创建 ​`Pair`，同时返回文字和颜色
- `tagInfo.first`​ / ​`tagInfo.second` → 取 Pair 的第一个和第二个值

> 💡 **组件封装的好处**：
>
> 1. **复用**：HcNavBar 在 10+ 个页面使用，只写一次
> 2. **维护**：修改导航栏样式只需改一个地方
> 3. **一致性**：所有页面的导航栏外观统一
> 4. **简化**：调用方只需 ​`HcNavBar(title = "详情")`，不用关心内部实现

## 本讲小结

|知识点|关键语法|项目中的对应|
| -------------| ----------------------------------| ------------------|
|@Composable|`@Composable fun Name()`|所有 UI 组件|
|setContent|`setContent { MaterialTheme { } }`|MainActivity 入口|
|dp / sp|`16.dp`​ / ​`20.sp`|所有尺寸和字号|
|Color|`Color(0xFF1A73E8)`|颜色定义|
|Modifier 链|`Modifier.padding().background().clip()`|所有组件的样式|
|Modifier 顺序|padding 在 background 前后效果不同|卡片样式、圆角背景|
|Column|`Column { }` 垂直排列|登录页面、详情页|
|Row|`Row { }` 水平排列|顶部栏、题目列表项|
|Box|`Box { }` 堆叠布局|轮播图、加载弹窗|
|Spacer|`Spacer(Modifier.height(8.dp))`|组件间距|
|weight|`Modifier.weight(1f)`|搜索框撑满中间|
|Text|`Text(text, fontSize, color)`|所有文字显示|
|Image|`Image(painterResource(R.drawable.xxx))`|本地图片|
|AsyncImage|`AsyncImage(model = "https://...")`|网络图片（Coil）|
|Icon|`Icon(Icons.Default.Home, tint = color)`|底部导航栏|
|clickable|`Modifier.clickable { }`|所有可点击组件|
|@Preview|`@Preview @Composable fun XxxPreview()`|开发调试|

## 下节预告

第 5 讲学习 **状态管理与列表**：​`remember`​、​`mutableStateOf`​、​`LazyColumn`​、​`LaunchedEffect`​、​`HorizontalPager`——让界面动起来，能显示动态数据列表。
