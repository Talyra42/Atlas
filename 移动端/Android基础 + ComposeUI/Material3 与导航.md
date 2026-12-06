> [!tip]
> ## 本讲目标
>
> 掌握 Material Design 3 核心组件（Scaffold、NavigationBar、ScrollableTabRow、ModalBottomSheet）和 Navigation Compose 路由系统，搭建完整的应用骨架。

## 一、Scaffold 脚手架

### 什么是 Scaffold

`Scaffold` 是 Compose 提供的"页面框架模板"。就像盖房子需要先搭脚手架一样，它帮你自动处理顶部栏、底部栏、内容区域的位置关系，不用手动计算间距。

### 第 1 步：最简单的 Scaffold

先写一个最简单的框架，只有内容区域：

![](../../_attachments/android07-fig00-20261113112114-n13j3tl.png)

```kotlin
@Composable
fun ScaffoldStep1() {
    Scaffold() { paddingValues ->
        Box(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .background(color = Color.Red),
            contentAlignment = Alignment.Center
        ) {
            Text("主体内容", fontSize = 20.sp)
        }
    }
}
```

运行后：屏幕居中显示"主内容"，不会被状态栏遮挡。

**解释**：

- `Scaffold { paddingValues -> ... }` → 大括号里是内容区域
- `paddingValues` → Scaffold 自动算出的安全间距，你不用管具体数值，用它就行

### 第 2 步：加上顶部栏

![](../../_attachments/android07-fig01-20261113112114-nrgvxl4.png)

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ScaffoldStep1() {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("面试通", fontWeight = FontWeight.Bold) },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Color(0xFF1A73E8), // 背景色
                    titleContentColor = Color.White
                )
            )
        }
    ) { paddingValues ->
        Box(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .background(color = Color.Red),
            contentAlignment = Alignment.Center
        ) {
            Text("主体内容", fontSize = 20.sp)
        }
    }
}
```

运行后：顶部有蓝色标题栏"面试通"，下方居中显示"主内容"。

**解释**：

- `topBar`​ 参数接收一个 ​`@Composable` 组件
- `TopAppBar` 是 Material3 提供的标准顶部栏，自带标题样式
- `colors` 参数设置顶部栏背景色和标题颜色
- 加上后，​`paddingValues` 会自动包含顶部栏的高度

> 💡  **@OptIn(ExperimentalMaterial3Api::class)** ：​`TopAppBar` 的部分参数是实验性 API，需要加这个注解。它只是一个标记，告诉编译器"我知道这是实验性的"。

### 第 3 步：加上底部导航栏

![](../../_attachments/android07-fig02-20261113112114-dkueb7m.png)

```kotlin
dependencies {
    // 其他依赖...
    implementation "androidx.compose.material:material-icons-extended:1.7.8"   // 版本与你使用的 Compose 版本一致
}
```

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ScaffoldStep3() {
    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("面试通", fontWeight = FontWeight.Bold) },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Color(0xFF1A73E8), // 背景色
                    titleContentColor = Color.White
                )
            )
        },
        bottomBar = {
            NavigationBar {
                NavigationBarItem(
                    selected = true,
                    icon = {
                        Icon(Icons.Filled.Home, contentDescription = "首页")
                    },
                    label = { Text("首页") },
                    onClick = {}
                )
                NavigationBarItem(
                    selected = false,
                    icon = {
                        Icon(Icons.Filled.AccessAlarm, contentDescription = "消息")
                    },
                    label = { Text("消息") },
                    onClick = {}
                )
                NavigationBarItem(
                    selected = false,
                    icon = {
                        Icon(Icons.Filled.Person, contentDescription = "我的")
                    },
                    label = { Text("我的") },
                    onClick = {}
                )
            }
        }
    ) { paddingValues ->
        Box(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .background(color = Color.Red),
            contentAlignment = Alignment.Center
        ) {
            Text("主体内容", fontSize = 20.sp)
        }
    }
}
```

运行后：顶部有标题栏，底部有两个 Tab，中间居中显示"主内容"，互不遮挡。

**解释**：​`bottomBar`​ 参数接收底部栏组件。加上后，​`paddingValues` 同时包含顶部栏和底部栏的间距。

> 💡 **Scaffold 的价值**：不用手动计算状态栏高度、底部导航栏高度、安全区域。Scaffold 全自动处理，你只需要用 ​`paddingValues` 就行。

### 第 4 步：在 MainActivity 中运行

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                ScaffoldStep3()  // 替换为 Step1/Step2/Step3 测试不同效果
            }
        }
    }
}
```

## 二、NavigationBar 底部导航

![](../../_attachments/android07-fig03-20261113112114-cwf89tf.png)

### 第 1 步：定义 Tab 数据

底部导航栏需要多个 Tab，先用 data class（第 2 讲学的）定义数据结构：

```kotlin
// 每个 Tab 需要的信息
data class TabItem(
    val name: String,               // Tab名称，如"首页"
    val selectedIcon: ImageVector,  // 选中时图标
    val unselectedIcon: ImageVector,// 未选中时图标
    val route: String               // 路由名称，如"home"
)

