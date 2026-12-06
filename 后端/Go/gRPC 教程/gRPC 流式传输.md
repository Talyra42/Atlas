gRPC的流式传输, 允许在同一个TCP连接上, 持续不断的发送多个数据包.

可以理解为建立了一条水管, 数据包可以不断地进行发送, 而不是每次都调用一次接口.

---

gRPC流主要分为了三种模式:

1. 服务端流: 客户端发送一个请求, 服务端返回数据流 (多个响应)
2. 客户端流: 客户端发送数据流, 发送完毕后, 服务端返回一个响应.
3. 双向流: 客户端和服务端都可以随时独立的发送数据流.

## 定义proto文件

最主要的是需要使用stream关键字.

```protobuf
syntax = "proto3";

package proto;
option go_package = "/proto";

import "common.proto";

service StreamService {
  // 服务端流 请求为普通对象, 返回值加stream
  rpc ServerSideStream(Request) returns (stream Response){};

  // 客户端流 请求加stream, 返回值为普通对象
  rpc ClientSideStream(stream Request) returns (Response){};

  // 双向流
  rpc BidirectionalStream(stream Request) returns (stream Response){};
}
```

## 实现服务端

服务端中, 流对象通常作为参数进行传入.

```go
package main

import (
	"fmt"
	pb "grpc_study/service_proto/proto"
	"io"
	"log"
	"net"
	"strconv"
	"time"

	"google.golang.org/grpc"
)

type Server struct {
	pb.UnimplementedStreamServiceServer
}

// 实现服务端流 接受一个请求, 循环发送多个响应
func (s *Server) ServerSideStream(req *pb.Request, stream pb.StreamService_ServerSideStreamServer) error {
	fmt.Println("收到请求", req)
	for i := 0; i < 5; i++ {
		// 模拟耗时操作
		resp := &pb.Response{Name: "Good Job " + strconv.Itoa(i)}
		err := stream.Send(resp)
		if err != nil {
			return err
		}

		time.Sleep(time.Second)
	}

	return nil
}

// 实现客户端流：循环接收请求，最后发送一个响应
func (s *Server) ClientSideStream(stream pb.StreamService_ClientSideStreamServer) error {
	for {
		// 使用 Recv 方法接收数据
		req, err := stream.Recv()
		if err == io.EOF {
			// 客户端发送完毕，发送最终响应并关闭
			return stream.SendAndClose(&pb.Response{Name: "所有数据接收完毕"})
		}
		if err != nil {
			return err
		}
		log.Printf("收到流数据: %v", req)
	}
}

// 实现双向流：一边收一边发，或者独立收发
func (s *Server) BidirectionalStream(stream pb.StreamService_BidirectionalStreamServer) error {
	for {
		req, err := stream.Recv()
		if err == io.EOF {
			return nil
		}
		if err != nil {
			return err
		}

		log.Printf("双向流收到: %v", req)

		// 收到一条，立马回一条（也可以攒着回，或者异步回）
		if err := stream.Send(&pb.Response{Name: "回复: " + req.Name}); err != nil {
			return err
		}
	}
}

func main() {
	lis, _ := net.Listen("tcp", ":50051")
	s := grpc.NewServer()
	pb.RegisterStreamServiceServer(s, &Server{})
	err := s.Serve(lis)
	if err != nil {
		return
	}
}
```

## 实现客户端

客户端需要处理Send和Recv

```go
package main

import (
	"context"
	"fmt"
	"io"
	"log"
	"time"

	pb "grpc_study/service_proto/proto"

	"google.golang.org/grpc"
)

func main() {
	conn, _ := grpc.Dial(":50051", grpc.WithInsecure())
	defer conn.Close()
	client := pb.NewStreamServiceClient(conn)

	// --- 调用服务端流 ---
	fmt.Println("开始服务端流...")
	serverStream, _ := client.ServerSideStream(context.Background(), &pb.Request{Name: "开始订阅"})
	for {
		resp, err := serverStream.Recv()
		if err == io.EOF {
			break // 流结束
		}
		log.Printf("收到服务端推送: %s", resp.Name)
	}

	// --- 调用客户端流 ---
	fmt.Println("开始客户端流...")
	clientStream, _ := client.ClientSideStream(context.Background())
	for i := 0; i < 3; i++ {
		clientStream.Send(&pb.Request{Name: fmt.Sprintf("数据包 %d", i)})
		time.Sleep(time.Millisecond * 500)
	}
	// 发送完毕，获取服务端最终响应
	resp, _ := clientStream.CloseAndRecv()
	log.Printf("服务端最终响应: %s", resp.Name)

	// --- 调用双向流 ---
	fmt.Println("开始双向流...")
	bidiStream, _ := client.BidirectionalStream(context.Background())
	waitc := make(chan struct{})

	// 开启一个协程专门负责接收
	go func() {
		for {
			resp, err := bidiStream.Recv()
			if err == io.EOF {
				close(waitc)
				return
			}
			log.Printf("收到双向回复: %s", resp.Name)
		}
	}()

	// 主线程负责发送
	for i := 0; i < 3; i++ {
		bidiStream.Send(&pb.Request{Name: fmt.Sprintf("Ping %d", i)})
		time.Sleep(time.Second)
	}
	bidiStream.CloseSend() // 告诉服务端我发完了
	<-waitc
}
```

现在运行, 就可以直接看到输出的效果了.

![2602101620](../../../_attachments/2602101620-20260210162020-7jjyxdu.gif)

## 使用场景

1. 大数据传输.
   1. 用户需要上传一个2GB大小的文件
   2. 使用客户端流, 使用传统的HTTP POST会一次性加载整个文件, 或者前端自行切片. gRPC允许读取文件的一小部分, 发送, 再读取下一个部分, 减小内存压力
2. 实时消息推送
   1. 股票行情, 即时比分, 配置中心更新配置
   2. 使用服务端流, 服务端一旦有了新的数据就推送过去, 不需要客户端轮询, 延迟极低.
3. 长连接对话
   1. AI语言助手
   2. 双向流. 用户说话的时候, 服务器同时进行语言识别并且返回文字结果, 两者并行.
4. 日志收集
   1. 微服务节点向日志中心汇报日志
   2. 客户端流. 节点产生数据就往服务端发送, 减少了建立TCP的开销, 还能保证日志的顺序性.
