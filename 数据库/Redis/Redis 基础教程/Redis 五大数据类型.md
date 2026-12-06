面试必考题.

1. string 字符串
2. list 列表
3. set 集合
4. hash 哈希
5. zset 有序集合

> [!tip]
> Redis是内存数据库, 只要服务重启, 数据就会被清空了, 更别说电脑重启了.
>
> 持久化的方法这里先不说, 后面再说

## 字符串 String

### 基础使用

string是redis最简单的数据结构, 可以存储字符串,整数或者浮点数, 常见的使用场景就是对象储存.

```sql
# 设置一个字符串
set name Kaede

# 获取
get name

# 判断这个key是否存在
exists name

# 删除key
del name

# 如果key不存在, 则返回nil, set还是会执行
getset name1 lisa -- 不输出, 因为上一次没有值

# 如果存在之, 获取原来的值, 并且设置新的值
getset name1 kaede -- 输出 lisa, 上面设置了
```

可以按照下面这样操作:

```txt
127.0.0.1:6379> EXISTS name
(integer) 1
127.0.0.1:6379> get name
"Kaede"
127.0.0.1:6379> del name
(integer) 1
127.0.0.1:6379> EXISTS name
(integer) 0
```

这里的1就是存在, 0就是不存在.

### 批量操作

使用MSET指令, 同时设置多个key-value.

```txt
127.0.0.1:6379> MSET n1 zhangsan n2 lisi
OK
127.0.0.1:6379> get n1
"zhangsan"
127.0.0.1:6379> get n2
"lisi"
```

### 自增自减

如果一个key不存在, 则默认就是0.

```txt
127.0.0.1:6379> get n
(nil)
127.0.0.1:6379> incr n
(integer) 1
127.0.0.1:6379> get n
"1"
127.0.0.1:6379> decr n
(integer) 0
127.0.0.1:6379> get n
"0"
127.0.0.1:6379> decr n
(integer) -1
127.0.0.1:6379> get n
"-1"
```

这里可以直接使用 `incr`​ 和 `decr` 来直接的进行一些计数操作, 比如上面这样, 增加或者减少.

---

上面的incr和decr的单位都是1, 我们如果希望一次性加或者减n, 可以这么写:

```txt
127.0.0.1:6379> get n
(nil)
127.0.0.1:6379> INCRBY n 10
(integer) 10
127.0.0.1:6379> get n
"10"
127.0.0.1:6379> INCRBY n 13
(integer) 23
127.0.0.1:6379> get n
"23"
127.0.0.1:6379> DECRBY n 23
(integer) 0
127.0.0.1:6379> get n
"0"
```

就是使用 `encrby`​ 和 `decrby`​ 字段, 相较于普通的加减多了一个 `by` .

### 过期操作

非常重要的一个操作, 有一些东西我们是希望有一个时间限制的.

这里使用 `setex` 来定义一个key, 并且这个key存在有效期, 时间单位是秒.

```txt
127.0.0.1:6379> SETEX name 20 Kaede
OK
127.0.0.1:6379> get name
"Kaede"
127.0.0.1:6379> ttl name
(integer) 14
127.0.0.1:6379> ttl name
(integer) 12
127.0.0.1:6379> ttl name
(integer) 10
127.0.0.1:6379> ttl name
(integer) 8
127.0.0.1:6379> get name
"Kaede"
127.0.0.1:6379> ttl name
(integer) 4
127.0.0.1:6379> ttl name
(integer) 3
127.0.0.1:6379> ttl name
(integer) 0
127.0.0.1:6379> ttl name
(integer) -2
127.0.0.1:6379> ttl name
(integer) -2
127.0.0.1:6379> get name
(nil)
```

简单来说, 这里使用 `ttl` 查看一个变量还有多少时间, 如果这个东西过期了, 那么时间就永远都是 -2了, 并且获取的时候是nil.

> [!note]
> 如果这里的ttl输出的是-1, 则代表这个key是永不过期的, 一般set的key都是-1.

另外还可以使用 `expire` , 给一个存在的字段设置一个过期时间.

```txt
127.0.0.1:6379> set name Kaede
OK
127.0.0.1:6379> ttl name
(integer) -1
127.0.0.1:6379> EXPIRE name 10
(integer) 1
127.0.0.1:6379> ttl name
(integer) 8
127.0.0.1:6379> ttl name
(integer) 5
127.0.0.1:6379> get name
"Kaede"
127.0.0.1:6379> ttl name
(integer) 3
127.0.0.1:6379> ttl name
(integer) -2
127.0.0.1:6379> get name
(nil)
```

这里的Key都是通用的, 不仅限于字符串类型.

---

常见的, 我们会在如下场景来使用到这个过期时间功能:

1. 登录 (JWT过期)
2. 限流
3. 计数器

### 中文乱码问题

如果尝试使用中文字符:

```txt
127.0.0.1:6379> set name xxxxxx
OK
127.0.0.1:6379> get name
"\xb0\xd7\xd4\xf3"
```

这里输出的就是这种东西了, 这里xxx我不展示了, 因为是乱码.

不过, 虽然设置的时候是乱码, 但是输出仍然可以是中文, 需要启动的时候增加 `--raw` 参数:

