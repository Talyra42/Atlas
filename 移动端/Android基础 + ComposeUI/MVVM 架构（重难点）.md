> [!tip]
> ## 本讲目标
>
> 深入理解 Android MVVM 架构：
> 为什么需要架构、ViewModel 的作用、StateFlow vs SharedFlow 的区别与选择、collectAsState 连接 ViewModel 与 Compose。这是整个课程的核心架构部分，请务必学透。

## 一、为什么需要架构

### 没有架构的问题

把所有逻辑写在界面里，代码会变成一团乱麻：

```plain
没有架构（全部写在 Composable 里）：
  @Composable fun HomePage() {
      网络请求代码
      JSON 解析
      数据处理
      列表渲染
      点击逻辑
      数据存储
      错误处理
  }
  → 代码臃肿、难以测试、逻辑混乱、无法复用
```

### MVVM 三层职责

```plain
┌──────────────┐     observe      ┌──────────────┐     request     ┌──────────────┐
│   View       │ ←────────────── │  ViewModel   │ ←───────────── │  Model       │
│  (Compose)   │   StateFlow     │              │   suspend fun  │  (API/Data)  │
│  只负责显示   │ ──────────────→ │  管理数据和   │ ─────────────→ │  数据来源     │
│  和用户交互   │   用户事件       │  业务逻辑     │   网络请求      │              │
└──────────────┘                 └──────────────┘                 └──────────────┘
```

|层|职责|面试通中的对应|
| --| ------------------------------| -----------------------------------|
|**View**|显示 UI、响应用户交互|HomePage、LoginPage 等 @Composable|
|**ViewModel**|管理数据状态、处理业务逻辑|HomeViewModel、LoginViewModel|
|**Model**|提供数据（网络请求、本地存储）|HttpClient、ApiService、AuthManager|

> 💡 **核心思想**：View 不直接访问 Model，而是通过 ViewModel 获取数据。ViewModel 不持有 View 的引用，只暴露数据流。这样 View 和 Model 解耦，各自独立变化。

## 二、ViewModel

使用 ViewModel 需要在 ​`app/build.gradle.kts` 中添加依赖：

```kotlin
dependencies {
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.10.0")
}
```

### 1. 什么是 ViewModel

`ViewModel`​ 是一个专门为 UI 管理数据的类，它的核心优势是**生命周期比 Activity 长**——屏幕旋转时 Activity 重建，但 ViewModel 保持不变，数据不丢失。

```plain
Activity 创建 → ViewModel 创建
Activity 旋转 → Activity 重建，ViewModel 保持（数据不丢失）
Activity 销毁 → ViewModel 销毁（onCleared 被调用）
```

### 2. 第 1 步：创建最简单的 ViewModel

先写一个空的 ViewModel 骨架：

```kotlin
import androidx.lifecycle.ViewModel

class CounterViewModel : ViewModel() {
    // 接下来在这里添加状态和方法
}
```

**解释**：继承 ​`ViewModel` 类就行。它本身不包含任何业务逻辑，你需要自己添加状态和方法。

### 3. 第 2 步：添加状态（StateFlow）

给 ViewModel 添加一个计数器状态：

```kotlin
import androidx.lifecycle.ViewModel
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.asStateFlow

class CounterViewModel : ViewModel() {
    // 私有可变状态（内部修改）
    private val _count = MutableStateFlow(0)

    // 对外暴露只读状态（外部只能读）
    val count = _count.asStateFlow()
}
```

**解释**：

- `MutableStateFlow(0)` → 创建一个可变状态流，初始值为 0。可以理解为一个"会自动通知别人的变量"
- `_count`​ 前面有 ​`_`​ 且是 ​`private` → 只能在 ViewModel 内部修改
- `asStateFlow()` → 把可变流转成只读流，外部只能读不能写

> 💡  **_private + public 模式详解**：
> 为什么要用两个变量？这是 MVVM 中的**封装原则**：
>
> - `_count`​ 是 ​`MutableStateFlow`​（可读写），用 ​`private` 修饰 → 只能在 ViewModel 内部修改
> - `count`​ 是 ​`_count.asStateFlow()`（只读），对外暴露 → 外部只能读不能写
>   这样 UI 层不能随意修改数据，必须通过 ViewModel 的方法来修改，保证数据流向单向可控。

