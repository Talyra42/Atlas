### 线程安全

简单说, 如果两个线程操作了同一个东西, 那么可能导致最后的这个东西的值不一定是多少. 比如下面这个代码:

```go
package main

import (
	"fmt"
	"sync"
)

var mySum = 0
var wait = sync.WaitGroup{}

func add() {
	for i := 0; i < 10000; i++ {
		mySum += i
	}
	wait.Done()
}

func sub() {
	for i := 0; i < 10000; i++ {
		mySum -= i
	}
	wait.Done()
}

func main() {
	wait.Add(2)
	go add()
	go sub()
	wait.Wait()

	fmt.Println(mySum) // -44689347 ? 随机数
}
```

这显然是不对的, 所以我们需要加锁.

```go
package main

import (
	"fmt"
	"sync"
)

var mySum = 0
var wait = sync.WaitGroup{}

// 定义一个锁
var lock sync.Mutex

func add() {
	// 运行之前 锁定一下
	lock.Lock()

	for i := 0; i < 10000; i++ {
		mySum += i
	}

	// 结束了 解锁
	lock.Unlock()
	wait.Done()
}

func sub() {
	lock.Lock()
	for i := 0; i < 10000; i++ {
		mySum -= i
	}
	lock.Unlock()
	wait.Done()
}

func main() {
	wait.Add(2)
	go add()
	go sub()
	wait.Wait()

	fmt.Println(mySum) // 0
}
```

加上锁就是安全的了.

### sync.Map

如果尝试再多线程里面操作同一个 map, 那么会出现问题, 因为 map 本来就不应该可以一边读一边写.

为了安全, 我们可以使用另外一种 map.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	// 定义一个多线程可访问的map
	var maps = sync.Map{}

	// 存储数据
	go func() {
		for {
			maps.Store(1, "Kaede")
		}
	}()

	// 读取数据
	go func() {
		for {
			val, ok := maps.Load(1)
			fmt.Println(val, ok)
		}
	}()

	// 保证程序运行 不然直接结束了看不到东西
	select {}
}
```

这就是 sync.Map.

> [!note]
> 另外还有一些方法, 根据方法名基本就知道意思了.
