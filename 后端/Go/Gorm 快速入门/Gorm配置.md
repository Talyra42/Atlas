如果按照Gorm的配置来写代码, 可以省略很多很多的配置项.

## 使用ID为主键

默认情况下, 名为ID的字段会作为表的主键.

也可以通过primaryKey来指定其他字段为主键.

## 复数表名

Gorm使用结构体名的智能命名来命名一张表, 比如自动后面加上一个s, 如果最后为y的话, 变y为i加es, 这里是按照英文的结尾方式命名的.

如果不想要这种表名, 也可以在配置里面进行修改.

```go
db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{
	NamingStrategy: schema.NamingStrategy{
		TablePrefix:   "t_",                              // 表名前缀
		SingularTable: true,                              // 使用单数表名
		NoLowerCase:   true,                              // 关闭蛇形命名
		NameReplacer:  strings.NewReplacer("CID", "Cid"), // 自动替换一些东西
	},
})
if err != nil {
	fmt.Println(err)
	return
}
```

另外, 如果需要自定义表名, 可以重写TableName方法:

```go
func (User) TableName() string {
    return "profiles"
}
```

## 蛇形列名

在字段的后面加上 `gorm:"column:name"` 即可.

## 特殊的时间字段

CreatedAt

对于有这个字段的模型, 创建记录的时候会自动的设置为当前时间.

UpdatedAt

对于有这个字段的模型, 更新记录的时候会自动设置为当前时间.

DeletedAt

删除的时候, 如果有这个字段, 则设置为当前时间, 并且实现软删除功能.
