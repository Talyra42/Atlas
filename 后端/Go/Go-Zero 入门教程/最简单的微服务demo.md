## 需求

这里做一个简单的 demo, 需求就是实现两个微服务, 用户的微服务以及视频微服务.

视频微服务需要提供一个 http 接口, 用户查询一个视频的信息, 并且把关联用户 id 的用户名也查出来.

用户微服务提供一个方法, 根据用户 id 查询用户信息.

## 用户微服务

### 初始化

删除之前创建的目录, 手动创建一个 user 目录, 并且在里面创建 rpc 目录, 其中有一个 `user.proto` 文件.

```protobuf
syntax = "proto3";

package user;

option go_package = "./user";

message IdRequest {
  string id = 1;
}

message UserResponse {
  // 用户ID
  string id = 1;
  // 用户名称
  string name = 2;
  // 用户性别
  string gender = 3;
}

service User {
  rpc getUser(IdRequest) returns(UserResponse){};
}
```

随后使用命令进行转化, 转化为 go 文件. (下面的命令是在这个 proto 文件所在的路径执行的, 注意目录)

```bash
goctl rpc protoc .\user.proto --go_out=types --go-grpc_out=types --zrpc_out=.
```

这个时候, 就可以看到自动创建好的一堆文件了.

![image](../../../_attachments/image-20260210182441-s9ehy47.png)

### 编写逻辑代码

我们这里直接专注于逻辑就好, 就是 `internal/logic` 下面的文件, 直接完善 TODO 的代码.

```go
func (l *GetUserLogic) GetUser(in *user.IdRequest) (*user.UserResponse, error) {
	return &user.UserResponse{
		Id:     "101",
		Name:   "Kaede Shimizu",
		Gender: "M",
	}, nil
}
```

这里可以看一下 etc 目录中的文件:

![image](../../../_attachments/image-20260210182821-17g4ghd.png)

这里的东西都是配置好的, 端口啥的都已经配置好了, 方便使用.

### 使用 APIFox 进行调用

接下来, 直接运行 `go run .\user.go`, 服务就可以跑起来了. (前提是已经启动了 etcd, 否则是没有反应还会报错的)

可以尝试通过 API 工具来调用这个 rpc 接口.

![image](../../../_attachments/image-20260210183139-r8dwu85.png)

简单注意一下, 创建项目的时候, 需要选择 gRPC, 随后还需要选择 proto 文件, 然后就导入成功了.

具体调用方法见下图, 一定记得完善一下 IP.

![image](../../../_attachments/image-20260210183440-7815rae.png)

至此, 我们的 rpc 接口就写好啦.

## 视频微服务

### 初始化

创建一个 video 目录, 然后这个是 API 服务, 所以创建的是 `.api` 文件.

![image](../../../_attachments/image-20260210183651-dk42x4x.png)

随后, 内容按照如下格式写:

```protobuf
// 注意, type后面用的是小括号, 下面才是花括号
type (
    VideoReq {
        Id string `path:"id"`
    }

    VideoRes {
        Id string `json:"id"`
        Name string `json:"name"`
    }
)

service video {
    @handler getVideo
    get /api/videos/:id (VideoReq) returns (VideoRes)
}
```

语法后面再说, 先做一个简单的 demo 出来. 这里还是需要转换一下 (还是在同级目录执行)

```bash
goctl api go -api .\video.api -dir .
```

这样就可以得到 API 的文件了:

![image](../../../_attachments/image-20260210184148-0mh7zp1.png)

### 编写逻辑代码

首先, 我们需要访问 rpc 的内容, 所以需要先引入一下. 这里我们在 config 文件夹中的文件进行配置:

![image](../../../_attachments/image-20260210184441-omrd0i4.png)

接下来, 还需要完善一下服务的依赖, 在 svc 文件夹中的文件配置.

![image](../../../_attachments/image-20260210184727-q9acrof.png)

当然还不够, 我们还需要告诉它, 我们的 rpc 地址是什么, 这里修改上层的 etc 文件夹的内容:

![image](../../../_attachments/image-20260210185558-z1wyfct.png)

这样就引入结束了, 还是在 logic 文件夹里面, 直接完善 TODO 的代码片段.

```go
func (l *GetVideoLogic) GetVideo(req *types.VideoReq) (resp *types.VideoRes, err error) {
	// 这里可以直接通过l来访问了
	_user, err := l.svcCtx.UserRpc.GetUser(l.ctx, &user.IdRequest{
		Id: "1",
	})
	if err != nil {
		return nil, err
	}
	return &types.VideoRes{
		Id:   req.Id,
		Name: _user.Name,
	}, nil
}
```

至此, 这个 API 就可以跑起来了.

可以直接 `go run video.go` 来启动接口, 并且在 APIFox 进行调用. 请求的路径在这里:

![image](../../../_attachments/image-20260210185651-3doiwwp.png)

访问后, 成功获取了数据.

![image](../../../_attachments/image-20260210185758-yz6vjkw.png)

## 知识回顾

我们做了些什么呢?

1. 编写 rpc 服务的 proto 文件
2. 生成代码
3. 添加自己的逻辑
4. 编写 api 服务的 api 文件
5. 生成代码
6. 完善依赖, 配置
7. 添加自己的逻辑

这就是 go-zero 的好处了, 可以让我们更加专注于逻辑的实现.
