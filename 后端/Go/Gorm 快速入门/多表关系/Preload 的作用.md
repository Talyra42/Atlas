Preload的作用是连带查询, 或者说预加载.

如果我要查询一个对象, 这个时候Gorm默认的只会查询users表里面的数据, 不会自动的查询这个用户关联的数据.

当我们需要连带查询的时候, 就需要使用Preload了.

## 为什么要使用Preload

例如这里有两张表:

```go
type User struct {
    ID       uint
    Name     string
    // 这里的 Orders 就是关联字段
    Orders   []Order
}

type Order struct {
    ID      uint
    UserID  uint
    Product string
}
```

一个用户有多个订单, 这里就是关联模型了. 如果直接查询用户:

```go
var user User
// ❌ 没有使用 Preload
db.First(&user, 1)

fmt.Println(user.Orders) // 输出: [] (空的！即使数据库里这个张三有100个订单)
```

这是因为Gorm没有加载这些关联的数据, 所以默认就是空了.

---

为了解决这个问题, 就需要使用Preload了:

```go
var user User
// ✅ 使用了 Preload
// "Orders" 必须必须对应 Struct 里的字段名（区分大小写）
db.Preload("Orders").First(&user, 1)

fmt.Println(user.Name)
// 输出: "张三"

fmt.Println(user.Orders)
// 输出: [{ID:1, Product:"iPhone"}, {ID:2, Product:"MacBook"}] (有数据了！)
```

## 底层干了什么

Preload的底层是两条SQL语句:

```sql
select * from users where id = 1;
select * from orders where user_id in (1);
```

最后, Gorm把他们进行组合返回出来.

> [!tip]
> 总而言之, Preload可以提高效率, 并且预加载数据.

## 注意点

Preload里面的字符串是字段名称, 不是表名称. 这个字段在结构体中定义:

```go
type User struct {
    ID   uint
    Name string

    // ⚠️ 注意看这里：
    // 你的 Struct 字段名是 "PurchaseHistory" (购买记录)
    // 但它对应的其实是数据库里的 "orders" 表
    PurchaseHistory []Order `gorm:"foreignKey:UserID"`
}
```

这个时候的Preload里面写的就是 `PurchaseHistory` 了.
