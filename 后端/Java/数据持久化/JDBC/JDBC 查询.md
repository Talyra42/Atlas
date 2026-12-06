## 数据库驱动

既然我们都使用 JDBC 了，自然需要引入对应的驱动。

为了方便，这里直接使用 Maven 包来引入，不然还需要手动下载，感觉没什么必要。

直接创建一个 Maven 项目，并且添加如下依赖：

```xml
<dependencies>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>5.1.47</version>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

这里设置 runtime 是因为编译 Java 程序不需要这个包，仅仅是在运行时需要使用；如果这里还是编译的话，那么会出现一堆的无用的类，混淆代码。

## 准备数据

这里直接准备一个数据库的数据用来测试：

```sql
-- 创建数据库learjdbc:
DROP DATABASE IF EXISTS learnjdbc;
CREATE DATABASE learnjdbc;

-- 创建登录用户learn/口令learnpassword
CREATE USER IF NOT EXISTS learn@'%' IDENTIFIED BY 'learnpassword';
GRANT ALL PRIVILEGES ON learnjdbc.* TO learn@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;

-- 创建表students:
USE learnjdbc;
CREATE TABLE students (
  id BIGINT AUTO_INCREMENT NOT NULL,
  name VARCHAR(50) NOT NULL,
  gender TINYINT(1) NOT NULL,
  grade INT NOT NULL,
  score INT NOT NULL,
  PRIMARY KEY(id)
) Engine=INNODB DEFAULT CHARSET=UTF8;

-- 插入初始数据:
INSERT INTO students (name, gender, grade, score) VALUES ('小明', 1, 1, 88);
INSERT INTO students (name, gender, grade, score) VALUES ('小红', 1, 1, 95);
INSERT INTO students (name, gender, grade, score) VALUES ('小军', 0, 1, 93);
INSERT INTO students (name, gender, grade, score) VALUES ('小白', 0, 1, 100);
INSERT INTO students (name, gender, grade, score) VALUES ('小牛', 1, 2, 96);
INSERT INTO students (name, gender, grade, score) VALUES ('小兵', 1, 2, 99);
INSERT INTO students (name, gender, grade, score) VALUES ('小强', 0, 2, 86);
INSERT INTO students (name, gender, grade, score) VALUES ('小乔', 0, 2, 79);
INSERT INTO students (name, gender, grade, score) VALUES ('小青', 1, 3, 85);
INSERT INTO students (name, gender, grade, score) VALUES ('小王', 1, 3, 90);
INSERT INTO students (name, gender, grade, score) VALUES ('小林', 0, 3, 91);
INSERT INTO students (name, gender, grade, score) VALUES ('小贝', 0, 3, 77);
```

直接复制上面的 sql 代码到 Navicat 或者 DataGrip 并运行即可。

## JDBC 连接

我们需要先了解什么是 Connection，即数据库连接。

如果我们需要连接数据库，则需要先准备一个所谓的连接字符串，就是包含了 URL、用户名和口令的字符串，才能连接到数据库。

对于上面我们创建的数据库，我使用本地的 PHPStudy，则 URL 为：

```txt
jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8
```

那么，代码中我们可以书写：

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class MyTest {
    public static void main(String[] args) throws SQLException {
        String JDBC_URL = "jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8";
        String JDBC_USER = "learn";
        String JDBC_PASSWORD = "learnpassword";

        // 获取连接
        Connection connection = DriverManager.getConnection(JDBC_URL, JDBC_USER, JDBC_PASSWORD);

        // 可以访问数据库
        // TODO Here

        // 最后记得关闭连接
        connection.close();
    }
}
```

这里最重要的就是最后记得释放资源，JDBC 连接是一种昂贵的资源。