// 创建 Tab 列表
val tabs = listOf(
    TabItem("首页", Icons.Filled.Home, Icons.Outlined.Home, "home"),
    TabItem("项目", Icons.Filled.Work, Icons.Outlined.Work, "project"),
    TabItem("我的", Icons.Filled.Person, Icons.Outlined.Person, "mine")
)
```

**解释**：

- `ImageVector` 是矢量图标的类型
- `Icons.Filled.Home`​ 是实心图标（选中时用），​`Icons.Outlined.Home` 是描边图标（未选中时用）
- 这是 Material Design 的常见设计——选中状态用实心，未选中用描边

### 第 2 步：构建 NavigationBar 组件

```kotlin
@Composable
fun BottomNav(
    currentRoute: String,            // 当前选中的路由
    onTabClick: (String) -> Unit     // 点击Tab的回调
) {
    NavigationBar {
        tabs.forEach { tab ->
            NavigationBarItem(
                selected = currentRoute == tab.route,  // 是否选中
                onClick = { onTabClick(tab.route) },   // 点击事件
                icon = {
                    Icon(
                        imageVector = if (currentRoute == tab.route)
                            tab.selectedIcon else tab.unselectedIcon,
                        contentDescription = tab.name
                    )
                },
                label = { Text(tab.name, fontSize = 10.sp) }
            )
        }
    }
}
```

**逐行解释**：

- `NavigationBar { }` → 底部导航栏容器
- `tabs.forEach { tab -> }`​ → 遍历 Tab 列表，为每个 Tab 创建一个 ​`NavigationBarItem`
- `selected = currentRoute == tab.route` → 当前路由等于这个 Tab 的路由时，显示选中状态
- `onClick = { onTabClick(tab.route) }` → 点击时通知外部（状态提升，第 5 讲学的）

### 第 3 步：完整可运行代码（Tab 切换生效）

第 2 步的 ​`BottomNav`​ 需要外部传入 ​`currentRoute`，那怎么让 Tab 切换生效呢？需要用第 5 讲学的状态管理：

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun ScaffoldStep() {

    var currentRoute by remember { mutableStateOf("home") }

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("面试通", fontWeight = FontWeight.Bold) },
                colors = TopAppBarDefaults.topAppBarColors(
                    containerColor = Color(0xFF1A73E8), // 背景色
                    titleContentColor = Color.White
                )
            )
        },
        bottomBar = {
            BottomNav(
                currentRoute = currentRoute,
                onTabClick = { route ->
                    currentRoute = route  // 点击Tab时更新状态 → 界面自动刷新
                }
            )
        }
    ) { paddingValues ->
        Box(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .background(color = Color.Red),
            contentAlignment = Alignment.Center
        ) {
            // 根据当前路由显示不同内容
            Text(
                text = when (currentRoute) {
                    "home" -> "首页内容"
                    "project" -> "项目内容"
                    "mine" -> "我的内容"
                    else -> ""
                },
                fontSize = 24.sp
            )
        }
    }
}
```

**运行效果**：

1. 默认显示"首页内容"，底部"首页"Tab 高亮
2. 点击"项目"→ 中间变成"项目内容"，"项目"Tab 高亮
3. 点击"我的"→ 中间变成"我的内容"，"我的"Tab 高亮

**逐行解释**：

- `var currentRoute by remember { mutableStateOf("home") }` → 状态管理，初始值"home"（第 5 讲学的）
- `onTabClick = { route -> currentRoute = route }` → 点击 Tab 时更新状态
- `when (currentRoute)` → 根据当前路由显示不同内容

> 💡 **项目中的例子**：
>
> - 面试通底部有 4 个 Tab（首页、项目、面经、我的），就是用这种方式构建的。
> - 正式项目中路由切换用 NavController 实现（第五节讲），这里先用状态管理演示效果。

## 三、SecondaryScrollableTabRow 分类 Tab

面试通首页有一排分类标签（全部、Android、Java、Kotlin...），数量多时可横向滚动。

> 💡 **API 变更说明**：
>
> - 旧版 ​`ScrollableTabRow`​ 已被废弃，Material3 新版用 ​`SecondaryScrollableTabRow` 替代。
> - 两者用法基本一致，​`SecondaryScrollableTabRow`​ 是实验性 API，需要加 ​`@OptIn(ExperimentalMaterial3Api::class)` 注解。

### 第 1 步：最简单的分类 Tab

先实现基本功能——显示标签，能点击切换：

