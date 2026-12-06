还是需要注意一下, RPC 是内部使用的, 对外还是使用 API 接口会好一些.

不过服务之间的通信还是通过 RPC 进行通信.

我们这里以一个用户中心来学习, 大概分为四个阶段:

1. 定义并且生成 RPC 服务
2. 结合 Gorm 操作数据库
3. 服务分组与代码组织
4. 创建 API 服务并且调用 RPC

## 定义并生成 RPC 服务

这里创建一个 `mall/user/rpc`​ 目录, 里面写一个 `user.proto` 文件进行编写:

```protobuf
syntax = "proto3";

package user;

option go_package = "./user";

// 定义请求体
message GetUserReq {
  int64 id = 1;
}

// 定义响应体
message GetUserResp {
  int64 id = 1;
  string name = 2;
  string gender = 3;
}

// 定义服务
service User {
  rpc GetUser (GetUserReq) returns (GetUserResp);
}
```

然后生成代码:

```bash
goctl rpc protoc .\user.proto --go_out=. --go-grpc_out=. --zrpc_out=.
```

这样就生成了一些代码了:

- `etc/user.yaml`: 配置文件。
- `internal/config`: 配置加载逻辑。
- `internal/svc`​: ​**服务上下文（ServiceContext）** ，非常重要，用于依赖注入。
- `internal/logic`​: ​**写业务逻辑的地方**。
- `internal/server`: 对外暴露的 Server 端代码。
- `user/user.pb.go`: GRPC 底层代码。

## 结合 Gorm 连接数据库

我们在 `internal`​ 文件夹中, 创建一个 `model`​ 文件夹, 并且创建 `user_model.go`.

```go
package model

import "gorm.io/gorm"

type User struct {
	gorm.Model
	Name   string
	Gender string
}

/*
TableName 自定义一个表名
*/
func (User) TableName() string {
	return "users"
}
```

同时也需要修改一下配置文件 `etc/user.yaml`:

```yaml
Name: user.rpc
ListenOn: 0.0.0.0:8080
Etcd:
  Hosts:
    - 127.0.0.1:2379
  Key: user.rpc
Mysql:
  DataSource: root:root@tcp(127.0.0.1:3306)/mall_user?charset=utf8mb4&parseTime=true&loc=Local
```

再修改一下 `internal/config/config.go`, 让代码可以读取到上面的配置.

```go
package config

import "github.com/zeromicro/go-zero/zrpc"

type Config struct {
	zrpc.RpcServerConf

	// 对应Yarm文件的MySQL字段
	Mysql struct {
		DataSource string
	}
}
```

最后, 在 `internal/svc/servicecontext.go` 中初始化 Gorm, 并且传递给 Logic 使用.

```go
package svc

import (
	"go-zero-study/mall/user/rpc/internal/config"
	"go-zero-study/mall/user/rpc/internal/model"
	"log"

	"gorm.io/driver/mysql"
	"gorm.io/gorm"
)

type ServiceContext struct {
	Config config.Config
	DB     *gorm.DB // 添加一个DB实例
}

func NewServiceContext(c config.Config) *ServiceContext {
	// 初始化Gorm
	db, err := gorm.Open(mysql.Open(c.Mysql.DataSource), &gorm.Config{})
	if err != nil {
		log.Fatalln(err)
	}

	// 自动迁移表结构
	err = db.AutoMigrate(&model.User{})
	if err != nil {
		return nil
	}

	return &ServiceContext{
		Config: c,
		DB:     db, // 记得返回
	}
}
```

---

现在就已经可以开始编写业务逻辑了. 这里编写 `internal/logic/getuserlogic.go`:

```go
package logic

import (
	"context"
	"go-zero-study/mall/user/rpc/internal/model"

	"go-zero-study/mall/user/rpc/internal/svc"
	"go-zero-study/mall/user/rpc/user"

	"github.com/zeromicro/go-zero/core/logx"
)

type GetUserLogic struct {
	ctx    context.Context
	svcCtx *svc.ServiceContext
	logx.Logger
}

func NewGetUserLogic(ctx context.Context, svcCtx *svc.ServiceContext) *GetUserLogic {
	return &GetUserLogic{
		ctx:    ctx,
		svcCtx: svcCtx,
		Logger: logx.WithContext(ctx),
	}
}

func (l *GetUserLogic) GetUser(in *user.GetUserReq) (*user.GetUserResp, error) {
	// 定义一个接收数据库结果的变量
	var u model.User

	// 查询数据库
	res := l.svcCtx.DB.First(&u, in.Id)
	if res.Error != nil {
		return nil, res.Error
	}

	// 返回RPC响应
	return &user.GetUserResp{
		Id:     int64(u.ID),
		Name:   u.Name,
		Gender: u.Gender,
	}, nil
}
```

