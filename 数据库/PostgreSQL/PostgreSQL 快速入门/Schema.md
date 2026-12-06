在 MySQL 中, Schema 就是库, 而在 PG 中, Schema 可以理解为一个命名空间.

如果把 Database 比作硬盘, Table 比作其中的文件, 那么 Schema 就是文件夹.

---

## 什么是 Schema

Schema 是一个逻辑命名空间, 允许用户在同一个数据库中组织和分类数据库对象.

它的主要作用有三个:

1. 组织数据: 把业务逻辑相关的表放在一起
2. 避免命名冲突问题: 不同的 Schema 下可以有同名表
3. 权限管理: 可以针对不同的 Schema 进行不同的授权

## 默认 Schema

之前创建数据库的时候是没有指定 Schema 的, 这里使用的是默认的 public Schema.

```sql
-- 下面两条语句的含义完全相同
create table users ();
create table public.users ();
```

## 创建和使用 Schema

还是 CREATE 语法, 不过这里创建的是 Schema 了.

```sql
-- 创建一个schema
create schema marking;

-- 也可以创建的时候, 指定这个schema的拥有者
create schema finance authorization admin_user;
```

有了 Schema 以后, 就可以在这个命名空间里面建表了.

```sql
create schema market;

-- 特定schema建表 推荐使用全限定名, 就是直接指定, 什么都不要省略
create table market.campaigns (
    id SERIAL PRIMARY KEY,
    name TEXT
)
```

## 搜索路径

这是 Schema 最关键的一点. 我们执行 select 的时候, PostgreSQL 怎么知道我们去哪个命名空间寻找表呢?

它依靠的就是搜索路径, 这是一个按照顺序排列的 Schema 列表.

```sql
-- 查看当前的搜索路径
show search_path; -- "$user", public
```

这里的第一个表示优先查找与当前用户名的 Schema, public 表示如果找不到, 再去 public 找.

## 使用场景

如果系统非常的大, 由电商, 论坛, 后台管理三个模块组成, 则可以进行设计:

- `shop.products`
- `shop.orders`
- `forum.posts`
- `forum.comments`
- `admin.logs`

这样比所有的表都放在 `public` 里面会清晰的更多.
