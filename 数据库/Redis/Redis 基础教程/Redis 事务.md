很眼熟, 和 MySQL 的事务概念查不太多.

事务就是一组命令的集合, 可以一次性执行多个命令.

## 基础使用

事务具有原子性, 比如支付, 我们的所有流程必须都是正常顺利的, 否则不应该走一半不走了.

我们可以按照下面这种来创建事务:

```sql
-- 开启一个事务
multi

-- 下面就是事务的内容了
set name Kaede
get name

-- 事务结束了, 执行事务
exec
```

如果需要中途取消一个事务, 可以使用 discard.

```sql
-- 开启一个事务
multi

-- 下面就是事务的内容了
set name Kaede
get name

-- 取消事务 事务不会变化
discard
```

这个时候上面的set是不会真正执行的.

## Go处理Redis事务

不太一样, 这里我们需要使用一个tx来操作数据库, 而不是直接操作数据库.

```go
package main

import (
	"fmt"
	"go_test/database"

	"github.com/go-redis/redis"
)

func RedisTask(db *redis.Client) {
	// 首先 从db里面拿一个tx出来
	tx := db.TxPipeline()

	// 然后使用这个tx进行后续的操作
	tx.Set("name", "Kaede", 0)
	// 这里的val只是一个指针, 用来储存一个目标值的容器
	// 现在没有东西
	val := tx.Get("name")
	fmt.Println(val) // 现在还是没有结果的
	_, err := tx.Exec()
	if err != nil {
		fmt.Println("提交事务失败", err.Error())
		return
	}
	fmt.Println("提交事务成功")
	fmt.Println(val.Val())
}

func main() {
	database.RedisConnect()
	db := database.RedisDB

	RedisTask(db)
}
```