![](../../_attachments/android07-fig04-20261113112114-mcp6luo.png)

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun CategoryTabsDemo() {
    val categories = listOf("全部", "Android", "Java", "Kotlin", "网络", "算法", "数据库")
    var selectedIndex by remember { mutableIntStateOf(0) }  // 当前选中第几个

    SecondaryScrollableTabRow(
        selectedTabIndex = selectedIndex,  // 当前选中第几个（控制指示器位置）
        edgePadding = 16.dp               // 左右边缘间距
    ) {
        categories.forEachIndexed { index, category ->
            Tab(
                selected = selectedIndex == index,
                onClick = { selectedIndex = index },  // 点击更新选中下标
                text = { Text(category) }
            )
        }
    }
}
```

运行后：顶部显示一行可横向滚动的分类标签，点击哪个哪个高亮。

**解释**：

- `SecondaryScrollableTabRow`​ → 可横向滚动的 Tab 行，内容超出屏幕宽度时可以滑动（替代已废弃的 ​`ScrollableTabRow`）
- `@OptIn(ExperimentalMaterial3Api::class)` → 实验性 API 标记（第四节 ModalBottomSheet 也用过）
- `selectedTabIndex` → 当前选中第几个 Tab（控制指示器位置）
- `forEachIndexed` → 遍历时同时拿到下标和值（第 2 讲学的）
- `Tab`​ → 单个标签项，​`selected`​ 控制是否高亮，​`onClick` 处理点击

### 第 2 步：自定义选中样式（黑色下划线）

面试通中选中的分类有黑色下划线，未选中灰色。需要自定义 Tab 内容：

![](../../_attachments/android07-fig05-20261113112114-k4gf489.png)

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun CategoryTabsStyled() {
    val categories = listOf("全部", "Android", "Java", "Kotlin", "网络", "算法", "数据库")
    var selectedIndex by remember { mutableStateOf(0) }

    SecondaryScrollableTabRow(
        selectedTabIndex = selectedIndex,
        edgePadding = 16.dp,
        // 去掉默认的指示器（我们自己画下划线）
        indicator = {},
        divider = {}  // 去掉底部默认分割线
    ) {
        categories.forEachIndexed { index, category ->
            Tab(
                selected = selectedIndex == index,
                onClick = { selectedIndex = index },
                text = {
                    Column(
                        horizontalAlignment = Alignment.CenterHorizontally,
                        modifier = Modifier.padding(vertical = 8.dp)
                    ) {
                        // 文字：选中时黑色加粗，未选中时灰色
                        Text(
                            category,
                            fontSize = 15.sp,
                            fontWeight = if (selectedIndex == index) FontWeight.Bold else FontWeight.Normal,
                            color = if (selectedIndex == index) Color.Black else Color.Gray
                        )
                        // 选中时显示下划线
                        if (selectedIndex == index) {
                            Spacer(modifier = Modifier.height(4.dp))
                            Box(
                                modifier = Modifier
                                    .width(20.dp)
                                    .height(2.dp)
                                    .background(Color.Black)
                            )
                        }
                    }
                }
            )
        }
    }
}
```

**运行效果**：

1. 选中项：黑色加粗文字 + 20dp 宽黑色下划线
2. 未选中项：灰色文字
3. 点击其他分类 → 下划线和加粗效果跟着移动

**逐行解释**：

- `indicator = {}` → 去掉默认指示器（默认是底部蓝色横条），我们自己画
- `divider = {}` → 去掉默认分割线
- `Column` 把文字和下划线垂直排列
- `if (selectedIndex == index)` → 只有选中的 Tab 才显示下划线
- `.width(20.dp).height(2.dp).background(Color.Black)` → 20dp 宽、2dp 高的黑色条

> 💡 **项目中的例子**：面试通首页的分类 Tab 就是这个效果——选中项黑色加粗加下划线，未选中灰色。

## 四、ModalBottomSheet 底部弹窗

面试通首页点击"筛选"按钮，会从底部滑出一个弹窗。

### 第 1 步：理解 @OptIn 注解

`ModalBottomSheet` 是 Material3 的实验性 API，使用前需要加注解：

```kotlin
@OptIn(ExperimentalMaterial3Api::class)  // 告诉编译器"我知道这是实验性的"
@Composable
fun FilterSheet() {
    // ...
}
```

**解释**：​`@OptIn` 不是功能代码，只是一个标记。实验性 API 可能在未来版本变化，编译器要求你明确表示"我知道风险"。

