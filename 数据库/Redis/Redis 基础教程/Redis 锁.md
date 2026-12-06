一般来说, 锁和事务成双成对.

如果我们有多个客户端, 但是他们要修改同一个数据, 那么可能会出现冲突的情况.

我们需要锁住一个数据, 在一个人操作的时候, 不要让别人操作.

## 基础使用

直接使用sql进行操作:

```sql
set price 100

-- 监听一个key
watch price

-- 事务里面进行修改
multi
set price 101
get price
exec

-- 最后再获取一下price
get price
```

只要这里出现了exec, 那么watch就会失效了.

## Go处理Redis锁

Watch函数, 传入一个函数, 只要别的时候操作了这个值, 那么事务就执行不成功.

```go
package main

import (
	"fmt"
	"go_test/database"

	"github.com/go-redis/redis"
)

func RedisWatch(db *redis.Client) {
	err := db.Watch(func(tx *redis.Tx) error {
		_, err := tx.Pipelined(func(pipeliner redis.Pipeliner) error {
			pipeliner.Set("price", 100, 0)
			return nil
		})
		if err != nil {
			fmt.Println("事务不成功")
			return err
		}

		// 事务结束, 获取值
		fmt.Println(tx.Get("price").Int())
		return nil

		// 这里可以监听多个key值
	}, "price")
	if err != nil {
		return
	}
}

func main() {
	database.RedisConnect()
	db := database.RedisDB

	RedisWatch(db)
}
```
