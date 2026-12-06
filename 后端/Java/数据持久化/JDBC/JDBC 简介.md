使用 Java 程序访问数据库的时候，程序并不能直接通过 TCP 来访问数据库，而是通过 JDBC 来访问。

而 JDBC 接口则通过 JDBC 驱动来实现真正对数据库的访问。

例如我们需要访问 MySQL，则需要编写代码操作 JDBC；而 JDBC 是 Java 标准库自带的，所以可以直接写；而具体的 JDBC 驱动是由数据库厂商提供的。

因此，访问某个数据库，我们只需要引入对应的 JDBC 驱动，就可以通过 JDBC 接口来访问了。

```mermaid
graph TD
    subgraph Client_Environment [ ]
        App["Java App"]
        Interface["JDBC Interface"]
        Driver["JDBC Driver"]

        App --> Interface
        Interface --> Driver
    end

    DB["Database"]
    JDK["JDK"]
    Vendor["Vendor"]

    Driver --> DB
    JDK --> Interface
    Vendor --> Driver

    style Client_Environment fill:none,stroke-width:2px,stroke-dasharray: 5 5
```

Java 标准库自带的 JDBC 接口其实是定义了一组接口，而某个具体的 JDBC 驱动其实就是实现了这些接口的类。

一个复杂的 MySQL 的 JDBC 驱动就是一个 jar 包，本身也是纯 Java 写的；我们自己编写的代码只需要引用 Java 标准库提供的对应接口，然后间接的访问 MySQL 服务器，所有的复杂网络都被封装到 JDBC 驱动中，因此 Java 程序本身只需要引入一个 jar 包就可以运行 SQL 服务器了。