### 第 2 步：创建基本弹窗

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun FilterSheetBasic(
    onDismiss: () -> Unit     // 关闭弹窗的回调
) {
    ModalBottomSheet(
        onDismissRequest = onDismiss  // 点击外部或下滑关闭时调用
    ) {
        Text("这是弹窗内容", modifier = Modifier.padding(16.dp))
    }
}
```

```typescript
@Composable
fun FilterSheetDemo() {
    // 状态： 弹窗是否显示
    var showSheet by remember { mutableStateOf(false) }

    Box(modifier = Modifier.fillMaxSize()) {
        // 主内容
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(16.dp),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Button(onClick = { showSheet = true }) {
                Text("点击筛选")
            }
        }

        // 弹窗（showSheet 为 true 时显示）
        if (showSheet) {
            FilterSheetBasic(
                onDismiss = { showSheet = false }
            )
        }
    }
}
```

**解释**：

- `ModalBottomSheet` → 从底部滑出的弹窗，自带半透明遮罩
- `onDismissRequest` → 用户点击弹窗外或下滑关闭时的回调

![](../../_attachments/android07-fig06-20261113112115-3c6egt7.png)

### 第 3 步：添加弹窗内容（标题栏 + 排序选项）

![](../../_attachments/android07-fig07-20261113112115-xgxfcd5.png)

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun FilterSheetBasic(
    // 关闭弹窗的回调
    onDismiss: () -> Unit,
    onConfirm: (String) -> Unit
) {

    // 记住当前选中的排序方式（第5讲学的状态管理）
    var selectedSort by remember { mutableStateOf("默认") }
    // 排序选项
    val sortOptions = listOf("默认", "浏览量", "难度", "推荐")

    ModalBottomSheet(onDismissRequest = onDismiss) {
        Column(modifier = Modifier
            .padding(16.dp)
            .height(300.dp)) {
            // === 顶部：重置 + 标题 + 完成 ===
            Row(
                modifier = Modifier.fillMaxWidth(),
                verticalAlignment = Alignment.CenterVertically
            ) {
                Text(
                    "重置",
                    color = Color.Gray,
                    modifier = Modifier.clickable { selectedSort = "默认" }
                )
                Text(
                    "筛选题目",
                    fontWeight = FontWeight.Bold,
                    modifier = Modifier.weight(1f),
                    textAlign = TextAlign.Center
                )
                Text(
                    "完成",
                    color = Color(0xFF1A73E8),
                    fontWeight = FontWeight.Bold,
                    modifier = Modifier.clickable { onConfirm(selectedSort) }
                )
            }

            Spacer(modifier = Modifier.height(16.dp))

            // === 排序选项（用 FlowRow 自动换行排列）===
            Text("题目排序", fontSize = 14.sp, color = Color.Gray)
            Spacer(modifier = Modifier.height(8.dp))

            FlowRow(
                horizontalArrangement = Arrangement.spacedBy(10.dp)
            ) {
                sortOptions.forEach { sort ->
                    // 每个排序选项是一个圆角按钮
                    Box(
                        modifier = Modifier
                            .clip(RoundedCornerShape(4.dp))
                            .background(
                                if (selectedSort == sort) Color(0xFF1A73E8)
                                else Color(0xFFF5F5F5)
                            )
                            .clickable { selectedSort = sort }
                            .padding(horizontal = 16.dp, vertical = 8.dp)
                    ) {
                        Text(
                            sort,
                            fontSize = 13.sp,
                            color = if (selectedSort == sort) Color.White else Color.Black
                        )
                    }
                }
            }
        }
    }
}
```

**逐行解释**：

- `var selectedSort by remember { mutableStateOf("默认") }` → 记住用户选的排序方式
- 顶部 ​`Row`​ 用 ​`weight(1f)` 让标题居中——重置在左、标题撑满中间、完成在右
- `FlowRow` → 自动换行布局，排满一行后自动换到下一行
- 每个选项是 ​`Box + clip(圆角) + background + clickable` 的组合（第 4 讲学的模式）
- 选中时蓝底白字，未选中时灰底黑字

### 第 4 步：完整可运行代码（触发弹窗）

弹窗需要由按钮触发。用一个布尔状态控制弹窗的显示/隐藏：

```kotlin
@Composable
fun FilterSheetDemo() {
    // 状态： 弹窗是否显示
    var showSheet by remember { mutableStateOf(false) }
    // 状态：选中的排序方式
    var currentSort by remember { mutableStateOf("默认") }

    Box(modifier = Modifier.fillMaxSize()) {
        // 主内容
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(16.dp),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text("当前排序: $currentSort", fontSize = 18.sp)
            Spacer(modifier = Modifier.height(16.dp))
            Button(onClick = { showSheet = true }) {
                Text("点击筛选")
            }
        }

        // 弹窗（showSheet 为 true 时显示）
        if (showSheet) {
            FilterSheetBasic(
                onDismiss = { showSheet = false },
                onConfirm = { sort ->
                    currentSort = sort   // 更新排序方式
                    showSheet = false    // 关闭弹窗
                }
            )
        }
    }
}
```

**运行效果**：

1. 页面显示"当前排序: 默认"和"点击筛选"按钮
2. 点击按钮 → 底部滑出弹窗，显示标题栏 + 排序选项
3. 点击"浏览量"→ 选项变蓝色
4. 点击"完成"→ 弹窗关闭，页面显示"当前排序: 浏览量"
5. 点击弹窗外部或下滑 → 弹窗关闭，不改变排序

**逐行解释**：

- `var showSheet by remember { mutableStateOf(false) }` → 控制弹窗显示/隐藏
- `if (showSheet) { FilterSheetFull(...) }` → 条件渲染，showSheet 为 true 时才显示弹窗
- `onDismiss = { showSheet = false }` → 关闭弹窗
- `onConfirm = { sort -> currentSort = sort; showSheet = false }` → 确认后更新排序并关闭

> 💡 **项目中的例子**：面试通首页的筛选弹窗就是这个结构——点击筛选按钮弹出，选择排序方式后确认关闭。

## 五、Navigation Compose 导航（重点）

前面几节的 Tab 切换都是用状态管理模拟的，正式项目中用 Navigation Compose 实现页面路由管理。

### 1. 添加依赖

在 ​`app/build.gradle.kts` 中添加：

```kotlin
dependencies {
    implementation("androidx.navigation:navigation-compose:2.8.5")
}
```

