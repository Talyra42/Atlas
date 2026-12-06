直接上代码:

```sql
-- 使用 select 切换不同的数据库
-- 注意, 这里只有 0~15 号数据库
select 15

-- 查看所有的Key
keys *

-- 查看所有s开头的key
keys s*

-- 查看服务是否正在运行
ping

-- 把当前数据库的key移动到另外一个数据库1中
move name 1

-- 移除key的过期时间
persist name

-- 查看key的数据类型
type name

-- 获取连接到数据库的客户端列表
client list

-- 获取当前数据库的key的数量
dbsize

-- 删除当前数据库的所有key
flushdb

-- 删除全部数据库的所有key
flushall
```