### 4. 第 3 步：添加业务方法

```kotlin
class CounterViewModel : ViewModel() {
    private val _count = MutableStateFlow(0)
    val count = _count.asStateFlow()

    // 加1
    fun increment() {
        _count.value +=  1
    }

    // 重置为0
    fun reset() {
        _count.value = 0
    }
}
```

**解释**：

- `_count.value = _count.value + 1` → 修改状态的值，修改后所有观察者（UI 界面）自动收到通知
- UI 层只能调用 ​`increment()`​ 或 ​`reset()`​，不能直接修改 ​`_count`，数据流向可控

### 5. 第 4 步：在 Compose 中使用

![](../../_attachments/android08-fig00-20261113112117-q3vq21s.png)

把 ViewModel 和 Compose 界面连接起来：

```kotlin
import androidx.lifecycle.viewmodel.compose.viewModel

@Composable
fun CounterScreen(viewModel: CounterViewModel = viewModel()) {
    // collectAsState 把 StateFlow 转成 Compose State
    val count by viewModel.count.collectAsState()

    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("计数: $count", fontSize = 48.sp)
        Spacer(modifier = Modifier.height(16.dp))
        Button(onClick = { viewModel.increment() }) {
            Text("加1", fontSize = 20.sp)
        }
        Spacer(modifier = Modifier.height(8.dp))
        Button(onClick = { viewModel.reset() }) {
            Text("重置", fontSize = 20.sp)
        }
    }
}
```

**运行效果**：

1. 进入页面 → 显示"计数: 0"
2. 点击"加 1" → 变成"计数: 1"，再点变成"计数: 2"...
3. 点击"重置" → 变回"计数: 0"

**逐行解释**：

- `viewModel: CounterViewModel = viewModel()`​ → ​`viewModel()` 函数自动获取或创建 ViewModel 实例
- `collectAsState()` → 把 StateFlow 转成 Compose 可观察的 State，值变化时界面自动更新
- `by`​ 委托 → 让你直接用 ​`count`​ 而不是 ​`count.value`（第 3 讲学的委托属性）
- `viewModel.increment()` → 调用 ViewModel 方法修改状态 → StateFlow 通知 → 界面自动刷新

> 💡 **数据流完整路径**：
> 用户点击按钮 → 调用 ​`viewModel.increment()`
> → ViewModel 修改 ​`_count.value`
> → StateFlow 通知观察者
> → ​`collectAsState` 收到新值
> → Compose 重组（重新渲染）
> → 界面上的数字更新

### 6. AndroidViewModel（需要 Context 时）

如果需要访问 Context（如读取本地存储），用 ​`AndroidViewModel`：

```kotlin
import android.app.Application
import androidx.lifecycle.AndroidViewModel

class LoginViewModel(application: Application) : AndroidViewModel(application) {
    fun login(username: String, password: String) {
        // 可以用 getApplication() 获取 Context
        // 用于访问 DataStore 等（第9讲学）
    }
}
```

> 💡 **ViewModel vs AndroidViewModel**：
>
> - `ViewModel` → 不需要 Context
> - `AndroidViewModel(application)` → 需要 Context（如访问 DataStore、数据库）
>   面试通中所有 ViewModel 都继承 ​`AndroidViewModel`，因为需要 Context 来访问 DataStore 持久化存储。

### �

## 三、StateFlow（重点）

### 1. 什么是 StateFlow

`StateFlow`​ 是一个**持有单个值**的可观察数据流。值变化时通知所有观察者（UI 界面）自动更新。

简单理解：它就像一个"会广播的变量"——你改了它的值，所有正在看它的人都能收到通知。

### 2. 创建和更新 StateFlow

```kotlin
// 创建：必须给初始值
private val _state = MutableStateFlow("初始值")

// 更新值：所有收集者会收到通知
_state.value = "新值"

// 读取当前值
println(_state.value)  // 输出：新值
```

### 3. StateFlow 的特点

