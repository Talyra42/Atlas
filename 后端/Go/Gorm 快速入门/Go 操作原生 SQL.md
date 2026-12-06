### 连接数据库

首先需要安装一下驱动:

```bash
go get -u github.com/go-sql-driver/mysql
```

然后就可以尝试连接数据库了:

```go
package main

import (
	"database/sql"
	"log"

	_ "github.com/go-sql-driver/mysql" // 这里用到了,但是不会自动导入, 所以需要手动导入 前面加一个 _ 就可以不报错了
)

func main() {
	// 首先需要准备一个数据源
	// 用户名:密码(IP:Port)/数据库名
	dsn := "root:root@tcp(127.0.0.1:3306)/gorm_db_new"

	// 第一个参数是驱动名称, 这里我们访问mysql
	db, err := sql.Open("mysql", dsn)

	// 这里的错误不会判断密码啥的对不对
	if err != nil {
		// fatalln会自动终止程序
		log.Fatalf("dsn格式错误 %s\n", err)
	}

	// 由于密码啥的不知道对不对, 所以需要进行额外判断
	err = db.Ping()
	if err != nil {
		log.Fatalf("数据库连接失败 %s\n", err)
	}
}
```

注意, 一定要判断两次, 因为第一次只会判断能否连接, 不会判断连接到没有.

另外, 上面需要手动引入driver, 并且使用 `_` 忽略引用问题.

### 执行 SQL

除了查询外, 我们都可以使用 Exec 函数. (就是没有回显的语句, 都可以用这个)

这里可以建一个表, 然后内容如下:

![|445](../../../_attachments/Pasted%20image%2020260206154333-20260207181639-cf1skq1.png)

接下来就可以使用代码往数据库里面放入东西了.

```go
// 使用代码 往数据库插入元素
res, err := db.Exec("insert into user (username) values ('kaede'), ('Test')")
if err != nil {
	return
}

// 可以拿到一些简单的信息
fmt.Println(res.LastInsertId())
```

### 查询 SQL

我们可能需要从数据库获取, 就需要使用 Query 方法了.

```go
package main

import (
	"database/sql"
	"fmt"
	"log"

	_ "github.com/go-sql-driver/mysql" // 这里用到了,但是不会自动导入, 所以需要手动导入 前面加一个 _ 就可以不报错了
)

func main() {
	// 首先需要准备一个数据源
	// 用户名:密码(IP:Port)/数据库名
	dsn := "root:root@tcp(127.0.0.1:3306)/gorm_db_new"

	// 第一个参数是驱动名称, 这里我们访问mysql
	db, err := sql.Open("mysql", dsn)

	// 这里的错误不会判断密码啥的对不对
	if err != nil {
		// fatalln会自动终止程序
		log.Fatalf("dsn格式错误 %s\n", err)
	}

	// 由于密码啥的不知道对不对, 所以需要进行额外判断
	err = db.Ping()
	if err != nil {
		log.Fatalf("数据库连接失败 %s\n", err)
	}

	// 查询数据
	rows, err := db.Query("select * from user")

	// 这里的rows就是多行数据了
	for rows.Next() {
		// 可以通过扫描 保存到变量里面
		// 并且这里的变量个数必须是一样的, 否则会报错
		var id int
		var username string
		var sex int
		var age int
		var createdAt string
		err := rows.Scan(&id, &username, &sex, &age, &createdAt)
		if err != nil {
			fmt.Println("错误信息", err.Error())
		}
		fmt.Println(id, username, sex, age, createdAt)
	}
}
```

输出:

```txt
1 kaede 1 18 2026-02-06 15:46:31
2 Test 1 18 2026-02-06 15:46:31
3 kaed2 1 18 2026-02-06 15:51:19
4 Test2 1 18 2026-02-06 15:51:19
```

但是如果我们只想要其中的某几个呢? 那么就不要使用 `select *`​ 了, 而是使用 `select id, username from xxx` 这种吧.
