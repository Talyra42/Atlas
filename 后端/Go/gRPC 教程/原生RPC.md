## 到底什么是RPC

就是, 我们希望可以像调用函数一样, 调用另外一个服务器上的函数, 方法.

这就是RPC

## 原生实现

我们可以直接使用最简单的代码来实现一个RPC的效果, 服务端提供方法, 客户端调用这个远程的方法.

服务端代码:

```go
package main

import (
	"fmt"
	"net"
	"net/http"
	"net/rpc"
)

type Server struct {
}

type Req struct {
	Num1 int
	Num2 int
}

type Res struct {
	Num int
}

func (s Server) Add(req Req, res *Res) error {
	res.Num = req.Num1 + req.Num2
	return nil
}

func main() {
	// 注册grpc服务
	rpc.Register(new(Server))

	// 绑定http
	rpc.HandleHTTP()
	listen, err := net.Listen("tcp", ":8080")
	if err != nil {
		fmt.Println(err)
		return
	}

	http.Serve(listen, nil)
}
```

客户端代码:

```go
package main

import (
	"fmt"
	"net/rpc"
)

type Req struct {
	Num1 int
	Num2 int
}

type Res struct {
	Num int
}

func main() {
	req := Req{1, 2}
	client, err := rpc.DialHTTP("tcp", ":8080")
	if err != nil {
		fmt.Println(err)
		return
	}

	var res Res
	client.Call("Server.Add", req, &res)
	fmt.Println(res)
}
```

先把服务端跑起来, 然后再跑一下客户端, 发送请求, 控制台输出:

```txt
{3}
```

可以看到, 成功的进行了通信, 并且得到了 Res 为 3.

---

当然, 问题显而易见:

1. 编写相对复杂, 需要自己去关注实现过程
2. 没有代码提示, 容易出现拼写错误
