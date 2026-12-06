更新，其实就是除了查的其他动作；如何获取数据前面说过了，这里增删改。

## 插入数据

即 INSERT，通过 JDBC 插入数据的本质，其实还是执行 SQL 语句，不过最后执行的不是 executeQuery，而是 executeUpdate。

下面是一个完整的修改代码，可以插入一个新的学生：

```java
import java.sql.*;

public class MyTest {
    public static void main(String[] args) throws SQLException {
        String JDBC_URL = "jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8";
        String JDBC_USER = "learn";
        String JDBC_PASSWORD = "learnpassword";

        // try 后会自动释放数据库连接
        try (Connection connection = DriverManager.getConnection(JDBC_URL, JDBC_USER, JDBC_PASSWORD)) {
            try (PreparedStatement ps = connection.prepareStatement(
                    "INSERT INTO students (id, grade, name, gender, score) values (?, ?, ?, ?, ?)"
            )) {
                // 设置对应的属性 索引还是从1开始
                ps.setObject(1, 101);
                ps.setObject(2, 1);
                ps.setObject(3, "Kaede");
                ps.setObject(4, 1);
                ps.setObject(5, 150);

                // 最后执行，可以返回更改的行数
                int editedLines = ps.executeUpdate();
                System.out.println(editedLines);
            }
        }
    }
}
```

执行后，首次应该是会成功的，因为学生不存在，并且输出一个 1。

第二次执行，由于 id 存在了，所以出现报错：`Duplicate entry '101' for key 'PRIMARY'`。

## 插入并返回主键

我们有的时候会遇到需要插入数据，然后查看对应的数据的详情的情况，这个时候我们肯定不能直接指定主键。

所以我们需要获取它的自增主键，可以在创建 PreparedStatement 的时候，指定一个标志位，标识必须返回插入的自增主键。

```java
import java.sql.*;

public class MyTest {
    public static void main(String[] args) throws SQLException {
        String JDBC_URL = "jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8";
        String JDBC_USER = "learn";
        String JDBC_PASSWORD = "learnpassword";

        try (Connection connection = DriverManager.getConnection(JDBC_URL, JDBC_USER, JDBC_PASSWORD)) {
            try (PreparedStatement ps = connection.prepareStatement(
                    "INSERT INTO students (id, grade, name, gender, score) values (?, ?, ?, ?, ?)",
                    // 其实就是方法的第二个参数
                    Statement.RETURN_GENERATED_KEYS
            )) {
                ps.setObject(1, 102);
                ps.setObject(2, 1);
                ps.setObject(3, "Kaede");
                ps.setObject(4, 1);
                ps.setObject(5, 150);

                // 最后执行，可以返回更改的行数
                int editedLines = ps.executeUpdate();
                System.out.println(editedLines);

                // 可以获取对应的key
                try (ResultSet rs = ps.getGeneratedKeys()) {
                    if (rs.next()) {
                        // 这样就可以获取了
                        long id = rs.getLong(1);
                        System.out.println("新增的索引为：" + id);
                    }
                }
            }
        }

        /* Output
         * 1
         * 新增的索引为：102
         */
    }
}
```

总结一下：

1. 调用 preparedStatement 的时候，第二个参数必须传入常量，否则 JDBC 不会返回自增主键
2. 执行 executeUpdate 的时候，必须调用 getGeneratedKeys 获取一个 ResultSet 对象，它包含了数据库自动生成的主键的值，读取每一行来获取对应的自增主键的值。如果插入多条记录，那么这个对象就有多行返回值。

## 更新

更新是 UPDATE，执行的自然就是 executeUpdate，和插入同理：

```java
import java.sql.*;

public class MyTest {
    public static void main(String[] args) throws SQLException {
        String JDBC_URL = "jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8";
        String JDBC_USER = "learn";
        String JDBC_PASSWORD = "learnpassword";

        try (Connection connection = DriverManager.getConnection(JDBC_URL, JDBC_USER, JDBC_PASSWORD)) {
            try (PreparedStatement ps = connection.prepareStatement(
                    "UPDATE students SET name = ? where id = ?"
            )) {
                ps.setObject(1, "白泽");
                ps.setObject(2, 1);

                // 最后执行，可以返回更改的行数
                int editedLines = ps.executeUpdate();
                System.out.println(editedLines);
            }
        }
    }
}
```

这个时候查看数据库，数据已经更新成功了：

![image](../../../../_attachments/image-20260313092952-rv8buzi.png)

如果目标数据的 ID 不存在，不会报错，只不过这里更新的行数为 0 而已。

## 删除

删除还是更新的一种，所以几乎一摸一样，改一下 SQL 语句即可：

```java
import java.sql.*;

public class MyTest {
    public static void main(String[] args) throws SQLException {
        String JDBC_URL = "jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8";
        String JDBC_USER = "learn";
        String JDBC_PASSWORD = "learnpassword";

        try (Connection connection = DriverManager.getConnection(JDBC_URL, JDBC_USER, JDBC_PASSWORD)) {
            try (PreparedStatement ps = connection.prepareStatement(
                    "DELETE FROM students where id = ?"
            )) {
                ps.setObject(1, 1);

                // 最后执行，可以返回更改的行数
                int editedLines = ps.executeUpdate();
                System.out.println(editedLines);
            }
        }
    }
}
```

同理，如果删除失败，那么更改的行数就是 0，仍然不会直接报错。