|特点|说明|对比理解|
| ----------------------| --------------------------| --------------------------|
|总是有值|创建时必须给初始值|像一个变量，任何时候都有值|
|值相同时不通知|两次设同样的值不会触发更新|避免不必要的界面刷新|
|新收集者立即收到当前值|不需要等下一次变化|进入页面就能看到当前状态|
|适合表示 UI 状态|loading、data、error 等|持续存在的状态|

### 4. 完整示例：带加载状态的 ViewModel

![](../../_attachments/android08-fig01-20261113112117-9g0lo24.png)

![](../../_attachments/android08-fig02-20261113112117-x3tnauh.png)

先不引入网络请求，用 ​`delay` 模拟加载过程，演示 StateFlow 的实际用法：

```kotlin
data class QuestionItem(
    val id: String,
    val stem: String,
    val difficulty: Int,
    val views: Int
)

class QuestionViewModel : ViewModel() {
    // 加载状态
    private val _loading = MutableStateFlow(false)
    val loading = _loading.asStateFlow()

    // 题目列表
    private val _questionList = MutableStateFlow<List<QuestionItem>>(emptyList())
    val questionList = _questionList.asStateFlow()

    // 模拟数据（第8讲学真实网络请求后替换）
    private val mockData = listOf(
        QuestionItem("1", "Activity生命周期有哪些回调？", 1, 120),
        QuestionItem("2", "Handler的底层原理是什么？", 3, 580),
        QuestionItem("3", "协程的挂起与恢复机制是怎样的？", 4, 820),
        QuestionItem("4", "View的绘制流程分哪几步？", 3, 650),
        QuestionItem("5", "如何分析和定位内存泄漏？", 4, 890)
    )

    // 加载数据
    fun loadData() {
        viewModelScope.launch {
            _loading.value = true              // 1. 显示加载中
            delay(1000)                         // 2. 模拟网络延迟（第3讲学的）
            _questionList.value = mockData      // 3. 更新列表 → UI自动刷新
            _loading.value = false             // 4. 隐藏加载中
        }
    }
}
```

**逐行解释**：

- `MutableStateFlow<List<QuestionItem>>(emptyList())` → 泛型是 List，初始值是空列表
- `viewModelScope.launch` → 在 ViewModel 协程作用域中启动（第 3 讲学的协程，后面详解）
- `_loading.value = true` → 先显示加载动画
- `delay(1000)` → 挂起 1 秒模拟网络延迟
- `_questionList.value = mockData` → 更新列表数据，UI 自动刷新
- `_loading.value = false` → 隐藏加载动画

### 5. 在 Compose 中收集 StateFlow

```kotlin
@Composable
fun QuestionScreen(viewModel: QuestionViewModel = viewModel()) {
    val loading by viewModel.loading.collectAsState()
    val list by viewModel.questionList.collectAsState()

    // 进入页面时自动加载数据
    LaunchedEffect(Unit) {
        viewModel.loadData()
    }

    if (loading) {
        Box(modifier = Modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
            CircularProgressIndicator()
        }
    } else {
        LazyColumn {
            items(list, key = { it.id }) { item ->
                Column(modifier = Modifier.fillMaxWidth().padding(16.dp)) {
                    Text(item.stem, fontSize = 15.sp, fontWeight = FontWeight.Medium)
                    Spacer(modifier = Modifier.height(4.dp))
                    Text("难度${item.difficulty} · 浏览${item.views}", fontSize = 13.sp, color = Color.Gray)
                }
                HorizontalDivider(color = Color(0xFFEEEEEE))
            }
        }
    }
}
```

**运行效果**：

1. 进入页面 → 显示转圈加载动画
2. 1 秒后 → 显示 5 道题目的列表

**解释**：

- `collectAsState()` → 把 StateFlow 转成 Compose 可观察的 State
- `LaunchedEffect(Unit) { viewModel.loadData() }` → 进入页面时自动加载（第 5 讲学的）
- `if (loading)` → 根据加载状态切换显示加载圈或列表

### 6. 面试通 HomeViewModel 的状态定义

面试通首页需要管理多个状态，模式与上面相同，只是状态更多：

