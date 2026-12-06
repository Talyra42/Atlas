> [!tip]
> 其实大部分的写法和前面的是一模一样的, 前面比较详细, 这里就是转化为了方法.
>
> 只要知道方法的参数怎么传, 基本就可以写出来了.

## 操作字符串

### 基础使用

```go
package main

import (
	"fmt"
	"go_test/database"

	"github.com/go-redis/redis"
)

/*
RedisString 字符串相关操作
*/
func RedisString(db *redis.Client) {
	// 设置一个Key
	// 这里的第三个参数就是超时时间, 0就是永不过期
	// 会返回一个cmd
	status := db.Set("name", "白泽", 0)

	// 这里的Val一般都是OK, 失败的情况很少
	// 所以一般设置的时候我们都不会管
	fmt.Println(status.Val(), status.Err())

	// 取值
	strCmd := db.Get("name")

	fmt.Println(strCmd.Result())
	// Val一般用来读取字符串
	fmt.Println(strCmd.Val())
	// 对于int, 如果无法转换就会报错, 可以用来读取int类型的值
	fmt.Println(strCmd.Int())
	fmt.Println(strCmd.Err())
}

func main() {
	database.RedisConnect()
	db := database.RedisDB

	RedisString(db)
}
```

这里的规律就是, 字符串使用Val, 整数使用Int.

### 其他方法

其实方法基本都是一摸一样的, 只不过转化为了一些函数, 同时需要注意一下获取数据的处理.

```go
package main

import (
	"fmt"
	"go_test/database"
	"time"

	"github.com/go-redis/redis"
)

/*
RedisString 字符串相关操作
*/
func RedisString(db *redis.Client) {
	db.Set("name", "白泽", 0)
	db.Set("age", 20, 0)

	// 基础读取数据
	fmt.Println(db.Get("name").Val()) // 白泽
	fmt.Println(db.Get("age").Int())  // 20 <nil>

	// 判断字段是否存在
	// 它返回一个IntCmd, 一般获取Int就好
	fmt.Println(db.Exists("name").Val())  // 1
	fmt.Println(db.Exists("name2").Val()) // 0

	// 增加减少 这里会返回新的值
	fmt.Println(db.Incr("age").Val())        // 21
	fmt.Println(db.IncrBy("age", 100).Val()) // 121
	fmt.Println(db.Decr("age").Val())        // 120
	fmt.Println(db.DecrBy("age", 100).Val()) // 20

	// 删除 删除成功了是1, 删除失败了是0
	fmt.Println(db.Del("age").Val())

	// 设置过期时间
	// 这里的单位是time.Duration, 所以如果要描述, 需要乘以second
	db.Set("name", "Kaede", 5*time.Second)
	time.Sleep(6 * time.Second)
	fmt.Println(db.Get("name")) // nil
	fmt.Println(db.TTL("name")) // -2s

	// 也可以直接设置时间
	db.Expire("name", 2*time.Second)
	fmt.Println(db.Get("name").Val()) // 空字符串, 因为已经销毁了
}

func main() {
	database.RedisConnect()
	db := database.RedisDB

	RedisString(db)
}
```

## 操作列表

```go
package main

import (
	"fmt"
	"go_test/database"

	"github.com/go-redis/redis"
)

func RedisList(db *redis.Client) {
	// 清空, 方便
	db.Del("list")

	// 左右Push, 后面可以有多个参数
	db.RPush("list", "wangwu", "lisi", "zhangsan")
	db.LPush("list", "xiaoming", "Hello World", "henhao")

	// 获取全部
	fmt.Println(db.LRange("list", 0, -1).Val())

	// 出栈
	db.LPop("list")
	db.RPop("list")
	fmt.Println(db.LRange("list", 0, -1).Val())
}

func main() {
	database.RedisConnect()
	db := database.RedisDB

	RedisList(db)
}
```

## 操作哈希

```go
package main

import (
	"fmt"
	"go_test/database"

	"github.com/go-redis/redis"
)

func RedisHash(db *redis.Client) {
	// 设置哈希值
	db.HSet("info", "name", "Kaede")
	db.HSet("info", "age", 20)

	// 获取数据
	fmt.Println(db.HGet("info", "name"))
	fmt.Println(db.HGet("info", "age"))

	// 获取所有数据
	// 这里获取的是一个map
	fmt.Println(db.HGetAll("info").Val())

	// 获取所有的Key 返回切片
	fmt.Println(db.HKeys("info"))

	// 获取长度 返回数字
	fmt.Println(db.HLen("info"))
}

func main() {
	database.RedisConnect()
	db := database.RedisDB

	RedisHash(db)
}
```

## 操作集合

哈希Set就是基于哈希Map实现的.

```go
package main

import (
	"fmt"
	"go_test/database"

	"github.com/go-redis/redis"
)

func RedisSet(db *redis.Client) {
	// 添加元素
	db.SAdd("set", 1, 2, 3, 4, 5)
	db.SAdd("set2", 3, 4, 5, 6, 7)

	// 获取所有的元素 一个Slice
	fmt.Println(db.SMembers("set").Val())

	// 换一种模式获取 现在每个元素都是map了
	fmt.Println(db.SMembersMap("set").Val())

	// 判断一个内容是否存在
	fmt.Println(db.SIsMember("set", 8).Val())

	// 集合取差集
	fmt.Println(db.SDiff("set", "set2").Val())
	fmt.Println(db.SDiff("set2", "set").Val())

	// 交集
	fmt.Println(db.SInter("set", "set2").Val())
	// 并集
	fmt.Println(db.SUnion("set", "set2").Val())

	// 随机弹出 不同版本可能不一样
	db.SPop("set")
}

func main() {
	database.RedisConnect()
	db := database.RedisDB

	RedisSet(db)
}
```

## 操作有序集合

```go
package main

import (
	"fmt"
	"go_test/database"

	"github.com/go-redis/redis"
)

func RedisZSet(db *redis.Client) {
	// 麻烦一些 需要使用一个特殊类型的切片
	db.ZAdd("z",
		redis.Z{Score: 40, Member: "Kaede"},
		redis.Z{Score: 20, Member: "Shimizu"},
		redis.Z{Score: 30, Member: "Baize"},
	)

	// 从高到低进行排序
	fmt.Println(db.ZRevRange("z", 0, -1).Val())
	fmt.Println(db.ZRange("z", 0, -1).Val())

	// 或者其他排序, 反正需要看接口类型决定怎么实现
	// 最大最小这里反正是关键字, 就不需要反过来了
	fmt.Println(db.ZRangeByScore("z", redis.ZRangeBy{Min: "20", Max: "50"}).Val())
	fmt.Println(db.ZRevRangeByScore("z", redis.ZRangeBy{Min: "20", Max: "50"}).Val())
}

func main() {
	database.RedisConnect()
	db := database.RedisDB

	RedisZSet(db)
}
```
