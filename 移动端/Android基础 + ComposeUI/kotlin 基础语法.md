> [!note]
> 学习目标
>
> - 掌握 Kotlin 最基础的语法：变量、类型、函数、字符串模板、控制流入门。

## 一、理解 MainActivity.kt

打开 ​`MainActivity.kt`，你会看到类似这样的代码。不要被陌生的关键字吓到，我们来逐行理解：

```kotlin
// 1. package 声明当前文件属于哪个包（类似文件夹路径）
package com.practice.kotlin

// 2. import 导入需要用到的工具类（类似 Python 的 import）
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.material3.Text

// 3. class 定义一个类，继承自 ComponentActivity
//    ComponentActivity 是 Android 提供的基类，管理 Activity 生命周期
class MainActivity : ComponentActivity() {

    // 4. override 重写父类方法
    //    onCreate 是 Activity 创建时调用的方法
    //    Bundle? 是可空类型（第3讲详细讲），现在理解为"可能为空的数据包"
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)  // 调用父类的初始化

        // 5. setContent 设置页面内容，里面写 Compose UI
        //    {} 里的代码描述了界面长什么样
        setContent {
            Text("Hello Android")  // 在屏幕上显示文字
        }
    }
}
```

> 💡 **暂时不需要完全理解上面的代码**，只需要知道：

- `class MainActivity : ComponentActivity()` → 这是 Android 的页面入口
- `onCreate` → 页面创建时执行
- `setContent { ... }` → 里面写界面代码
- 我们的主要学习重点是 ​`{ }` 里面的内容

## 二、变量与类型

### 1. val 与 var

Kotlin 用两个关键字声明变量：

```kotlin
fun main(){
    // val = 只读变量（赋值后不可修改），相当于 Java 的 final
    val name = "张三"
    // name = "李四"  // ❌ 编译报错，val 不可重新赋值

    // var = 可变变量（可以重新赋值）
    var age = 25
    age = 26  // ✅ 正确
}
```

> 💡 **记忆口诀**：**val = value（值不变），var = variable（可变）** 。优先用 val，需要修改时才用 var。

> [!warning]
> **项目中的例子**：
>
> - 面试通中 ​`val BASE_URL = "https://api-harmony-teach.itheima.net/hm/"` 用 val，因为地址不会变；
> - `var token: String = ""` 用 var，因为登录后要更新。

### 2. 基本类型

Kotlin 不区分基本类型和包装类，全部是对象：

```kotlin
val i: Int = 42           // 整数
val l: Long = 42L         // 长整型
val d: Double = 3.14      // 双精度浮点
val f: Float = 3.14f      // 单精度浮点
val b: Boolean = true     // 布尔
val c: Char = 'A'         // 字符
val s: String = "Hello"   // 字符串
```

> 💡 **项目中的例子**：

- `Int`​ → 题目难度 ​`difficulty: Int = 0`​、浏览量 ​`views: Int = 0`
- `String`​ → 用户名 ​`username: String = ""`​、题目标题 ​`stem: String`
- `Boolean`​ → 打卡状态 ​`flag: Boolean`
- `Long`​ → 时间戳 ​`startTime: Long`​、​`endTime: Long`

### 3. 类型推断

Kotlin 可以自动推断类型，大多数情况不需要手动声明：

```kotlin
val count = 10            // 自动推断为 Int
val price = 9.9           // 自动推断为 Double
val message = "你好"       // 自动推断为 String
val isLoggedIn = false    // 自动推断为 Boolean
```

### 4. 类型转换

```kotlin
val str = "123"
val num = str.toInt()     // String → Int = 123

val num2 = 42
val str2 = num2.toString()  // Int → String = "42"
```

> 💡 **项目中的例子**：网络请求返回的题目 ID 是字符串 ​`"42"`​，需要 ​`id.toInt()` 转成数字进行计算。

## 三、函数

### 1. 基本语法

```kotlin
// fun 函数名(参数名: 参数类型): 返回类型 { 函数体 }
fun add(a: Int, b: Int): Int {
    return a + b
}

// 调用
val result = add(3, 5)  // result = 8
```

> 💡 **关键区别**：Kotlin 函数用 ​`fun`​ 关键字声明，参数格式是 ​`参数名: 类型`​（不是 ​`类型 参数名`​），返回类型在 ​`)` 之后。

### 2. 表达式函数

函数体只有一行时，可以简化：

```kotlin
// 完整写法
fun add(a: Int, b: Int): Int {
    return a + b
}

// 简化写法（= 替代 return 和花括号）
fun add(a: Int, b: Int): Int = a + b

// 进一步简化（返回类型也可推断）
fun add(a: Int, b: Int) = a + b
```

> 💡 **项目中的例子**：
> ​`fun isLoggedIn(): Boolean = _currentUser.value.token.isNotEmpty()` 就是表达式函数。

### 3. 默认参数

```kotlin
fun greet(name: String, greeting: String = "你好") {
    println("$greeting, $name!")
}

greet("张三")              // 你好, 张三!
greet("李四", "Hello")     // Hello, 李四!
```

> 💡 **项目中的例子**：
> 面试通中 ​`fun HcClockIn(clockInCount: Int = 0, onClick: () -> Unit = {})` 的参数都有默认值，调用时可以不传。

### 4. 命名参数

当参数较多时，用命名参数提高可读性：