所以我们也可以使用另外一种连接方式：

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class MyTest {
    public static void main(String[] args) throws SQLException {
        String JDBC_URL = "jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8";
        String JDBC_USER = "learn";
        String JDBC_PASSWORD = "learnpassword";

        // try 后会自动释放数据库连接
        try (Connection connection = DriverManager.getConnection(JDBC_URL, JDBC_USER, JDBC_PASSWORD)) {
            // TODO Here 操作数据库
        }
    }
}
```

## 查询数据库

既然连接到数据库了，那么就可以开始查询数据了，这里分为如下几步：

1. 通过 Connection 提供的 createStatement 创建一个 Statement 对象，用来执行查询
2. 执行 Statement 的 executeQuery 并传入 SQL 语句，执行查询并返回结果，使用 ResultSet 接收结果
3. 反复调用 ResultSet 的 next 方法，读取每一行结果。

完整的查询代码如下：

```java
import java.sql.*;

public class MyTest {
    public static void main(String[] args) throws SQLException {
        String JDBC_URL = "jdbc:mysql://localhost:3306/learnjdbc?useSSL=false&characterEncoding=utf8";
        String JDBC_USER = "learn";
        String JDBC_PASSWORD = "learnpassword";

        // try 后会自动释放数据库连接
        try (Connection connection = DriverManager.getConnection(JDBC_URL, JDBC_USER, JDBC_PASSWORD)) {
            try (Statement stmt = connection.createStatement()) {
                try (ResultSet rs = stmt.executeQuery("SELECT id, grade, name, gender FROM students WHERE gender=1")) {
                    while (rs.next()) {
                        // 索引从1开始
                        long id = rs.getLong(1);
                        long grade = rs.getLong(2);
                        String name = rs.getString(3);
                        int gender = rs.getInt(4);

                        System.out.println(id + " " + grade + " " + name + " " + gender);
                    }
                }
            }
        }

        /* 输出如下
         * 1 1 小明 1
         * 2 1 小红 1
         * 5 2 小牛 1
         * 6 2 小兵 1
         * 9 3 小青 1
         * 10 3 小王 1
         */
    }
}
```

留意以下注意点：

- Statement 和 ResultSet 也是需要关闭的资源，所以还是可以嵌套 try 确保及时关闭
- next 方法用于判断是否还有下一行记录，有的话，自动移动到下一行
- ResultSet 获取列的时候，索引从 1 开始
- 必须根据 SELECT 的对应位置来调用对应的方法，填入对应的索引，否则类型不对会报错

## SQL 注入

使用 Statement 拼接字符串非常容易引发 SQL 注入问题，比如下面这种：

```java
User login(String name, String pass) {
    // ...
    stmt.executeQuery("SELECT * FROM user WHERE login='" + name + "' AND pass='" + pass + "'");
    // ...
}
```

这里如果都直接用用户传递的，那么肯定存在注入问题。

为了避免 SQL 注入，我们可以针对所有字符串进行转义，但是太麻烦了，不建议；所以还有一个办法就是 PreparedStatement，它使用 `?` 作为占位符，这样可以保证 SQL 语句一样，只是占位符不同。

这个东西经常用来防止 SQL 注入：

```java
User login(String name, String pass) {
    // ...
    String sql = "SELECT * FROM user WHERE login=? AND pass=?";
    PreparedStatement ps = conn.prepareStatement(sql);
    ps.setObject(1, name);
    ps.setObject(2, pass);
    // ...
}
```

这里的 set 就是对对应的位置填入参数，只要在实际开发中替换为用户的输入即可。

> [!warning]
> 使用 Java 操作数据库，必须使用 PreparedStatement，严禁通过任何参数拼接字符串！

## 数据类型

使用 JDBC 的时候，我们需要在 Java 数据类型和 SQL 数据类型之间转换，这里有一系列的转换关系：

|SQL 数据类型|Java 数据类型|
| -------------| ------------------------|
|BIT, BOOL|boolean|
|INTEGER|int|
|BIGINT|long|
|REAL|float|
|FLOAT, DOUBLE|double|
|CHAR, VARCHAR|String|
|DECIMAL|BigDecimal|
|DATE|java.sql.Date, LocalDate|
|TIME|java.sql.Time, LocalTime|

其实和之前学过的差不多，记忆一下就好。