```kotlin
class HomeViewModel(application: Application) : AndroidViewModel(application) {
    // 当前选中的分类下标
    private val _activeIndex = MutableStateFlow(0)
    val activeIndex = _activeIndex.asStateFlow()

    // 加载状态
    private val _loading = MutableStateFlow(false)
    val loading = _loading.asStateFlow()

    // 题目分类列表
    private val _questionTypes = MutableStateFlow<List<String>>(emptyList())
    val questionTypes = _questionTypes.asStateFlow()

    // 题目列表
    private val _questionList = MutableStateFlow<List<QuestionItem>>(emptyList())
    val questionList = _questionList.asStateFlow()

    // 排序方式（枚举）
    private val _sortType = MutableStateFlow(SortType.DEFAULT)
    val sortType = _sortType.asStateFlow()

    // 切换分类
    fun selectType(index: Int) {
        _activeIndex.value = index  // 修改状态 → UI 自动更新
        refreshList()                // 触发数据加载
    }

    // 切换排序
    fun setSortType(sort: SortType) {
        _sortType.value = sort
        refreshList()
    }

    // 加载列表数据（第8讲学真实网络请求后替换模拟数据）
    fun refreshList() {
        viewModelScope.launch {
            _loading.value = true
            try {
                delay(500)  // 模拟网络延迟
                // 第8讲学 HttpClient 后替换为真实请求
                // val result = HttpClient.request { HttpClient.api.getQuestionList() }
                // _questionList.value = result
            } catch (e: Exception) {
                e.printStackTrace()
            }
            _loading.value = false
        }
    }
}

// 排序方式枚举
enum class SortType { DEFAULT, VIEWS, DIFFICULTY }
```

**解释**：

- 面试通首页有 5 个状态，都用 ​`_private 可变 + public 只读` 模式定义
- `SortType` 是一个枚举（第 2 讲学的），表示排序方式
- `refreshList()`​ 中用 ​`delay` 模拟网络延迟，第 8 讲学 HttpClient 后替换为真实请求
- 方法内修改 ​`_xxx.value`，UI 会自动收到通知并更新——这就是响应式编程

> 💡 **为什么这里用**​`delay`​**而不是真实网络请求？**
> 因为 HttpClient 是第 8 讲的内容。
> 本讲重点是理解 MVVM 架构和数据流，用 ​`delay` 模拟可以让你专注于架构本身，不被网络细节干扰。

## 四、SharedFlow（重点）

### 1. 为什么需要 SharedFlow

先看一个真实场景：登录成功后跳转页面。

如果用 ​`StateFlow<Boolean>` 管理登录成功状态：

1. 第一次登录：​`false → true`，界面收到通知，跳转成功
2. 退出后第二次登录：​`true → true`​（值没变），界面**不收到通知**，跳转失败

用 ​`SharedFlow` 每次都能收到事件，不会有这个问题。

### 2. StateFlow vs SharedFlow 对比

|特性|StateFlow|SharedFlow|
| --------| -------------------------------| --------------------------------|
|值|持有当前值（持续状态）|不持有（事件消费即消失）|
|重复值|相同值不通知|每次都通知|
|初始值|必须有|不需要|
|新订阅者|立即收到当前值|不收到之前的事件|
|适用场景|loading、data、error 等持续状态|导航跳转、Toast 提示等一次性事件|

### 3. 完整示例：模拟登录

UI 界面搭建：

![](../../_attachments/android08-fig03-20261113112117-oku5cyw.png)

```kotlin
@Composable
fun LoginScreen(viewModel: LoginViewModel = viewModel()) {
    var username by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }

    // UI
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        TextField(
            value = username,
            onValueChange = { username = it },
            label = { Text("用户名") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(8.dp))
        TextField(
            value = password,
            onValueChange = { password = it },
            label = { Text("密码") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(16.dp))
        Button(
            onClick = { },
            enabled = true
        ) {
            Text("登录")
        }
        Spacer(modifier = Modifier.height(8.dp))
        Text("测试账号: admin/123456 或 test/test123", fontSize = 12.sp, color = Color.Gray)
    }
}
```