```txt
PS C:\Users\Kaede> redis-cli.exe --raw
127.0.0.1:6379> auth 123456
OK
127.0.0.1:6379> get name
白泽
```

当然, 输出还是乱码, 这个无解. (应该是终端的问题, 使用别的应该是好的)

## List 列表

相当于Go里面的切片, 也相当于JS的数组, Python的列表.

> [!note]
> 我觉得话, 更像deque, C++的双向队列.

这里的列表更像是队列, 前后都可以插入元素, 也可以弹出元素.

所以如果命令首字母是L, 基本就是左边操作, R就是右边操作.

```bash
# 从右边插入元素, 先张三, 再李四, 所以顺序是张三, 李四
> RPUSH list zhangsan lisi

# 查看列表的元素
# 这里不能使用 get 或者其他, 需要使用 lrange, 并且加上位置参数
# 一般来说, 查看全部就是 0 -1, 从第零个, 到负向索引的第一个
lrange list 0 -1

LRANGE list 0 -1
# 1) "zhangsan"
# 2) "lisi"

# 从左边插入元素, 先wangwu, 所以wangwu在里面, 然后外面才是xiaoming
lpush list wangwu xiaoming
# (integer) 4

LRANGE list 0 -1
# 1) "xiaoming"
# 2) "wangwu"
# 3) "zhangsan"
# 4) "lisi"
```

另外可以使用pop, 也分为左右.

```bash
lpop list
# "xiaoming"

rpop list
# "lisi"

lrange list 0 -1
# 1) "wangwu"
# 2) "zhangsan"
```

这里pop了会拿到pop的东西, 然后列表也是弹出这个元素.

## Hash 哈希

相当于go的map, Python的字典, JS的对象.

```sql
-- 设置一个Hash, 并且里面有一个name属性
hset dict name Kaede

-- 可以继续设置
hset dict age 18

-- 从HASH获取对应的key的值
hget dict name

-- 也可以一次性获取所有的数据 如果数据量大的话不建议这么做
hgetall dict

-- 获取所有的key字段
hkeys dict

-- 批量设置字段
hmset dict name Kaede age 18

-- 判断某个字段是否存在
hexists dict name

-- 删除某个字段
hdel dict name

-- 获取hash中键值对的个数
hlen dict
```

> [!note]
> 如果需要设置过期, 只能给最大的key, 比如这里的dict来配置, 不能配置里面的字段.

---

使用场景:

1. 记录某篇文章的浏览量
2. 储存一些配置信息

## Set 集合

### 基础使用

就是集合, 它的元素是没有前后顺序的, 如果前面的List是列表, 这个就是集合.

同理, Set是没有重复元素的, 因为元素无序.

命令前缀是s, 因为是set.

```sql
-- 给一个set集合 添加四个字符串
sadd set a b c d

-- 获取集合的值
smembers set

-- 可以继续添加元素 重复的元素不会被再次添加
sadd set b c d e f

-- 获取集合的长度
scard set

-- 判断某个元素是否在集合里面
sismember set g

-- 删除集合的某个元素
-- 如果元素存在, 返回1, 否则返回0
srem set a
```

### 交集与并集

很重要, 比如判断两个集合都存在的元素这种.

```sql
sadd set1 1 2 3 4 5
sadd set2 3 4 5 6 7

-- 获取两个集合的交集
sinter set1 set2

-- 获取两个集合的并集
sunion set1 set2

-- 获取两个集合的差集
-- 下面分别输出1, 2和6, 7
sdiff set1 set2
sdiff set2 set1
```

### 随机

可以使用spop随机一个东西出来:

```sql
-- 随机移除一个元素
spop set1

-- 随机移除三个元素 (redis 3.2+有效, 否则无法执行这个, 会报错)
spop set1 3
```

---

Set的使用场景:

1. 共同好友
2. 统计网站的独立IP
3. 标签

## ZSet 有序集合

因为开头是z, 所以命令的开头也都是z.

就是单纯的给普通的集合添加了一个权重, 可以根据这个权重进行排序.

```sql
-- 添加元素的时候, 需要指定元素的权重
zadd class 80 kaede 70 shimizu 60 lc 50 lisa

-- 获取有序集合的成员数量
zcard class

-- 查看成员的权重值 就是上面的值
zscore class kaede

-- 查看某个成员的排名
-- 下面会输出3, 因为这是第4个, 0, 1, 2, 3的3.
zrank class kaede

-- 也可以反转排名, 从大到小
zrevrank class kaede

-- 统计某个分数区间内的成员个数
zcount class 40 70

-- 返回指定分数区间的成员
zrangebyscore class 40 70

-- 反向返回指定分数区间的成员
zrevrangebyscore class 100 0

-- 把成员和分数一起展示出来
zrange class 0 -1 withscores

-- 移除成员
zrem class kaede

-- 移除指定排名区间的成员
zremrangebyrank class 0 1

-- 移除指定分数区间的成员
zremrangebyscore class 40 50

-- 修改某个成员的分数 增加或者减少
zincrby class 2 kaede
zincrby class -20 kaede
```
