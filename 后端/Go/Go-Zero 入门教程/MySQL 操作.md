## Go-Zero 原生操作 MySQL

### 生成 Go 代码

在 Go-zero 中, 只要有一个建表的语句, 就可以自动的生成一个增删改查的代码.

一般来说, 创建一个 `model`​ 文件夹, 里面可以有 `user.sql`.

```sql
CREATE TABLE user
(
    id bigint AUTO_INCREMENT,
    username varchar(36) NOT NULL,
    password varchar(64) default '',
    UNIQUE name_index (username),
    PRIMARY KEY (id)
) ENGINE = InnoDB COLLATE utf8mb4_general_ci;
```

则可以直接使用 goctl 生成 go 代码:

```bash
goctl model mysql ddl --src user.sql --dir .
```

![image](../../../_attachments/image-20260211102422-q4uyy0s.png)

这样就直接生成了数据库的增删改查方法了, 这里的 gen 就是自动生成的方法.

---

当然, 还要手动执行一下这些 sql 来建表, 这里直接创建在一个数据库里面了:

![image](../../../_attachments/image-20260211102853-c28tul5.png)

### 使用 Go 代码

首先需要在 config 里面写上配置, 告诉它有这样的数据库:

```go
// Code scaffolded by goctl. Safe to edit.
// goctl 1.9.2

package config

import "github.com/zeromicro/go-zero/rest"

type Config struct {
	rest.RestConf
	Auth struct {
		AccessSecret string
		AccessExpire int64
	}
	Mysql struct {
		DataSource string
	}
}
```

另外还要在配置文件里面写上链接字符串

```yaml
Name: Users
Host: 0.0.0.0
Port: 8888
Auth:
  # 这里填的叫做密钥的盐值, 可以防止暴力破解
  AccessSecret: "u82b/axce+azae"
  # 过期时间, 单位秒
  AccessExpire: 3600
Mysql:
  DataSource: root:root@tcp(127.0.0.1:3306)/mydb?charset=utf8mb4&parseTime=True
```

还要配置一下 context:

```go
// Code scaffolded by goctl. Safe to edit.
// goctl 1.9.2

package svc

import (
	"go-zero-study/api_study/user/api_v3/internal/config"
	"go-zero-study/model"

	"github.com/zeromicro/go-zero/core/stores/sqlx"
)

type ServiceContext struct {
	Config    config.Config
	UserModel model.UserModel
}

func NewServiceContext(c config.Config) *ServiceContext {
	return &ServiceContext{
		Config:    c,
		UserModel: model.NewUserModel(sqlx.NewSqlConn("mysql", c.Mysql.DataSource)),
	}
}
```

然后就可以调用数据库了, 这里的增删改查都可以使用.

![image](../../../_attachments/image-20260211104057-tvnvvca.png)

> [!tip]
> 这样做不是很方便, 还是太麻烦了, 不如试试 gorm

## 结合 Gorm 操作数据库

### 具体步骤

上面其实本质上还是原生 SQL, 并不方便, 我们结合 Gorm 会更加的高效一些.

当然, 还是需要安装一下依赖的.

```bash
go get gorm.io/gorm
```

这里可以新建一个 go 文件, 用来写它的架构:

```go
package models

import "gorm.io/gorm"

type UserModel struct {
	gorm.Model
	Username string `gorm:"size:32" json:"username"`
	Password string `gorm:"size:64" json:"password"`
}
```

随后, 需要新建一个文件, 用来连接 gorm. (没有依赖需要安装)

```go
package init_gorm

import (
	"fmt"

	"gorm.io/driver/mysql"
	"gorm.io/gorm"
)

func InitGorm(MySqlDataSource string) *gorm.DB {
	db, err := gorm.Open(mysql.Open(MySqlDataSource), &gorm.Config{})
	if err != nil {
		panic("连接数据库失败: " + err.Error())
	} else {
		fmt.Println("连接数据库成功")
	}
	return db
}
```

随后, 在 svc 里面就可以改一下了:

```go
type ServiceContext struct {
	Config config.Config
	// 这里不再需要原生 sqlx 的 Model，而是直接存放 Gorm 的 DB 对象
	DB *gorm.DB
}

func NewServiceContext(c config.Config) *ServiceContext {
	// 初始化 Gorm 连接
	db := init_gorm.InitGorm(c.Mysql.DataSource)

	// 可以在这里进行自动迁移，自动创建表结构
	// 这一步会根据你的 UserModel 自动生成或更新数据库表
	err := db.AutoMigrate(&models.UserModel{})
	if err != nil {
		panic("数据库自动迁移失败: " + err.Error())
	}

	return &ServiceContext{
		Config: c,
		DB: db,
	}
}
```

剩下的就是直接在 logic 代码中使用了.

```go
func (l *RegisterLogic) Register(req *types.RegisterReq) (resp *types.RegisterResp, err error) {
	user := models.UserModel{
		Username: req.Username,
		Password: req.Password,
	}

	result := l.svcCtx.DB.Create(&user)

	if result.Error != nil {
		return nil, result.Error
	}

	return &types.RegisterResp{
		Msg: "注册成功",
	}, nil
}
```

比如这样的注册代码.

### 总体流程

1. 定义 Model: 需要编写带 `gorm` tag 的结构体
2. 封装 Init: 编写连接 MySQL 并返回 `*gorm.DB` 的工具函数
3. 注入 SVC: 在 svc 里面调用初始化, 并且挂载.
4. 在Logic层通过 `l.svcCtx.DB` 进行 CRUD操作.
