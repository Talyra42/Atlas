### 数组

可以按照如下方式定义一个数组:

```go
package main

import "fmt"

func main() {
	// 定义一个数组
	var nameList [3]string = [3]string{"Kaede", "Shimizu", "123"}

	// 可以直接打印数组
	fmt.Println(nameList) // [Kaede Shimizu 123]
}
```

如果想要访问数组的某个元素, 使用方括号进行访问即可.

```go
package main

import "fmt"

func main() {
	var nameList [3]string = [3]string{"Kaede", "Shimizu", "123"}
	fmt.Println(nameList)

	// 访问其中的某个元素
	fmt.Println(nameList[0])
}
```

如果我们需要获取最后一个元素, 可以直接使用 len 方法获取长度, 然后-1 得到.

```go
package main

import "fmt"

func main() {
	var nameList [3]string = [3]string{"Kaede", "Shimizu", "123"}
	fmt.Println(nameList)

	// 访问其中的某个元素
	fmt.Println(nameList[0])

	// 访问最后一个元素
	fmt.Println(nameList[len(nameList)-1])
}
```

但是 go 是不支持负向索引的 (比如 arr\[-1\])

### 切片

#### 基本使用

Go 的数组需要注意, 我们是不能修改长度的, 也没有所谓的方法可以进行调用, 非常的干净.

所以 go 除了一个数组 Plus, 叫做切片 slice (也可以叫做列表, 更加明白一点)

```go
package main

import "fmt"

func main() {
	// 切片是从数组过来的 但是它相比数组有更多的好处 类似于vector
	// 和定义数组很像, 不过我们不需要初始化, 也不需要设置长度
	// 那么这个就是一个切片了
	var nameList []string

	// 随后就可以使用一些方法了, 比如append, 传入一个切片和元素, 追加到最后面
	nameList = append(nameList, "Kaede")
	nameList = append(nameList, "Good")

	fmt.Println(nameList) // [Kaede Good]

	// 单独获取和数组一摸一样
	fmt.Println(nameList[0])
}
```

---

有一个需要注意, 如果一个切片没有初始化, 那么就是 nil (也就是别的语言的 null, 空)

```go
package main

import "fmt"

func main() {
	var nameList []string
	fmt.Println(nameList)        // []
	fmt.Println(nameList == nil) // true
}
```

很神奇, 虽然输出是一个框框, 但是仍然是一个 nil.

#### make 函数

简单来说, 就是可以用来直接创建一个指定容量, 指定长度的切片.

```go
package main

import "fmt"

func main() {
	var nameList []string
	nameList = make([]string, 10)
	fmt.Println(len(nameList))
}
```

第三个参数我们一般来说不写, 代表了容量, 一般来说等于自身长度.

#### 排序

Go 提供了一些方法, 可以直接对切片进行排序.

```go
package main

import (
	"fmt"
	"sort"
)

func main() {
	list := []int{1, 3, 5, 6, 4, 2}
	fmt.Println("排序前", list)

	// 调用排序方法 默认是升序
	sort.Ints(list)
	fmt.Println("升序", list)

	// 使用Sort进行降序排列
	sort.Sort(sort.Reverse(sort.IntSlice(list)))
	fmt.Println("降序", list)
}
```

这里的 Ints 就是对 int 进行排序, 别的类型使用对应的类型即可.

降序中, 第一步是转换为一个拥有排序能力的对象, 然后通过反转, 让排序器认为现在大的应该在前面, 最后进行一个排序.

新版本来说, 我们可以使用传入回调方法的形式来排序, 比这样可能更容易理解.

### map

其实就是一个字典, 一种映射关系, key-value.

我们可以按照如下定义一个 map, 并且获取其中的值.

```go
package main

import "fmt"

func main() {
	// 定义一个字典出来
	var userMap = map[int]string{
		// 这里的意思是 int是key, string是value
		1: "Kaede",
		2: "Shimizu",
	}

	// 打印
	fmt.Println(userMap)

	// 可以通过key访问, 虽然还是[]
	fmt.Println(userMap[1])

	// 如果访问没有的元素, 不会报错, 但是会输出一个空字符串
	// 我们一般判断很麻烦, 而且可能真的有空字符串的值
	// 这里需要使用它一个参数去接它
	value, ok := userMap[3]
	fmt.Println(value, ok)

	if ok {
		// ok代表拿到了, 否则就是没拿到
		fmt.Println("拿到了")
	} else {
		fmt.Println("没拿到")
	}
}
```

如果需要设置一个值, 可以直接使用等于号.

```go
package main

import "fmt"

func main() {
	// 定义一个字典出来
	var userMap = map[int]string{
		// 这里的意思是 int是key, string是value
		1: "Kaede",
		2: "Shimizu",
	}

	// 打印
	fmt.Println(userMap) // map[1:Kaede 2:Shimizu]

	userMap[1] = "Baize"
	fmt.Println(userMap) // map[1:Baize 2:Shimizu]
}
```

如果需要删除, 则使用 delete 方法.

```go
package main

import "fmt"

func main() {
	// 定义一个字典出来
	var userMap = map[int]string{
		// 这里的意思是 int是key, string是value
		1: "Kaede",
		2: "Shimizu",
	}

	// 打印
	fmt.Println(userMap) // map[1:Kaede 2:Shimizu]

	// delete需要传入map和对应内容的key
	delete(userMap, 1)
	fmt.Println(userMap) // map[2:Shimizu]
}
```

---

另外, map 需要进行初始化, 比如:

```go
package main

import "fmt"

func main() {
	// 初始化一个空的map
	var aMap = make(map[string]string)
	fmt.Println(aMap)
}
```

这是最标准的, 其他的方法我不记录了.