```kotlin
fun createUser(name: String, age: Int, city: String) {
   println("姓名：$name, 年龄：$age, 城市：$city")
}

// 参数太多时，用命名参数提高可读性
createUser(
    name = "王五",
    age = 30,
    city = "北京"
)
```

> 💡 **项目中的例子**：
> Compose 组件大量使用命名参数，如:
> ​`Text(`
> ​`text = "面试通", `
> ​`fontSize = 20.sp, `
> ​`fontWeight = FontWeight.Bold, `
> ​`color = Color.Black`
> ​`)`

## 六、字符串模板

Kotlin 字符串支持用 ​`$` 嵌入变量和表达式：

```kotlin
val name = "张三"
val age = 25

// 1. 嵌入变量：$变量名
val s1 = "我叫$name，今年$age 岁"
// 输出: 我叫张三，今年25岁

// 2. 嵌入表达式：${表达式}
val s2 = "明年${age + 1}岁"
// 输出: 明年26岁

// 3. 多行字符串（三个引号）
val s3 = """
    姓名：$name
    年龄：$age
""".trimIndent()
```

> 💡 **项目中的例子**：

- `"Bearer $token"` → 拼接 Authorization 请求头
- `"已连续打卡"`​ + ​`"$clockInCount 天"` → 打卡天数显示
- `"最难: ${it.stem} (浏览${it.views})"` → 题目信息拼接

## 七、控制流入门

控制流决定代码的执行顺序。本讲只做入门介绍，第 2 讲会详细讲解。

### 1. if 表达式

Kotlin 的 ​`if` 是表达式，有返回值：

```kotlin
val a = 10
val b = 20

// if 作为表达式
val max = if (a > b) a else b  // max = 20
```

### 2. when 表达式（类似 switch）

```kotlin
val day = 3
val dayName = when (day) {
    1 -> "周一"
    2 -> "周二"
    3 -> "周三"
    4 -> "周四"
    5 -> "周五"
    else -> "周末"
}
// dayName = "周三"
```

> 💡 **项目中的例子**：面试通中难度标签组件 ​`HcTag`​ 用 ​`when` 判断难度等级：

```kotlin
val tagInfo = when (difficulty) {
    1, 2 -> "简单" to AppColors.Green
    3, 4 -> "一般" to AppColors.Blue
    5 -> "困难" to AppColors.MainColor
    else -> "" to Color.Gray
}
```

### 3. for 循环

```kotlin
// 遍历范围
for (i in 1..5) {
    println(i)  // 1, 2, 3, 4, 5
}

// 遍历集合
val fruits = listOf("苹果", "香蕉", "橘子")
for (fruit in fruits) {
    println(fruit)
}

// 带索引遍历
for ((index, fruit) in fruits.withIndex()) {
    println("$index: $fruit")  // 0: 苹果, 1: 香蕉, 2: 橘子
}
```

## 八、动手练习

在 ​`MainActivity.kt`​ 的 ​`setContent` 中编写练习代码。

> 💡 **关于 Compose 组件的说明**：下面的练习中用到了 ​`Column`​、​`Text`​ 等组件，这些是 Compose 的 UI 组件——​`Column`​ 表示垂直排列，​`Text` 表示显示文字。第 4 讲会详细学习，现在只需要照着写、能运行就行。

![](../../_attachments/android02-fig00-20261113112052-30qcsz5.png)

```kotlin
package com.practice.kotlin

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Text
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // === 练习区域：Kotlin 基础语法 ===
        val appName = "面试通"
        val version = 1.0
        val greeting = greet(appName)
        val sumResult = sum(1, 10)

        setContent {
            // Column 表示垂直排列，第4讲详细学
            Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
                Text(text = greeting, fontSize = 20.sp)
                Text(text = "版本号: $version", fontSize = 16.sp)
                Text(text = "1到10的和: $sumResult", fontSize = 16.sp)
            }
        }
    }

    // 函数练习：带默认参数 + 字符串模板
    fun greet(name: String, prefix: String = "欢迎来到"): String {
        return "$prefix$name!"
    }

    // 函数练习：for 循环累加
    fun sum(start: Int, end: Int): Int {
        var total = 0
        for (i in start..end) {
            total += i
        }
        return total
    }
}
```

**练习要点**：

1. `val`​ 声明只读变量，​`var` 声明可变变量
2. 函数用 ​`fun`​ 声明，参数格式 ​`名: 类型`
3. 字符串模板用 ​`$变量`​ 和 ​`${表达式}`
4. `for (i in start..end)` 遍历数字范围

## 本讲小结

|知识点|关键语法|项目中的对应|
| ----------| ----------------------------------| -----------------------|
|val / var|`val x = "值"`​ / ​`var y = 0`|所有变量声明|
|基本类型|Int, String, Boolean, Double, Long|数据模型字段类型|
|类型推断|`val x = 10` 自动推断为 Int|大部分变量声明|
|函数|`fun name(param: Type): Type { }`|ViewModel 中的方法|
|表达式函数|`fun add(a, b) = a + b`|isLoggedIn() 等简单函数|
|默认参数|`param: Type = defaultValue`|组件的默认值|
|命名参数|`name = value`|Compose 组件调用|
|字符串模板|`$var`​ / ​`${expr}`|UI 文本拼接、请求头拼接|
|when|`when(x) { 1 -> ... }`|难度标签判断、排序逻辑|
|for|`for (item in list)`|遍历题目列表|