### 2. 定义路由常量

路由就是页面的"地址"。用 ​`object`（第 2 讲学的单例）集中管理：

```kotlin
object Routes {
    // 主Tab页面
    const val HOME = "home"
    const val PROJECT = "project"
    const val MINE = "mine"

    // 子页面
    const val LOGIN = "login"

    // 带参数的路由：{itemId} 是占位符
    const val QUESTION = "question/{itemId}"

    // 构建带参数的完整路由字符串
    fun question(itemId: String): String = "question/$itemId"
}
```

**解释**：

- 每个页面用一个字符串作为唯一标识，比如 ​`"home"`​、​`"login"`
- `"question/{itemId}"`​ → ​`{itemId}`​ 是路径参数占位符，实际访问时替换成真实值，如 ​`question/42`
- `fun question(itemId: String): String = "question/$itemId"`​ → 调用 ​`Routes.question("42")`​ 返回 ​`"question/42"`，避免手动拼字符串出错

### 3. 创建 NavController + NavHost

`NavController`​ 是导航的核心控制器，​`NavHost` 是页面容器：

```kotlin
@Composable
fun NavDemo() {
    // 创建并记住 NavController
    val navController = rememberNavController()
    // 监听当前页面变化，页面切换时自动更新
    val navBackStackEntry by navController.currentBackStackEntryAsState()
    // 当前页面的路由名
    val currentRoute = navBackStackEntry?.destination?.route

    NavHost(
        navController = navController,
        startDestination = Routes.HOME  // 启动后首先显示首页
    ) {
        // 注册页面（下一步实现）
    }
}
```

**解释**：

- `rememberNavController()`​ → 创建并记住 NavController（​`remember` 第 5 讲学的）
- `currentBackStackEntryAsState()` → 监听当前页面变化，页面切换时自动更新
- `currentRoute`​ → 当前页面的路由名，如 ​`"home"`​、​`"login"`
- `NavHost` → 导航容器，管理所有页面的注册和切换
- `startDestination` → App 启动后首先显示哪个页面

### 4. 注册简单页面

在 ​`NavHost` 的大括号里注册每个页面：

```kotlin
@Composable
fun NavDemo() {
    val navController = rememberNavController()
    val navBackStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = navBackStackEntry?.destination?.route

    NavHost(navController = navController, startDestination = Routes.HOME) {
        // composable("路由") { 页面组件 }
        composable(Routes.HOME) {
            Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
                Text("首页", fontSize = 24.sp, fontWeight = FontWeight.Bold)
                Spacer(modifier = Modifier.height(16.dp))
                Button(onClick = { navController.navigate(Routes.LOGIN) }) {
                    Text("去登录")
                }
            }
        }
        composable(Routes.PROJECT) {
            Text("项目页", fontSize = 24.sp, modifier = Modifier.padding(16.dp))
        }
        composable(Routes.MINE) {
            Text("我的页", fontSize = 24.sp, modifier = Modifier.padding(16.dp))
        }
        composable(Routes.LOGIN) {
            Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
                Text("登录页", fontSize = 24.sp)
                Spacer(modifier = Modifier.height(16.dp))
                Button(onClick = { navController.popBackStack() }) {
                    Text("返回")
                }
            }
        }
    }
}
```

**运行效果**：

1. 启动 → 显示首页，有"去登录"按钮
2. 点击"去登录"→ 跳转到登录页
3. 点击"返回"→ 回到首页

**解释**：

- `composable("路由") { 页面组件 }` → 把一个路由和一个页面绑定
- `navController.navigate(Routes.LOGIN)` → 跳转到登录页
- `navController.popBackStack()` → 返回上一页（就像浏览器的后退按钮）

### 5. 注册带参数的页面

![](../../_attachments/android07-fig08-20261113112115-a67j7ap.png)

![](../../_attachments/android07-fig09-20261113112115-igwd5zd.png)

详情页需要接收参数（如题目 ID）。路由用 ​`{itemId}` 占位符：

```kotlin
// 在 NavHost 中添加
composable(Routes.QUESTION) { navBackStackEntry ->
    // 从路由参数中取出值
    val itemId = navBackStackEntry.arguments?.getString("itemId") ?: ""
    // 把参数传给详情页
    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
        Text("题目详情页 ID=$itemId", fontSize = 24.sp)
        Spacer(modifier = Modifier.height(16.dp))
        Button(onClick = { navController.popBackStack() }) {
            Text("返回")
        }
    }
}

// 在首页中跳转（带参数）
Button(onClick = { navController.navigate(Routes.question("42")) }) {
    Text("查看题目42")
}
```

**运行效果**：点击"查看题目 42"→ 跳转到详情页，显示"题目详情页 ID=42"。

**解释**：

- `backStackEntry` → 当前页面的信息，包含路由参数
- `backStackEntry.arguments?.getString("itemId")`​ → 取出 URL 中的 ​`{itemId}` 值
- `?: ""` → 如果取不到值，用空字符串兜底（空安全，第 3 讲学的）
- `Routes.question("42")`​ → 返回 ​`"question/42"`​，导航时自动匹配路由 ​`"question/{itemId}"`

