### 协程

#### 引言

Go 一开始就原生支持协程了, 这真的比其他的语言要方便很多.

协程一般会用在异步函数中, 或者是耗时间的操作当中.

比如下面的操作, 如果正常进行调用的话, 三个人是不能同时进行购物的.

```go
package main

import (
	"fmt"
	"time"
)

func shopping(name string) {
	fmt.Println(name, "开始购物")
	time.Sleep(1 * time.Second)
	fmt.Println(name, "购物结束")
}

func main() {
	shopping("Kaede")
	shopping("Shimizu")
	shopping("Baize")
}
```

```txt
Kaede 开始购物
Kaede 购物结束
Shimizu 开始购物
Shimizu 购物结束
Baize 开始购物
Baize 购物结束
```

我们可能希望他们可以同时进行购物的操作, 这就需要使用到协程了.

#### 基础使用

这里需要使用一个特有的方法, 在前面加上一个 go 关键字就行.

```go
package main

import (
	"fmt"
	"time"
)

func shopping(name string) {
	fmt.Println(name, "开始购物")
	time.Sleep(1 * time.Second)
	fmt.Println(name, "购物结束")
}

func main() {
	go shopping("Kaede")
	go shopping("Shimizu")
	go shopping("Baize")
}
```

但是这样的话, 其实可能都不会输出, 因为主线程直接就结束了, 不会等待子线程. 所以需要进一步的进行改进.

我们肯定需要等待一下, 但是并不是使用 time 来等待, 这不好.

我们需要按照下面的方式来实现:

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func shopping(name string, wait *sync.WaitGroup) {
	fmt.Println(name, "开始购物")
	time.Sleep(1 * time.Second)
	fmt.Println(name, "购物结束")

	// 协程函数中, 需要告诉wait, 当前协程已经结束
	wait.Done()
}

func main() {
	// 首先, 需要定义一个容器
	var wait = sync.WaitGroup{}

	// 然后, 需要告诉他有多少个协程函数需要等待
	wait.Add(3)
	go shopping("Kaede", &wait)
	go shopping("Shimizu", &wait)
	go shopping("Baize", &wait)

	// 最后, 等待一下
	wait.Wait()
	fmt.Println("操作结束")
}
```

```txt
Baize 开始购物
Kaede 开始购物
Shimizu 开始购物
Shimizu 购物结束
Kaede 购物结束
Baize 购物结束
```

#### 协程存储东西

比如这里要买东西, 我们可能需要记录, 他们总共买了什么东西. 我们可以使用一个全局变量, 也可以使用接下来要讲的东西: channel.

### channel

简单说, 就是用来储存协程中的数据用的.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wait = sync.WaitGroup{}

	// 定义一个信道 比如钱
	// 不能是nil, 所以需要初始化, 即使用make方法
	// 它有长度, 如果不写, 长度就是0
	var moneyChan = make(chan int)

	wait.Add(1)
	go func() {
		// 这里使用一个信道赋值语句, 把number给信道存起来
		moneyChan <- 100
		wait.Done()
	}()

	// 我们需要在这里结束信道 并且是以再开一个新的协程的方式
	go func() {
		wait.Wait()
		defer close(moneyChan)
	}()

	// 需要在Wait前面从协程获取数据, 后面的话就会出现死锁问题了
	for {
		money, ok := <-moneyChan

		// 不ok 直接退出循环
		if !ok {
			// 不管怎么样, 最后还要记得关闭这个信道, 否则还是存在死锁问题
			// 可以在这里吗? 不行, 还是会死锁
			// close(moneyChan)
			break
		}
		fmt.Println("获取到的钱", money)
	}
}
```

总结一下顺序:

1. 创建 waitGroup
2. 创建信道
3. 执行各种协程
4. 开一个新的协程, 等待并且关闭信道
5. 从信道获取各种数据

---

另外下面的 for 循环还可以简写:

```go
for money := range moneyChan {
	fmt.Println(money)
}
```

### select

如果一个协程往多个 channel 发送了多个数据呢? 怎么接收呢?

这里需要使用 select, 并且配合 for 循环来实现, 具体看代码吧, 比较绕.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wait = sync.WaitGroup{}

	var moneyChan1 = make(chan int)
	var moneyChan2 = make(chan int)

	// 需要创建一个额外的信道, 用来判断是否关闭
	var doneChan = make(chan struct{})

	wait.Add(1)
	go func() {
		moneyChan1 <- 100
		moneyChan2 <- 60
		wait.Done()
	}()

	// 重点, 关闭必须放在前面, 否则报错
	go func() {
		defer close(moneyChan1)
		defer close(moneyChan2)
		defer close(doneChan)
		wait.Wait()
	}()

	// 这个时候不能使用for循环了, 不然会直接死锁
	// 需要使用select 并且嵌套一个for循环
	// 可以创建一个变量 判断是否退出循环
	var ifExitFor = false
	for {
		if ifExitFor {
			break
		}
		select {
		case money := <-moneyChan1:
			fmt.Println("1", money)
		case money := <-moneyChan2:
			fmt.Println("2", money)
		case <-doneChan:
			ifExitFor = true
			break
		}
	}
}
```

### 超时处理

有的时候, 我们希望一个协程最多就执行 xx 秒, 超出去了就不管了, 则可以这么写:

```go
package main

import (
	"fmt"
	"time"
)

var done = make(chan struct{})

func event() {
	fmt.Println("开始")
	time.Sleep(2 * time.Second)
	fmt.Println("结束")
	close(done)
}

func main() {
	go event()

	select {
	case <-done:
		fmt.Println("协程执行完毕")
	case <-time.After(3 * time.Second):
		fmt.Println("超时了")
		return
	}
}
```

这里的超时事件如果是 1 的话, 就会执行下面的超时了, 不会执行上面的执行完毕.
