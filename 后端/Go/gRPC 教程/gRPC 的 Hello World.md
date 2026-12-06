## 编写 protobuf 文件

首先, 我们需要创建一个 proto 文件, 在里面写入这些内容 (暂时不需要理解怎么写, 先走通流程)

```protobuf
syntax = "proto3"; // 指定版本
package grpc_proto; // 默认包名

// GoLang包名 最后编译出来的文件夹是什么
option go_package = "/hello_grpc";

// 定义rpc服务
service HelloService {
  rpc SayHello (HelloReq) returns (HelloRes){}
}

// 入参
message HelloReq {
  string name = 1;
  string message = 2;
}

// 出参
message HelloRes {
  string name = 1;
  string message = 2;
}
```

接下来需要生成对应的Go代码, 这里需要在控制台里面执行. 进入有这个 `hello.proto` 文件的目录, 然后执行:

```bash
#      输入当前目录                 生成在当前目录下, 基于什么文件
protoc -I . --go_out=plugins=grpc:. .\hello.proto
```

执行成功后, 就会输出一个文件了:

![image](../../../_attachments/image-20260210111904-25b2hmv.png)

这里的名字就是上面定义的包名.

> 为了方便, 我们可以直接写一个脚本来运行这个命令, 比如创建一个bat脚本.

## 编写服务端

大概分为四个步骤:

1. 编写一个结构体, 名字不重要
2. 需要实现protobuf中所有的方法
3. 监听端口
4. 注册服务

可以理解为proto就是定义了一个接口而已.

```go
package main

import (
	"context"
	"fmt"
	"grpc_study/grpc_proto/hello_grpc"
	"net"

	"google.golang.org/grpc"
	"google.golang.org/grpc/grpclog"
)

// 定义结构体 名称不重要
type HelloService struct {
}

// 实现对应的方法
func (HelloService) SayHello(ctx context.Context, req *hello_grpc.HelloReq) (res *hello_grpc.HelloRes, err error) {
	fmt.Println(req)
	return &hello_grpc.HelloRes{
		Name:    "Kaede",
		Message: "OK",
	}, nil
}

func main() {
	// 监听端口 使用net包就可以了
	listen, err := net.Listen("tcp", ":8080")
	if err != nil {
		// 错误信息可以使用grpc输出
		grpclog.Fatalln("监听端口失败", err)
		return
	}

	// 创建grpc服务器实例
	s := grpc.NewServer()

	// 实例化上面的对象
	server := HelloService{}

	// 把Server注册为一个grpc的服务
	hello_grpc.RegisterHelloServiceServer(s, &server)

	// 运行整个服务 开始处理客户端的请求
	fmt.Println("grpc running on localhost:8080")
	err = s.Serve(listen)
}
```

生成的文件不需要关心, 我们只需要专注于实现对应的接口就好.

> [!note]
> 这里用浏览器访问是没用的, 因为协议是不一样的.

## 编写客户端

客户端现在非常的简单了, 就两个步骤:

1. 建立连接
2. 调用方法

```go
package main

import (
	"context"
	"fmt"
	"grpc_study/grpc_proto/hello_grpc"
	"log"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
)

func main() {
	addr := ":8080"

	// 使用grpc的NewClient建立连接
	conn, err := grpc.NewClient(addr, grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		log.Fatalln("连接失败", err)
	}
	defer func(conn *grpc.ClientConn) {
		err := conn.Close()
		if err != nil {
			log.Fatalln("关闭失败")
		}
	}(conn)

	// 初始化客户端
	client := hello_grpc.NewHelloServiceClient(conn)
	result, err := client.SayHello(context.Background(), &hello_grpc.HelloReq{
		Name:    "你好",
		Message: "ok",
	})

	fmt.Println(result, err)
}
```

运行后, 可以看到日志输出:

![image](../../../_attachments/image-20260210113633-m7m9zb6.png)

这样调用方法, 就像调用自己的函数一样了, 可以直接获得完整的代码提示.