先不引入网络请求，用 ​`delay` 模拟登录过程，演示 StateFlow + SharedFlow 的配合：

```kotlin
class LoginViewModel : ViewModel() {
    // 持续状态用 StateFlow：加载中
    private val _loading = MutableStateFlow(false)
    val loading = _loading.asStateFlow()

    // 一次性事件用 SharedFlow：登录成功（通知UI跳转）
    // 设置1个缓冲区。如果没有收集者时 emit 会挂起等待，设置缓冲区后事件不会丢失
    private val _loginSuccess = MutableSharedFlow<Unit>(extraBufferCapacity = 1)
    val loginSuccess = _loginSuccess.asSharedFlow()

    // 一次性事件用 SharedFlow：错误消息（通知UI显示Toast）
    private val _error = MutableSharedFlow<String>(extraBufferCapacity = 1)
    val error = _error.asSharedFlow()

    // 模拟用户数据（正式项目第9讲用 AuthManager 持久化）
    private val validUsers = mapOf(
        "admin" to "123456",
        "test" to "test123"
    )

    fun login(username: String, password: String) {
        if (_loading.value) return  // 防重复点击

        viewModelScope.launch {
            _loading.value = true                    // 1. 显示加载中
            try {
                delay(1000)                          // 2. 模拟网络延迟

                if (validUsers[username] == password) {
                    // 3. 登录成功 → 发射成功事件
                    _loginSuccess.emit(Unit)
                } else {
                    // 4. 登录失败 → 发射错误事件
                    _error.emit("用户名或密码错误")
                }
            } catch (e: Exception) {
                _error.emit(e.message ?: "登录失败")
            }
            _loading.value = false                   // 5. 隐藏加载中
        }
    }
}
```

**逐行解释**：

- `MutableSharedFlow<Unit>`​ → 泛型是 ​`Unit`，表示这个事件没有携带数据，只是一个"发生了"的信号
- `extraBufferCapacity = 1`​ → 设置 1 个缓冲区。如果没有收集者时 ​`emit` 会挂起等待，设置缓冲区后事件不会丢失
- `_loginSuccess.emit(Unit)`​ → 发射登录成功事件。​`emit` 是 suspend 函数，确保事件被接收到
- `_error.emit("用户名或密码错误")` → 发射错误消息，携带字符串数据
- `validUsers` → 模拟用户数据库，正式项目用网络请求验证

> 💡 **emit vs tryEmit**：
>
> - `emit(value)` → suspend 函数，缓冲区满时会挂起等待（确保事件不丢失）
> - `tryEmit(value)` → 普通函数，缓冲区满时静默丢弃事件（可能丢事件）

### 4. 在 Compose 中收集 SharedFlow

![](../../_attachments/android08-fig04-20261113112117-9if3yjj.png)

![](../../_attachments/android08-fig05-20261113112117-0g5wq0b.png)

StateFlow 和 SharedFlow 的收集方式**不同**：

```kotlin
@Composable
fun LoginScreen(viewModel: LoginViewModel = viewModel()) {
    var username by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }

    // StateFlow → collectAsState
    val loading by viewModel.loading.collectAsState()

    // SharedFlow → LaunchedEffect + collect
    val context = LocalContext.current

    // 收集登录成功事件
    LaunchedEffect(Unit) {
        viewModel.loginSuccess.collect {
            // 登录成功 → 显示提示（正式项目跳转页面）
            Toast.makeText(context, "登录成功！", Toast.LENGTH_SHORT).show()
        }
    }

    // 收集错误事件
    LaunchedEffect(Unit) {
        viewModel.error.collect { msg ->
            Toast.makeText(context, msg, Toast.LENGTH_SHORT).show()
        }
    }

    // UI
    Column(
        modifier = Modifier.fillMaxSize().padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        TextField(
            value = username,
            onValueChange = { username = it },
            label = { Text("用户名") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(8.dp))
        TextField(
            value = password,
            onValueChange = { password = it },
            label = { Text("密码") },
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(modifier = Modifier.height(16.dp))

        Button(
            onClick = { viewModel.login(username, password) },
            enabled = !loading
        ) {
            Text(if (loading) "登录中..." else "登录")
        }

        Spacer(modifier = Modifier.height(8.dp))
        Text("测试账号: admin/123456 或 test/test123", fontSize = 12.sp, color = Color.Gray)
    }
}
```

