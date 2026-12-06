## 为什么要多 Proto

当我们的项目大了的时候, 可能会有很多很多的服务, 很多很多的方法.

这种情况下, 其实最好的就是每个服务一个 proto 文件, 这样管理起来会非常的方便.

公共的方法会进行一个抽象, 抽象在一个单独的 `common.proto` 里面.

> 不过这方面的资料很少, 需要问问 AI 或者多找一找.

## 怎么写多 Proto

一般来说, 我们会把 proto 文件放在一个 `service_proto` 文件夹里面.

然后文件名就是我们需要的东西 +proto, 比如: `video.proto`​, 另外如果需要存一些通用的东西, 我们会放在 `common.proto` 里面.

另外, 这里的 package 要是一样的, 这样才可以实现复用的效果.

```protobuf
syntax = "proto3";

// 这里定义的包和下面的option最好是对应的
package proto;
option go_package = "/proto";
```

然后这个头部分, 每个 proto 文件都必须有, 并且是一样的, 不然最后的文件是不一样的.

## 抽象通用Message

我们可以把通用的东西直接抽象在 `common.proto` 文件中.

```protobuf
syntax = "proto3";

// 这里定义的包和下面的option最好是对应的
package proto;
option go_package = "/proto";

// 通用的message
message Request {
  string name = 1;
}

message Response {
  string name = 1;
}
```

## 使用通用的Message

比如在 `video.proto` 里面, 可以通过 import 引入, 然后使用.

```protobuf
syntax = "proto3";

// 这里定义的包和下面的option最好是对应的
package proto;
option go_package = "/proto";

// 引入 如果报错需要点一下
import "common.proto";

service VideoService {
  rpc Look(Request) returns (Response){}
}
```

> [!warning]
> 报错了没关系, 点一下, 看一下添加到插件的路径就好.

另外一个Order也是一样的:

```protobuf
// order.proto
syntax = "proto3";

// 这里定义的包和下面的option最好是对应的
package proto;
option go_package = "/proto";

// 引入 如果报错需要点一下
import "common.proto";

service OrderService {
  rpc Buy(Request) returns (Response){}
}
```

## 生成 Go 文件

这里的构建命令要改一下: (这个构建脚本直接放在 service_proto 文件夹里面, 所以目录使用 `.` 就好)

```bash
protoc -I . --go_out=plugins=grpc:. .\order.proto
protoc -I . --go_out=plugins=grpc:. .\video.proto
protoc -I . --go_out=plugins=grpc:. .\common.proto
```

这里还是挺麻烦的, 需要一个一个生成. (虽然可以写脚本就是了)

生成结束, 就会得到这样的文件了:

![image](../../../_attachments/image-20260210140533-rtbm386.png)

然后就可以正常的进行后续的编写了.

## 编写服务端

几乎一摸一样, 就是变了一下包.

```go
package main

import (
	"context"
	"fmt"
	"grpc_study/service_proto/proto"
	"net"

	"google.golang.org/grpc"
)

type VideoServer struct {
}

func (VideoServer) Look(ctx context.Context, req *proto.Request) (res *proto.Response, err error) {
	fmt.Println("Video Server!", req)
	return &proto.Response{Name: "Good From Video"}, nil
}

type OrderServer struct {
}

func (OrderServer) Buy(ctx context.Context, req *proto.Request) (res *proto.Response, err error) {
	fmt.Println("Order Server!", req)
	return &proto.Response{
		Name: "Good From Server",
	}, nil
}

func main() {
	listen, err := net.Listen("tcp", ":8080")
	if err != nil {
		fmt.Println(err)
		return
	}

	s := grpc.NewServer()
	proto.RegisterVideoServiceServer(s, &VideoServer{})
	proto.RegisterOrderServiceServer(s, &OrderServer{})

	fmt.Println("服务已启动")
	err = s.Serve(listen)
}
```

## 编写客户端

也基本一摸一样, 就是包不一样了而已.

```go
package main

import (
	"context"
	"fmt"
	"grpc_study/service_proto/proto"
	"log"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
)

func main() {
	addr := ":8080"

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
	videoClient := proto.NewVideoServiceClient(conn)
	orderClient := proto.NewOrderServiceClient(conn)

	// 调用方法
	response, err := videoClient.Look(context.Background(), &proto.Request{Name: "Hello World!"})
	if err != nil {
		return
	}
	fmt.Println(response.Name)
	response, err = orderClient.Buy(context.Background(), &proto.Request{Name: "Good Job"})
	if err != nil {
		return
	}
	fmt.Println(response.Name)
}
```

现在访问, 就会看到输出了.

![image](../../../_attachments/image-20260210142805-6rl72g1.png)
