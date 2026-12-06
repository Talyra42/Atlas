### 为什么要引入 Gorm

我们把 Gorm 映射到结构体还是太麻烦了, 而且各种字段都需要单独的进行处理, 我们很不喜欢这样子, 所以我们引入 Gorm 来更好的, 更轻松地处理一些东西.

所有的 orm 都是如此, 使用一个类或者一个结构体表示一张表, 然后用一个实例化对象表示一条记录, 字段表示列.

### 安装

```bash
go get -u gorm.io/gorm
go get gorm.io/driver/mysql
```

然后就可以在代码中使用了.

### 查询数据

直接上代码:

```go
package main

import (
	"fmt"

	"gorm.io/driver/mysql"
	"gorm.io/gorm"
)

type User struct {
	// 注意, 这里的名字要和表的字段名字对上
	// 另外为了可以让外部访问, 需要首字母大写, 否则是啥都拿不到的
	Id       int
	Username string
	Age      int
	Sex      int
}

func main() {
	dsn := "root:root@tcp(127.0.0.1:3306)/gorm_db_new"

	// 连接数据库 这里还是需要dsn来连接
	// 第二个参数传入一个配置对象, 直接使用gorm就好
	// 这里的配置最后再说
	db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
	// 这里就可以检测到所有的问题了, 不需要像原生一样来判断
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(db)

	// 直接连接一个表
	// 因为可以获取多个 所以创建一个列表
	var userList []User
	db.Find(&userList)
	fmt.Println(userList)
}
```

这里有几个注意点, 类型是 User, 所以表名是 users, 千万不能对不上, 否则拿不到东西.

另外结构体中的字段首字母必须大写, 否则也是拿不到东西的.