**运行效果**：

1. 输入 admin / 123456 → 点击登录 → 显示"登录中..." → 1 秒后 Toast "登录成功！"
2. 输入错误密码 → 点击登录 → 显示"登录中..." → 1 秒后 Toast "用户名或密码错误"
3. 登录中按钮禁用，防止重复点击

**解释**：

- `LaunchedEffect(Unit)` → 在页面存活期间一直收集事件，页面销毁时自动取消（第 5 讲学的）
- `viewModel.loginSuccess.collect { }` → 每次收到事件时执行大括号内的代码
- `Toast.makeText(context, ...)` → Android 原生 Toast 提示

> 💡 **StateFlow 和 SharedFlow 的收集方式不同**：
>
> - `StateFlow`​ → 用 ​`collectAsState()` 收集，转成 Compose State，界面自动更新
> - `SharedFlow`​ → 用 ​`LaunchedEffect { flow.collect { } }` 收集，处理一次性事件

## 五、viewModelScope

`viewModelScope` 是 ViewModel 专属的协程作用域（第 3 讲学过协程），生命周期绑定 ViewModel：

```kotlin
class MyViewModel : ViewModel() {
    fun loadData() {
        // viewModelScope 绑定 ViewModel 生命周期
        // ViewModel 销毁时自动取消所有协程
        viewModelScope.launch {
            delay(2000)                    // 模拟耗时操作
            println("数据加载完成")         // 在 Logcat 中查看
        }
    }
}
```

**解释**：网络请求等异步操作需要在协程中执行。​`viewModelScope.launch` 启动的协程会在 ViewModel 销毁时自动取消，不用担心内存泄漏。

|协程作用域|生命周期|使用场景|
| ----------| -------------------| -----------------------------|
|`viewModelScope`|ViewModel 存活期间|网络请求、数据处理（**最常用**）|
|`rememberCoroutineScope`|Composable 存活期间|UI 交互（点击事件中启动协程）|
|`LaunchedEffect`|key 存活期间|进入页面自动加载、收集事件|

> 💡 **第 3 讲学过的协程作用域回顾**：
>
> - `runBlocking` → 阻塞当前线程，仅用于练习/测试
> - `lifecycleScope.launch` → Activity 存活期间，不阻塞主线程（第 3 讲用过）
> - `viewModelScope.launch`​ → ViewModel 存活期间，**正式项目最常用**

## 六、完整的 MVVM 数据流

以加载题目列表为例，完整数据流：

```plain
1. 用户打开页面
   ↓
2. View（Compose）调用 viewModel.loadData()
   ↓
3. ViewModel 在 viewModelScope.launch 中执行
   ↓
4. delay 模拟网络延迟（第8讲替换为真实 HTTP 请求）
   ↓
5. ViewModel 更新 _questionList.value = result
   ↓
6. StateFlow 通知 collectAsState
   ↓
7. Compose 自动重组 → LazyColumn 显示题目列表
```

**回顾 CounterScreen 的数据流**：

```plain
用户点击"加1"按钮
  ↓
调用 viewModel.increment()
  ↓
ViewModel 修改 _count.value = _count.value + 1
  ↓
StateFlow 发出通知
  ↓
collectAsState 收到新值
  ↓
Compose 重组 → Text("计数: $count") 更新
```

## 七、动手练习：完整的 MVVM 模式

我们来做一个待办事项应用，综合练习 StateFlow + SharedFlow + viewModelScope。

![](../../_attachments/android08-fig06-20261113112118-6kvgueo.png)

![](../../_attachments/android08-fig07-20261113112118-r2ihscy.png)

### 第 1 步：定义数据模型

```kotlin
data class TodoItem(
    val id: Int,
    val title: String,
    val isDone: Boolean = false  // 默认未完成
)
```

**解释**：​`isDone`​ 默认值为 ​`false`，创建时可以不传（第 2 讲学的默认参数）。

