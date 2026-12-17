# JDBC 分块压缩与读取

从 java-db **1.6.3** 起，`nexus.io.db.utils.JdbcZlibChunks` 可以把一个输入流压缩后写入多行 BLOB（二进制大对象），再按顺序解压到输出流。适合需要完整保存、通常整份读取的日志、长文本或文件。若要单独查询一行的内容，或从文件中间随机读取，这种格式并不合适：**同一份数据的所有行合起来才是一个 zlib 流**。

已有 JDBC 连接即可使用，不需要启动 ActiveRecord、`Lite` 或连接池。表名、业务键和事务由应用决定。

## 添加依赖

示例使用 SQLite 内存库。`sqlite-jdbc` 在 java-db 项目中只用于测试，运行示例的应用需要自行引入驱动。

```xml
<dependencies>
  <dependency>
    <groupId>nexus.io</groupId>
    <artifactId>java-db</artifactId>
    <version>1.6.3</version>
  </dependency>
  <dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.46.1.0</version>
  </dependency>
</dependencies>
```

如果 Maven 还不能解析 `nexus.io:java-db:1.6.3`，或已有同版本制品缺少四参数 `inserts`，在 [java-db 1.6.3 源码](https://github.com/io-nexus/java-db/tree/ffae397de7ed81d8ec847a33ad6c31c01979e816)根目录用 JDK 8 执行以下命令，再回到应用项目构建：

```bash
mvn install -Dgpg.skip -Dtest=JdbcZlibChunksTest
```

## 在 SQLite 内存库中写入并读回

把以下代码保存为 `ChunkExample.java`，在引入上述依赖的项目里运行 `main`。示例只在当前连接的内存库中建表。用固定种子生成 150,000 字节数据，让压缩结果跨越多个 64 KiB 块；读回后逐字节比较，成功时输出 `OK: 150000 bytes`。

```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Arrays;
import java.util.Random;
import nexus.io.db.utils.JdbcZlibChunks;

public class ChunkExample {
  static void copy(InputStream in, OutputStream out) throws IOException {
    byte[] buffer = new byte[8192];
    int n;
    while ((n = in.read(buffer)) != -1) out.write(buffer, 0, n);
  }

  static void save(Connection db, String id, InputStream source)
      throws SQLException, IOException {
    String sql = "INSERT INTO parts(id, seq, data) VALUES (?, ?, ?)";
    try (PreparedStatement insert = db.prepareStatement(sql)) {
      insert.setString(1, id);
      OutputStream rows = JdbcZlibChunks.inserts(insert, 2, 3);
      try (OutputStream out = JdbcZlibChunks.deflate(rows, new byte[65536])) {
        copy(source, out);
      }
    }
  }

  static void load(Connection db, String id, OutputStream destination)
      throws SQLException, IOException {
    String sql = "SELECT seq, data FROM parts WHERE id = ? ORDER BY seq";
    try (PreparedStatement query = db.prepareStatement(sql)) {
      query.setString(1, id);
      try (ResultSet rows = query.executeQuery();
           InputStream in = JdbcZlibChunks.inflate(rows)) {
        copy(in, destination);
      }
    }
  }

  public static void main(String[] args) throws Exception {
    byte[] original = new byte[150000];
    new Random(42).nextBytes(original);
    try (Connection db = DriverManager.getConnection("jdbc:sqlite::memory:")) {
      try (Statement sql = db.createStatement()) {
        sql.execute("CREATE TABLE parts(id TEXT NOT NULL, seq INTEGER NOT NULL, "
            + "data BLOB NOT NULL, PRIMARY KEY(id, seq))");
      }
      db.setAutoCommit(false);
      try {
        save(db, "demo", new ByteArrayInputStream(original));
        db.commit();
      } catch (Exception failure) {
        db.rollback();
        throw failure;
      }

      ByteArrayOutputStream restored = new ByteArrayOutputStream();
      load(db, "demo", restored);
      if (!Arrays.equals(original, restored.toByteArray())) {
        throw new AssertionError("Content mismatch");
      }
      System.out.println("OK: " + restored.size() + " bytes");
    }
  }
}
```

这里保留两份完整数据是为了比较。处理大文件时，把文件输入流传给 `save`，把文件输出流传给 `load`，由调用方关闭这两个流。处理文本时，在流的边界明确指定 UTF-8，不要将压缩后的 BLOB 转成字符串。

## 写入：先关闭压缩流，再提交事务

1. `inserts(insert, 2, 3)` 中的 `2`、`3` 是从 1 开始的 SQL 参数位置，分别绑定序号和压缩字节。第一项业务键 `id` 由应用提前绑定。每次创建新的 `inserts` 流，序号从 **0** 开始。每次非空写入同步插入一行。
2. `deflate` 借用传入的非空缓冲区。示例中，除最后一块外，每行保存 65,536 个**压缩后**的字节。这不是原文长度上限。直到压缩流关闭后才能复用缓冲区。
3. `save` 返回前，`try` 语句会关闭压缩流并写完尾块。不要在流尚未关闭时提交。若还有主记录，应与所有分块共用同一连接和事务；写入或关闭失败时一起回滚。示例使用 `INSERT`，不会自动覆盖已有的 `id`。

## 本地 SQLite：避免大尾块的数组复制

普通三参数版只把有效字节交给驱动。较新的 `inserts(insert, 2, 3, 4)` 还绑定有效字节数，适合在**可信本地 SQLite 和专用缓冲区**中减少大尾块的 Java 数组复制。某些早期 1.6.3 制品没有此重载，请先从包含该方法的源码安装。不要用于远程数据库、记录绑定内容的驱动或可能夹带其他请求数据的缓冲区：驱动可能看到整个数组，而不仅是最终保存的字节。

将上面 `save` 方法内的 SQL 和绑定一起替换。`?3` 是 BLOB，`?4` 是有效字节数，重复引用的 `?3` 只绑定一次。完整数组直接保存，未写满时由 SQLite 截取有效前缀。**不要只改 Java 调用而沿用原 SQL。**

```java
String sql = "INSERT INTO parts(id, seq, data) VALUES(?1,?2,"
    + "CASE WHEN length(?3)=?4 THEN ?3 ELSE substr(?3,1,?4) END)";
try (PreparedStatement insert = db.prepareStatement(sql)) {
  insert.setString(1, id);
  OutputStream rows = JdbcZlibChunks.inserts(insert, 2, 3, 4);
  try (OutputStream out = JdbcZlibChunks.deflate(rows, new byte[65536])) {
    copy(source, out);
  }
}
```

对于这里的 64 KiB 缓冲区，偏移为零、长度至少 8 KiB 的尾块可直接绑定原数组。小尾块或非零偏移仍使用精确长度的副本。分块序号、存储格式和读取方法不变，无需迁移历史记录。

## 单写连接：在获取写锁前压缩

多个线程共用 [JdbcSingleWriter](./jdbc-single-writer) 时，如果在 `execute` 内压缩正文，其他写入就得等压缩结束。对**大小和同时处理数量都有上限**的数据，可以先调用 `JdbcZlibChunks.stage`。它在当前线程完成压缩，不开启事务，也不执行 SQL。`writeTo` 才把各块交给 `inserts`。如果读取源数据失败，`stage` 会直接抛出异常。

此方法需要包含 `JdbcZlibChunks.stage` 的新版源码（`src/main/java/nexus/io/db/utils/JdbcZlibChunks.java`）；上文链接的 `ffae397` 及更早的 1.6.3 制品没有该方法。请在包含它的 java-db 源码根目录用 JDK 8 执行 `mvn install -Dgpg.skip -Dtest=JdbcZlibChunksTest,JdbcSingleWriterTest`。

在上面的 `ChunkExample.main` 中，将 `db.setAutoCommit(false);` 到 `catch` 块结束的部分替换为以下代码。若使用单写连接，把 `stage` 放在 `writer.execute` 之前，把事务和 `writeTo` 放在回调内。

```java
byte[] scratch = new byte[65536];
JdbcZlibChunks.Writer staged = JdbcZlibChunks.stage(scratch, out -> out.write(original));
db.setAutoCommit(false);
try {
  try (PreparedStatement insert = db.prepareStatement("INSERT INTO parts VALUES (?,?,?)")) {
    insert.setString(1, "demo");
    staged.writeTo(JdbcZlibChunks.inserts(insert, 2, 3));
  }
  db.commit();
  db.setAutoCommit(true);
} catch (Exception failure) {
  db.rollback();
  throw failure;
}
```

每个完整压缩块会留一份内存副本，最后一个未写满的块直接借用 `scratch`。**直到写完都不能覆盖、归还或共享这个数组**。缓冲区大小只决定分块大小，不限制总内存。对大文件、未知长度的流或并发过多的情况，用前面的 `deflate` 直接写库，不要把所有压缩结果排队留在内存中。

## 读取：读到末尾才能验证完整性

`inflate(rows)` 接收**尚未调用 `next()`** 的结果集。查询只返回一组数据，第一列是序号、第二列是 BLOB，并按序号升序排列。保持结果集打开，直到输入流读取完毕并关闭。工具不会替调用方关闭 JDBC 资源。

读取时遇到缺号、空块、截断、损坏的 zlib 数据或流结束后的多余数据会抛出 `IOException`。没有查询到任何行也会报错，不能把它当成空文件；空文件经过压缩仍有合法的 zlib 数据。只读前缀就关闭流，不能证明剩余内容完整。若不允许留下部分文件，先写到临时文件，完整读到 `-1` 并关闭输出流后再替换目标文件。

实现见 [`JdbcZlibChunks.java` 第 22–131 行](https://github.com/io-nexus/java-db/blob/ffae397de7ed81d8ec847a33ad6c31c01979e816/src/main/java/nexus/io/db/utils/JdbcZlibChunks.java#L22-L131)。空输入、多行读写、损坏数据、有效前缀和回滚示例见 [`JdbcZlibChunksTest.java` 第 50–153 行](https://github.com/io-nexus/java-db/blob/ffae397de7ed81d8ec847a33ad6c31c01979e816/src/test/java/nexus/io/db/utils/JdbcZlibChunksTest.java#L50-L153)。
