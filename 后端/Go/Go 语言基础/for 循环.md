### 基本使用

总体和别的语言差不多, 还是三个部分, 不过这里可以进行一个简化而已.

```go
package main

import "fmt"

func main() {
	var mySum = 0

	// 可以看到, 还是可以没有括号, 别的没啥区别了
	for i := 1; i <= 100; i++ {
		mySum += i
	}

	fmt.Println("1~100的和为", mySum)
}
```

### while 模式

这里需要注意, go 语言是没有 while 循环的, 如果需要使用, 则需要从 for 循环进行一些变化.

### 遍历切片

直接上代码进行理解吧, 不同的语言肯定写的方法不太一样.

```go
package main

import "fmt"

func main() {
	var list = []string{"Hello", "World"}

	// for循环可以直接按照长度进行遍历
	for i := 0; i < len(list); i++ {
		fmt.Print(list[i] + " ")
	}
	fmt.Print("\n")

	// 还有一种遍历方式
	for index, item := range list {
		fmt.Println(index, "->", item)
	}
}
```

第二种比较简单一些, 类似于迭代器了.

### 遍历 map

还是使用简单方式, 第一个代表 key, 第二个代表 value

```go
package main

import "fmt"

func main() {
	var myMap = map[string]string{
		"Target1": "Kaede",
		"Target2": "Shimizu",
	}

	for key, value := range myMap {
		fmt.Println(key, "->", value)
	}
}
```

### break & continue

这里和其他语言的功能一样, 不做过多的演示了.