### 6. Scaffold + NavHost 完整结构

![](../../_attachments/android07-fig10-20261113112115-hpijd85.png)

把 Scaffold 和导航结合起来，底部导航栏只在主 Tab 页面显示：

- 类型和数据

```typescript
data class TabItem(
    val name: String,               // Tab名称，如"首页"
    val selectedIcon: ImageVector,  // 选中时图标
    val unselectedIcon: ImageVector,// 未选中时图标
    val route: String               // 路由名称，如"home"
)

val tabs = listOf(
    TabItem("首页", Icons.Filled.Home, Icons.Outlined.Home, Routes.HOME),
    TabItem("项目", Icons.Filled.Work, Icons.Outlined.Work, Routes.PROJECT),
    TabItem("我的", Icons.Filled.Person, Icons.Outlined.Person, Routes.MINE)
)
```

- 底部

```typescript
@Composable
fun BottomNav(
    currentRoute: String,            // 当前选中的路由
    onTabClick: (String) -> Unit     // 点击Tab的回调
) {
    NavigationBar {
        tabs.forEach { tab ->
            NavigationBarItem(
                selected = currentRoute == tab.route,  // 是否选中
                onClick = { onTabClick(tab.route) },   // 点击事件
                icon = {
                    Icon(
                        imageVector = if (currentRoute == tab.route)
                            tab.selectedIcon else tab.unselectedIcon,
                        contentDescription = tab.name
                    )
                },
                label = { Text(tab.name, fontSize = 10.sp) }
            )
        }
    }
}
```

- 创建页面

```typescript
// === 首页 ===
@Composable
fun HomePage(navController: NavController) {
    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
        Text("首页", fontSize = 24.sp, fontWeight = FontWeight.Bold)
        Spacer(modifier = Modifier.height(16.dp))
        // 点击跳转到题目详情页（带参数）
        Button(onClick = { navController.navigate(Routes.question("42")) }) {
            Text("查看题目42")
        }
    }
}

// === 项目页 ===
@Composable
fun ProjectPage() {
    // 不需要跳转，所以不需要 navController
    Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
        Text("项目页", fontSize = 24.sp)
    }
}

// === 我的页 ===
@Composable
fun MinePage(navController: NavController) {
    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
        Text("我的", fontSize = 24.sp, fontWeight = FontWeight.Bold)
        Spacer(modifier = Modifier.height(16.dp))
        // 点击跳转到登录页
        Button(onClick = { navController.navigate(Routes.LOGIN) }) {
            Text("去登录")
        }
    }
}

// === 登录页（无底部导航）===
@Composable
fun LoginPage(navController: NavController) {
    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
        Text("登录页", fontSize = 24.sp, fontWeight = FontWeight.Bold)
        Spacer(modifier = Modifier.height(16.dp))
        // 返回上一页
        Button(onClick = { navController.popBackStack() }) {
            Text("返回")
        }
    }
}

// === 题目详情页（带参数，无底部导航）===
@Composable
fun QuestionDetailPage(navController: NavController, itemId: String) {
    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
        Text("题目详情页", fontSize = 24.sp, fontWeight = FontWeight.Bold)
        Spacer(modifier = Modifier.height(8.dp))
        Text("题目ID: $itemId", fontSize = 16.sp, color = Color.Gray)
        Spacer(modifier = Modifier.height(16.dp))
        // 返回上一页
        Button(onClick = { navController.popBackStack() }) {
            Text("返回")
        }
    }
}
```

**逐行解释**：

- `HomePage`​ → 有"查看题目 42"按钮，点击跳转到详情页（带参数 ​`itemId=42`）
- `ProjectPage`​ → 简单展示"项目页"，不需要跳转所以不传 ​`navController`
- `MinePage` → 有"去登录"按钮，点击跳转到登录页
- `LoginPage`​ → 有"返回"按钮，点击 ​`popBackStack()` 回到上一页
- `QuestionDetailPage`​ → 接收 ​`itemId` 参数并显示，有"返回"按钮

> 💡 **为什么有的页面传 navController，有的不传？**
>
> - 需要页面跳转的页面（首页、我的、登录、详情）传 ​`navController`；
> - 不需要跳转的页面（项目页）不传。这是状态提升思想的体现——把导航能力作为参数传入，页面自己决定何时使用。

- 整体集成

```kotlin
@Composable
fun AppNavigation() {
    // 创建并记住 NavController
    val navController = rememberNavController()
    // 监听当前页面变化， 页面切换时自动更新
    val navBackStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = navBackStackEntry?.destination?.route

    Scaffold(
        bottomBar = {
            if (currentRoute in tabs.map { it.route }) {
                BottomNav(
                    currentRoute = currentRoute ?: "",
                    onTabClick = { route ->

                    }
                )
            }
        }
    ) { paddingValues ->
        NavHost(
            navController = navController,
            startDestination = Routes.HOME,
            modifier = Modifier.padding(bottom = paddingValues.calculateBottomPadding())
        ) {
            composable(Routes.HOME) { HomePage(navController) }
            composable(Routes.PROJECT) { ProjectPage() }
            composable(Routes.MINE) { MinePage(navController) }
            composable(Routes.LOGIN) { LoginPage(navController) }
            composable(Routes.QUESTION) { backStackEntry ->
                val itemId = backStackEntry.arguments?.getString("itemId") ?: ""
                QuestionDetailPage(navController, itemId)
            }
        }
    }
}
```