## 服务分组

一个大型项目中, 一个 RPC 服务可能包括十几个方法, 不分组的话, logic 文件夹下面会有十几个文件, 非常不好.

所以我们需要分组, 一般来说, 我们按照逻辑文件夹分组. 这里修改 proto 文件:

```protobuf
syntax = "proto3";

package user;

option go_package = "./user";

message GetUserReq {
  int64 id = 1;
}

message GetUserResp {
  int64 id = 1;
  string name = 2;
  string gender = 3;
}

// 假设还有别的方法
message GetPointsReq {int64 user_id = 1;}
message GetPointsResp {int64 balance = 1;}

service User {
  rpc GetUser (GetUserReq) returns (GetUserResp);

  // 新增方法
  rpc GetPoints (GetPointsReq) returns (GetPointsResp);
}
```

这里就可以分组了.

## 结合 API

直接在 user 中, 创建一个 api 目录, 其中创建一个 `user.api`:

```protobuf
type (
    UserInfoReq {
        Id int64 `path:"id"`
    }
    UserInfoResp {
        Id int64 `json:"id"`
        Name string `json:"name"`
    }
)

service user-api {
    @handler GetUser
    get /users/:id (UserInfoReq) returns (UserInfoResp)
}
```

同理, 生成一下 API 代码:

```bash
goctl api go -api .\user.api -dir .
```

---

接下来, 我们需要告诉 API 服务, RPC 服务在哪里.

所以需要修改 `etc/user-api.yaml`:

```yaml
Name: user-api
Host: 0.0.0.0
Port: 8888

# 增加配置
UserRpc:
  Etcd:
    Hosts:
      - 127.0.0.1:2379
    Key: user.rpc
```

然后修改 `internal/config/config.go`:

```go
// Code scaffolded by goctl. Safe to edit.
// goctl 1.9.2

package config

import (
	"github.com/zeromicro/go-zero/rest"
	"github.com/zeromicro/go-zero/zrpc"
)

type Config struct {
	rest.RestConf
	UserRpc zrpc.RpcClientConf // 增加这个
}
```

随后, 在 `internal/svc/servicecontext.go` 中, 初始化 RPC 客户端.

```go
// Code scaffolded by goctl. Safe to edit.
// goctl 1.9.2

package svc

import (
	"go-zero-study/mall/user/api/internal/config"
	"go-zero-study/mall/user/rpc/userclient"

	"github.com/zeromicro/go-zero/zrpc"
)

type ServiceContext struct {
	Config  config.Config
	UserRpc userclient.User // 定义RPC客户端接口
}

func NewServiceContext(c config.Config) *ServiceContext {
	return &ServiceContext{
		Config: c,
		// 初始化客户端
		UserRpc: userclient.NewUser(zrpc.MustNewClient(c.UserRpc)),
	}
}
```

> [!warning]
> 一定注意, 这里引入的是 client 的 user, 不然可能找不到方法的.

接下来, 就是在逻辑中调用RPC了, `internal/logic/getuserlogic.go`:

```go
func (l *GetUserLogic) GetUser(req *types.UserInfoReq) (resp *types.UserInfoResp, err error) {
	// 调用RPC
	rpcResp, err := l.svcCtx.UserRpc.GetUser(l.ctx, &user.GetUserReq{Id: req.Id})
	if err != nil {
		return nil, err
	}

	// 转换格式, 返回给前端
	return &types.UserInfoResp{
		Id:   rpcResp.Id,
		Name: rpcResp.Name,
	}, nil
}
```

## 运行服务

现在就可以启动服务了, 当前记得看一下数据库 `mall_user` 是否存在, 不存在需要创建一下数据库.

```bash
# 启动 RPC 服务
cd mall/user/rpc
go run user.go

# 启动 API 服务
cd mall/user/api
go run user.go
```

随后可以尝试访问一下:

![image](../../../_attachments/image-20260211130745-30eqnpb.png)

报错了, 正常, 因为确实没有这个数据. 我们尝试添加一条数据:

```sql
insert into mall_user.users (id, name, created_at, updated_at)
values (1, 'Kaede', NOW(), NOW())
```

这个时候再访问:

![image](../../../_attachments/image-20260211130936-6fxif9i.png)

成功拿到数据了!
