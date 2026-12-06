创建线程是一个昂贵的操作，并且频繁的创建和销毁线程，其实也会消耗大量的系统资源；所以为了提高效率，我们可以使用线程池。

对于 JDBC 也是同理，如果每次操作都打开一次连接，然后再关闭，其实开销是很大的，为了避免浪费性能，我们可以通过连接池进行复用。

JDBC 的连接池有一个标准的接口 `javax.sql.DataSource`，这个类位于 Java 标准库，但仅仅是一个接口；我们必须要实现了才能用。

常见的 JDBC 连接池有：

- HikariCP
- C3P0
- BoneCP
- Druid

业界使用最广泛的是 HikariCP，首先添加一下依赖：

```xml
<!-- Source: https://mvnrepository.com/artifact/com.zaxxer/HikariCP -->
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>2.7.1</version>
    <scope>compile</scope>
</dependency>
```

随后，我们需要创建一个 DataSource 实例，这个实例就是我们的连接池。

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;

import javax.sql.DataSource;
import java.sql.*;

public class MyTest {
    public static void main(String[] args) throws SQLException {
        DataSource ds = getDataSource();

        int[] studentIds = new int[]{2, 4, 6, 8, 10};

        // 使用的时候差不多 换一个东西来获取而已
        try (Connection connection = ds.getConnection()) {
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

    private static DataSource getDataSource() {
        String JDBC_URL = "jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8";
        String JDBC_USER = "learn";
        String JDBC_PASSWORD = "learnpassword";

        // 创建连接池实例
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(JDBC_URL);
        config.setUsername(JDBC_USER);
        config.setPassword(JDBC_PASSWORD);
        config.addDataSourceProperty("connectionTimeout", "1000"); // 连接超时：1秒
        config.addDataSourceProperty("idleTimeout", "60000"); // 空闲超时：60秒
        config.addDataSourceProperty("maximumPoolSize", "10"); // 最大连接数：10
        return new HikariDataSource(config);
    }
}
```

如上，使用其实是一样的，就是换了一个东西来获取我们的 connection。

这里的连接池会自动根据实际需要创建多个连接对象，空闲的时候自动回收。