> [!tip]
> - `if (currentRoute in tabs.map { it.route })` → 只有在主 Tab 页面才显示底部导航栏，详情页/登录页不显示
> - `calculateBottomPadding()` → 只取底部间距
> - 页面组件（HomePage、LoginPage 等）是自定义的 ​`@Composable`​ 函数，传入 ​`navController` 让页面能发起跳转

### 7. 实现 Tab 切换（saveState/restoreState）

Tab 点击时需要切换页面，并保存/恢复状态：

```kotlin
onTabClick = { route ->
    navController.navigate(route) {
        // 1. 弹出到起始页，保存当前Tab状态
        popUpTo(navController.graph.findStartDestination().id) {
            saveState = true
        }
        // 2. 避免重复创建相同页面
        launchSingleTop = true
        // 3. 恢复之前保存的Tab状态（滚动位置等）
        restoreState = true
    }
}
```

**逐行解释**：

- `navController.navigate(route)` → 跳转到目标路由
- `popUpTo(起始页) { saveState = true }` → 弹出中间页面到起始页，但保存当前 Tab 的状态
- `launchSingleTop = true` → 如果已经在当前 Tab，不重复创建
- `restoreState = true` → 恢复之前保存的状态

|参数|作用|比喻|
| ----| -------------------| ----------------|
|`saveState = true`|离开 Tab 时保存状态|把书签插到当前页|
|`restoreState = true`|回到 Tab 时恢复状态|翻到书签位置|
|`launchSingleTop = true`|不重复创建相同页面|同一页只开一个|

> 💡 **为什么要这套机制？**
>
> - 想象 3 个 Tab 每个都有列表，你从首页切到我的再切回来——没有 ​`saveState/restoreState`，首页列表会重新加载、滚动位置丢失。有了它，切回来时恢复之前的状态。

### 8. 页面跳转方式汇总

```kotlin
// 普通跳转
navController.navigate(Routes.LOGIN)

// 带参数跳转
navController.navigate(Routes.question("42"))

// 返回上一页
navController.popBackStack()

// 清空整个栈跳转（登出场景）
navController.navigate(Routes.LOGIN) {
    popUpTo(0) { inclusive = true }
}
```

**解释**：

- `popBackStack()` → 回到上一个页面（就像浏览器的后退按钮）
- `popUpTo(0) { inclusive = true }` → 清空所有页面记录，通常用于退出登录后跳到登录页，防止用户按返回键回到已登录页面

> 💡 **项目中的例子**：面试通中点击题目跳转详情页 ​`navController.navigate(Routes.question(item.id))`​，详情页返回 ​`navController.popBackStack()`​，Token 过期跳转登录 ​`popUpTo(0) { inclusive = true }`。

## 六、动手练习：完整应用骨架

综合运用本讲所有知识，搭建一个带底部导航 + 页面跳转 + 带参数路由的完整应用骨架。

**第 1 步：定义路由和 Tab 数据**

```kotlin
object Routes {
    const val HOME = "home"
    const val SEARCH = "search"
    const val PROFILE = "profile"
    const val LOGIN = "login"
    const val DETAIL = "detail/{id}"

    fun detail(id: String) = "detail/$id"
}

data class TabItem(
    val name: String,
    val selectedIcon: ImageVector,
    val unselectedIcon: ImageVector,
    val route: String
)

val tabs = listOf(
    TabItem("首页", Icons.Filled.Home, Icons.Outlined.Home, Routes.HOME),
    TabItem("搜索", Icons.Filled.Search, Icons.Outlined.Search, Routes.SEARCH),
    TabItem("我的", Icons.Filled.Person, Icons.Outlined.Person, Routes.PROFILE)
)
```

**第 2 步：创建底部导航组件**

```kotlin
@Composable
fun BottomNav(
    currentRoute: String,
    onTabClick: (String) -> Unit
) {
    NavigationBar {
        tabs.forEach { tab ->
            NavigationBarItem(
                selected = currentRoute == tab.route,
                onClick = { onTabClick(tab.route) },
                icon = {
                    Icon(
                        imageVector = if (currentRoute == tab.route)
                            tab.selectedIcon else tab.unselectedIcon,
                        contentDescription = tab.name
                    )
                },
                label = { Text(tab.name, fontSize = 10.sp) }
            )
        }
    }
}
```

**第 3 步：创建主框架（Scaffold + NavHost + Tab 切换）**

