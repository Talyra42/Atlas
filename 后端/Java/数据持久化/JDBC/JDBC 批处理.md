比如说，我们现在需要修改部分学生的成绩为 100，那么之前我们的代码可以这么写：

```java
import java.sql.*;

public class MyTest {
    public static void main(String[] args) throws SQLException {
        String JDBC_URL = "jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8";
        String JDBC_USER = "learn";
        String JDBC_PASSWORD = "learnpassword";

        int[] studentIds = new int[]{2, 4, 6, 8, 10};

        try (Connection connection = DriverManager.getConnection(JDBC_URL, JDBC_USER, JDBC_PASSWORD)) {
            for (var studentId : studentIds) {
                try (PreparedStatement ps = connection.prepareStatement(
                        "UPDATE students SET score = 100 WHERE id = ?"
                )) {
                    ps.setObject(1, studentId);

                    // 最后执行，可以返回更改的行数
                    int editedLines = ps.executeUpdate();
                    System.out.println(editedLines);
                }
            }
        }
        System.out.println("更新完成");
    }
}
```

通过一个循环来执行每个 PreparedStatement 虽然可行，但是性能很低。

SQL 数据库对 SQL 语句相同的，但只有参数不同的若干语句可以作为 batch 执行，即批量执行。

修改一下代码：

```java
import java.sql.*;

public class MyTest {
    public static void main(String[] args) throws SQLException {
        String JDBC_URL = "jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8";
        String JDBC_USER = "learn";
        String JDBC_PASSWORD = "learnpassword";

        int[] studentIds = new int[]{2, 4, 6, 8, 10};

        try (Connection connection = DriverManager.getConnection(JDBC_URL, JDBC_USER, JDBC_PASSWORD)) {
            try (PreparedStatement ps = connection.prepareStatement(
                    "UPDATE students SET score = 100 WHERE id = ?"
            )) {
                // 首先，增加批处理参数
                for (int id : studentIds) {
                    ps.setInt(1, id);
                    // 增加到批处理
                    ps.addBatch();
                }

                // 最后，统一的执行Batch，并且可以获取对应的结果，也就是修改的行数
                int[] ns = ps.executeBatch();
                for (int n : ns) {
                    System.out.println("修改行数：" + n);
                }
            }
        }
        System.out.println("更新完成");
    }
}
```

这就是批处理，可以用来实现批量操作的功能。
