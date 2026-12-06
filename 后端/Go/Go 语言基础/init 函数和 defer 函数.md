### init 函数

一个特殊的函数, 有如下特性:

1. 不能由其他函数调用, 会在 main 函数调用之前自动调用
2. init 函数不能作为参数传入
3. 不能有传入参数和返回值
4. 一个 go 文件可以有多个 init 函数, 谁在前面就先执行谁

```go
package main

import "fmt"

// 第一个init函数
func init() {
	fmt.Println("This is Init 1")
}

func main() {
	fmt.Println("This is Main Func")
}

// 第二个init函数
func init() {
	fmt.Println("This is Init 2")
}
```

以上代码输出为:

```txt
This is Init 1
This is Init 2
This is Main Func
```

### defer 函数

他也是特殊的函数, 有如下特性:

1. 用于注册延迟调用
2. 这些调用直到 return 前才可以被执行, 因此可以用来做资源清理
3. 多个 defer 语句, 按照先进后出的方式执行, 谁距离 return 近就先执行谁
4. defer 中的变量, 在 defer 声明前就决定了

```go
package main

import "fmt"

func main() {
	// defer可以写在main方法里面
	defer func() {
		fmt.Println("Defer 1")
	}()

	defer func() {
		fmt.Println("Defer 2")
	}()
}
```

以上输出为:

```txt
Defer 2
Defer 1
```

> [!note]
> 但是如果里面需要使用变量, 变量的声明仍然需要在前面进行声明.
