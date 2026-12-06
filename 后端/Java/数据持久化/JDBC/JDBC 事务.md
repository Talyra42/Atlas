## 何为事务

简单说，就是由若干个 SQL 语句构成的操作序列，所有的 SQL 要么全部执行，要么全部取消。

事务具有如下 ACID 特性：

- Atomicity：原子性
- Consistency：一致性
- Isolation：隔离性
- Durability：持久性

数据库的事务可以并发执行，而数据库系统从效率考虑，对事务定义了不同的隔离级别，不同的隔离级别对应可能出现数据不一致的情况：

|Isolation Level|脏读（Dirty Read）|不可重复读（Non Repeatable Read）|幻读（Phantom Read）|
| ----------------| ------------------| ---------------------------------| --------------------|
|Read Uncommitted|Yes|Yes|Yes|
|Read Committed|-|Yes|Yes|
|Repeatable Read|-|-|Yes|
|Serializable|-|-|-|

## 代码实现

JDBC 没有直接实现事务的能力，这里我们需要取巧，告诉 JDBC 执行的时候不要提交，最后确认成功了再进行提交。

```java
Connection conn = openConnection();
try {
    // 关闭自动提交:
    conn.setAutoCommit(false);
    // 执行多条SQL语句:
    insert(); update(); delete();
    // 提交事务:
    conn.commit();
} catch (SQLException e) {
    // 回滚事务:
    conn.rollback();
} finally {
    conn.setAutoCommit(true);
    conn.close();
}
```

最重要的就是 `conn.setAutoCommit(false)`，即关闭自动提交，随后我们手动的进行提交。

同时，这里要记得捕获异常，这里一定要回滚事务。
