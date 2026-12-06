## 命令行连接

```bash
# 完整命令
redis-cli -h 127.0.0.1 -p 6379 -a password

# 简写
redis-cli

# 认证, redis可以进去, 但是操作需要密码
auth password
```

这里的密码得看配置文件, 对于phpStudy, 需要在配置设置, 然后这里的密码不对如下:

```txt
PS C:\Users\Kaede> redis-cli -a password
127.0.0.1:6379> get name
(error) NOAUTH Authentication required.
127.0.0.1:6379> get name
PS C:\Users\Kaede> redis-cli -a 123456
127.0.0.1:6379> get name
(nil)
```

## 可视化工具连接

这里我使用DataGrip了, 直接连接就好.

![image](../../../_attachments/image-20260209080650-v42tn4s.png)

Redis是没有用户名的, 所以填写的时候用户名可以不填, 直接写密码然后连接即可.

## 代码连接

这里使用 Go 来进行连接, 需要使用一个 `go-redis` 库来进行连接.

首先安装一下驱动:

```bash
go get github.com/go-redis/redis
```

然后代码:

```go
package main

import (
	"fmt"
	"time"

	"github.com/go-redis/redis"
)

func main() {
	client := redis.NewClient(&redis.Options{
		Addr:        "127.0.0.1:6379", // 使用IP:端口连接
		Password:    "123456",         // 密码
		DB:          0,                // Redis有16个数据库, 默认就是0
		DialTimeout: time.Second,      // 超时时间, 一般一秒钟就行
	})

	// 测试是否连接成功 但是不好 不如Ping
	fmt.Println(client.Get("name"))

	// 如果成功, 这里的Err就是空
	err := client.Ping().Err()
	if err != nil {
		fmt.Println(err)
		return
	}
}
```

或者抽象为一个函数, 后面就直接用这个方法了.

```go
package database

import (
	"fmt"
	"time"

	"github.com/go-redis/redis"
)

var RedisDB *redis.Client

func RedisConnect() {
	client := redis.NewClient(&redis.Options{
		Addr:        "127.0.0.1:6379", // 使用IP:端口连接
		Password:    "123456",         // 密码
		DB:          0,                // Redis有16个数据库, 默认就是0
		DialTimeout: time.Second,      // 超时时间, 一般一秒钟就行
	})

	// 如果成功, 这里的Err就是空
	err := client.Ping().Err()
	if err != nil {
		panic("连接失败: " + err.Error())
	}

	RedisDB = client
	fmt.Println("连接成功")
}
```

然后 `main.go` 就简洁很多了:

```go
package main

import (
	"fmt"
	"go_test/database"
)

func main() {
	database.RedisConnect()
	db := database.RedisDB

	fmt.Println(db.Get("name"))
}
```