```kotlin
@Composable
fun AppSkeleton() {
    val navController = rememberNavController()
    val navBackStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = navBackStackEntry?.destination?.route

    Scaffold(
        bottomBar = {
            // 只在主Tab页面显示底部导航
            if (currentRoute in tabs.map { it.route }) {
                BottomNav(
                    currentRoute = currentRoute ?: "",
                    onTabClick = { route ->
                        navController.navigate(route) {
                            popUpTo(navController.graph.findStartDestination().id) {
                                saveState = true
                            }
                            launchSingleTop = true
                            restoreState = true
                        }
                    }
                )
            }
        }
    ) { padding ->
        NavHost(
            navController = navController,
            startDestination = Routes.HOME,
            modifier = Modifier.padding(bottom = padding.calculateBottomPadding())
        ) {
            // === 主Tab页面 ===
            composable(Routes.HOME) {
                Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
                    Text("首页", fontSize = 24.sp, fontWeight = FontWeight.Bold)
                    Spacer(modifier = Modifier.height(16.dp))
                    Button(onClick = { navController.navigate(Routes.detail("42")) }) {
                        Text("查看详情")
                    }
                }
            }
            composable(Routes.SEARCH) {
                Text("搜索页", fontSize = 24.sp, modifier = Modifier.padding(16.dp))
            }
            composable(Routes.PROFILE) {
                Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
                    Text("我的", fontSize = 24.sp, fontWeight = FontWeight.Bold)
                    Spacer(modifier = Modifier.height(16.dp))
                    Button(onClick = { navController.navigate(Routes.LOGIN) }) {
                        Text("去登录")
                    }
                }
            }

            // === 子页面（无底部导航）===
            composable(Routes.LOGIN) {
                Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
                    Text("登录页", fontSize = 24.sp)
                    Spacer(modifier = Modifier.height(16.dp))
                    Button(onClick = { navController.popBackStack() }) {
                        Text("返回")
                    }
                }
            }
            composable(Routes.DETAIL) { entry ->
                val id = entry.arguments?.getString("id")
                Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
                    Text("详情页 ID=$id", fontSize = 24.sp)
                    Spacer(modifier = Modifier.height(16.dp))
                    Button(onClick = { navController.popBackStack() }) {
                        Text("返回")
                    }
                }
            }
        }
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
                AppSkeleton()
            }
        }
    }
}
```

> 💡 **验证点**：
>
> 1. 底部三个 Tab 可切换，切换后状态保持（saveState/restoreState）
> 2. 首页点击"查看详情"跳到详情页，底部导航栏隐藏，显示"ID=42"
> 3. "我的"点击"去登录"跳到登录页，底部导航栏隐藏
> 4. 登录页/详情页点击"返回"回到上一页，底部导航栏恢复
>    **这就是面试通 MainScreen 的核心结构！**

**练习要点**：

1. `Scaffold`​ + ​`bottomBar` 搭建应用主框架
2. `NavigationBar`​ + ​`NavigationBarItem` 构建底部导航
3. `NavHost`​ + ​`composable()` 注册所有页面
4. `navController.navigate()`​ 跳转，​`popBackStack()` 返回
5. `saveState/restoreState` 保持 Tab 状态
6. `if (currentRoute in tabs.map { it.route })` 控制底部导航只在主页面显示

**进阶挑战**：

- 给首页加上 ​`SecondaryScrollableTabRow` 分类 Tab（第三节学的）
- 给"我的"页面加上筛选弹窗（第四节学的）
- 详情页传参改成真实数据（用第 5 讲的 LazyColumn 列表，点击跳转传 id）

## 本讲小结

|知识点|关键语法|项目中的对应|
| ----------------------------| ---------------------| ----------------|
|Scaffold|`Scaffold(topBar, bottomBar) { paddingValues -> }`|应用主框架|
|TopAppBar|`TopAppBar(title = { Text("") })`|顶部标题栏|
|NavigationBar|`NavigationBar { NavigationBarItem() }`|底部 Tab|
|TabItem|`data class TabItem(name, icon, route)`|Tab 数据定义|
|SecondaryScrollableTabRow|`SecondaryScrollableTabRow(selectedTabIndex) { Tab() }`|首页分类 Tab|
|自定义 Tab 样式|`indicator = {}` + 自定义下划线|选中下划线效果|
|ModalBottomSheet|`ModalBottomSheet(onDismissRequest) { }`|筛选弹窗|
|FlowRow|`FlowRow { }`|筛选选项自动换行|
|@OptIn|`@OptIn(ExperimentalMaterial3Api::class)`|实验性 API 标记|
|NavHost|`NavHost(startDestination) { composable() }`|路由容器|
|rememberNavController|`rememberNavController()`|导航控制器|
|currentBackStackEntryAsState|监听当前页面|Tab 选中状态判断|
|路由传参|`"detail/{id}"`​ + ​`arguments?.getString("id")`|题目详情跳转|
|navigate|`navController.navigate(route)`|页面跳转|
|popBackStack|`navController.popBackStack()`|返回上一页|
|saveState/restoreState|Tab 切换保存/恢复状态|底部导航|
|popUpTo(0)|清空页面栈|登出跳转登录|

## 下节预告

第 7 讲学习 **MVVM 架构**（重难点）：​`ViewModel`​、​`StateFlow`​、​`SharedFlow`​、​`collectAsState`——将 UI 和业务逻辑分离，为网络请求做准备。这是整个课程的核心架构部分，会非常详细地讲解。