### 第 2 步：创建 ViewModel

```kotlin
class TodoViewModel : ViewModel() {
    // 列表数据 → StateFlow（持续状态）
    private val _items = MutableStateFlow<List<TodoItem>>(emptyList())
    val items = _items.asStateFlow()

    // Toast 提示 → SharedFlow（一次性事件）
    private val _toast = MutableSharedFlow<String>(extraBufferCapacity = 1)
    val toast = _toast.asSharedFlow()

    private var nextId = 1  // 自增ID

    // 添加待办
    fun addItem(title: String) {
        if (title.isBlank()) {
            viewModelScope.launch { _toast.emit("标题不能为空") }
            return
        }
        val newItem = TodoItem(nextId++, title)
        _items.value += newItem  // 列表追加新项
    }

    // 切换完成状态
    fun toggleDone(item: TodoItem) {
        _items.value = _items.value.map {
            if (it.id == item.id) it.copy(isDone = !it.isDone) else it
        }
    }

    // 删除项
    fun deleteItem(item: TodoItem) {
        _items.value = _items.value.filter { it.id != item.id }
        viewModelScope.launch { _toast.emit("已删除: ${item.title}") }
    }
}
```

**解释**：

- 列表数据用 ​`StateFlow`（持续存在，界面需要一直显示）
- Toast 提示用 ​`SharedFlow`（一次性事件，显示完就消失）
- `isBlank()` → 判断字符串是否为空或全是空格（第 2 讲学的）
- `_items.value + newItem` → 列表追加元素，生成新列表
- `map`​ → 遍历列表，找到目标项用 ​`copy()` 修改（第 2 讲学的 data class copy）
- `filter` → 过滤掉指定项，返回新列表

### 第 3 步：创建完整 UI

```kotlin
@Composable
fun TodoApp(viewModel: TodoViewModel = viewModel()) {
    // StateFlow → collectAsState
    val items by viewModel.items.collectAsState()
    var inputText by remember { mutableStateOf("") }

    // SharedFlow → LaunchedEffect + collect
    val context = LocalContext.current
    LaunchedEffect(Unit) {
        viewModel.toast.collect { msg ->
            Toast.makeText(context, msg, Toast.LENGTH_SHORT).show()
        }
    }

    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
        // 输入区
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            TextField(
                value = inputText,
                onValueChange = { inputText = it },
                modifier = Modifier.weight(1f),
                placeholder = { Text("输入待办...") }
            )
            Button(onClick = {
                viewModel.addItem(inputText)
                inputText = ""  // 清空输入框
            }) { Text("添加") }
        }

        Spacer(modifier = Modifier.height(16.dp))

        // 列表
        LazyColumn(modifier = Modifier.fillMaxSize()) {
            items(items, key = { it.id }) { item ->
                Row(
                    modifier = Modifier
                        .fillMaxWidth()
                        .padding(vertical = 8.dp)
                        .clickable { viewModel.toggleDone(item) },
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    Text(
                        item.title,
                        modifier = Modifier.weight(1f),
                        textDecoration = if (item.isDone) TextDecoration.LineThrough else null,
                        color = if (item.isDone) Color.Gray else Color.Black
                    )
                    Text(
                        "删除",
                        color = Color.Red,
                        modifier = Modifier.clickable { viewModel.deleteItem(item) }
                    )
                }
                HorizontalDivider()
            }
        }
    }
}
```

