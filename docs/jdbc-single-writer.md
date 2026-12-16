# 复用一条 JDBC 写连接

SQLite 同一时刻只允许一个写事务。频繁写入短记录时，可以让多个请求共享一个 `JdbcSingleWriter`，而不是每次写入都重新打开数据库。它只在首次 `execute` 时打开连接，不创建连接池、后台线程或异步队列。`execute` 在调用线程上执行，返回时本次回调已经结束。

只对同一个 writer 的调用串行化。其他 writer、独立连接和其他进程仍可能竞争数据库锁。查询请使用独立连接；需要并行写入不同数据库或长时间占用连接的任务不适合共用同一个 writer。

## 准备依赖

沿用[分块读写示例的 Maven 依赖](./jdbc-zlib-chunks.md#添加依赖)，包括应用自己引入的 SQLite JDBC 驱动。请使用包含 [java-db `36b7807`](https://github.com/io-nexus/java-db/tree/36b78075b8bb84d9e0535a778ec5d32e6c4e0323) 的源码，早期的 1.6.3 包不含这个类。用 JDK 8 在该源码根目录执行：

```bash
mvn install -Dgpg.skip '-Dtest=JdbcSingleWriterTest,JdbcZlibChunksTest'
```

## 连续写入两条记录

保存为 `WriterExample.java`。示例用临时数据库确认关闭后可以重新打开并读到两条记录。实际服务把 writer 放在服务实例中，在服务结束时关闭，不要为每个请求创建一个。

```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.Statement;
import nexus.io.db.utils.JdbcSingleWriter;

public class WriterExample {
  public static void main(String[] args) throws Exception {
    Class.forName("org.sqlite.JDBC");
    Path file = Files.createTempFile("events-", ".db");
    String url = "jdbc:sqlite:" + file;
    try {
      try (JdbcSingleWriter writer = new JdbcSingleWriter(() -> DriverManager.getConnection(url))) {
        writer.execute(c -> {
          try (Statement sql = c.createStatement()) {
            sql.execute("CREATE TABLE events (message TEXT NOT NULL)");
          }
        });
        for (String message : new String[] {"first", "second"}) {
          writer.execute(c -> {
            try (PreparedStatement insert = c.prepareStatement("INSERT INTO events VALUES (?)")) {
              insert.setString(1, message);
              insert.executeUpdate();
            }
          });
        }
      }
      try (Connection c = DriverManager.getConnection(url); Statement sql = c.createStatement();
          ResultSet rows = sql.executeQuery("SELECT count(*) FROM events")) {
        if (!rows.next() || rows.getInt(1) != 2) throw new AssertionError();
        System.out.println("OK: 2 records");
      }
    } finally {
      Files.deleteIfExists(file);
    }
  }
}
```

## 事务和失败处理

工厂每次必须提供一条专用且启用自动提交的连接。单条 SQL 可直接执行；若主记录和[压缩分块](./jdbc-zlib-chunks.md)必须一起保存，在同一个回调里调用 `setAutoCommit(false)`，所有写入成功后依次执行 `commit()`、`setAutoCommit(true)`。**不要在 `finally` 中无条件恢复自动提交**，切换模式可能提交尚未完成的事务。

让异常离开回调。回调失败或返回时没有恢复自动提交，writer 会尝试回滚未结束的 JDBC 事务，关闭并丢弃连接，下次调用重新建立连接。回滚无法撤销已提交的写入。发生异常时，调用者未必知道提交是否成功，因此 writer 不会自动重放 SQL。业务需要重试时，应先通过业务键判断是否已经写入。

回调负责关闭语句和结果集，不要关闭、保存或跨线程传递连接，不要修改持久会话设置，也不要在回调中嵌套调用同一个 writer 的 `execute` 或 `close`。网络请求、序列化和日志文件读写尽量放在回调外。`close()` 等待正在执行的回调结束，之后再写会抛出 `IllegalStateException`。

SQLite 使用 WAL 模式时，仍有连接打开就可能有已提交的数据留在 `-wal` 文件中。在线备份请使用 SQLite 的备份接口或 `.backup`，不能只复制主数据库文件。