### 第 4 步：在 MainActivity 中运行

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                TodoApp()
            }
        }
    }
}
```

> 💡 **验证点**：
>
> 1. 输入文字点"添加"，列表出现新项
> 2. 点击待办项，文字加删除线（用 ​`copy()` 更新状态）
> 3. 点击"删除"，项消失（用 ​`filter` 过滤），Toast 提示"已删除"
> 4. 输入空文字点"添加"，收到 Toast 提示"标题不能为空"（SharedFlow 一次性事件）
> 5. 综合练习了 StateFlow（列表数据）+ SharedFlow（Toast 事件）+ viewModelScope + collectAsState

**练习要点**：

1. `StateFlow` 管理持续状态（列表数据）
2. `SharedFlow` 管理一次性事件（Toast 提示）
3. `viewModelScope.launch` 在协程中发射事件
4. `collectAsState()` 收集 StateFlow → 界面自动更新
5. `LaunchedEffect { collect {} }` 收集 SharedFlow → 处理一次性事件

## 扩展知识：架构演进与 LiveData

### 1. Android 架构演进

Android 架构经历了三个阶段，面试中经常问到：

|阶段|模式|特点|问题|
| ----| ----| --------------------------------------| ----------------------------------|
|早期|**MVC**|Activity 同时充当 View 和 Controller|代码臃肿，Activity 越来越大|
|中期|**MVP**|View 和 Model 完全解耦，Presenter 中转|接口过多，样板代码多|
|现在|**MVVM**|ViewModel 通过数据流自动驱动 UI 更新|学习曲线较陡（Compose 降低了难度）|

**简单理解**：

- **MVC**：Activity 什么都管（显示 + 逻辑 + 数据），代码像一锅粥
- **MVP**：View 和 Model 不直接接触，通过 Presenter 传话，但接口写到手酸
- **MVVM**：ViewModel 暴露数据流，View 自动响应，不用手动调刷新

> 💡 **面试通为什么选 MVVM？**  因为 Compose + StateFlow 天然契合 MVVM——ViewModel 暴露 StateFlow，Compose 通过 ​`collectAsState` 自动更新，不需要手动调用刷新方法。

### 2. LiveData vs StateFlow

`LiveData`​ 是 Android 官方提供的可观察数据持有者，在 Compose 之前广泛使用。​`StateFlow` 是 Kotlin 协程提供的替代方案。

|特性|LiveData|StateFlow|
| ------------| ------------------------| ----------------------------|
|初始值|不需要|必须有|
|生命周期感知|是（自动在 onStop 暂停）|否（需 collectAsState 配合）|
|重复值|每次都通知|相同值不通知|
|线程|只能在主线程更新|可指定调度器|
|与协程|需要适配|原生支持|

> 💡 **为什么面试通用 StateFlow？**  因为项目全面采用 Kotlin 协程，StateFlow 与协程生态天然契合。LiveData 是基于 Java 的旧方案，在纯 Kotlin + Compose 项目中 StateFlow 是更现代的选择。但面试中可能会问到 LiveData，了解区别即可。

## 本讲小结

|知识点|关键语法|项目中的对应|
| -----------------------| -----------------------------| ----------------------------------|
|MVVM 架构|View-ViewModel-Model 三层|整个应用架构|
|ViewModel|`class VM : ViewModel()`|HomeViewModel、LoginViewModel|
|AndroidViewModel|`class VM(app) : AndroidViewModel(app)`|所有 ViewModel（需要 Context）|
|_private + public|`_x`​ 私有可变 + ​`x` 只读暴露|所有 StateFlow|
|viewModelScope|`viewModelScope.launch { }`|所有网络请求|
|MutableStateFlow|`MutableStateFlow(初始值)`|loading、questionList、activeIndex|
|asStateFlow|`_flow.asStateFlow()`|对外暴露只读流|
|collectAsState|`flow.collectAsState()`|Compose 中收集 StateFlow|
|MutableSharedFlow|`MutableSharedFlow<T>(extraBufferCapacity=1)`|loginEvent、error|
|emit|`flow.emit(value)`|发射一次性事件|
|StateFlow vs SharedFlow|持续状态 vs 一次性事件|loading vs 登录成功跳转|
|viewModel()|`viewModel()`|Compose 中获取 ViewModel|
|架构演进|MVC → MVP → MVVM|面试通采用 MVVM|
|LiveData vs StateFlow|StateFlow 与协程天然集成|所有状态管理|

## 下节预告

第 8 讲学习 **网络请求**（重难点）：Retrofit2 + OkHttp4 + Kotlinx Serialization——打通数据来源，连接真实 API。本讲中用 ​`delay`​ 模拟的网络请求将替换为真实的 HTTP 请求，​`HttpClient`​、​`ApiService` 等组件将在第 8 讲完整实现。
