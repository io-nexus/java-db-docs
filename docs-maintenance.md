# 文档维护记录

## 2026-12-17：在单写连接外预压缩

- `docs/jdbc-zlib-chunks.md` 补充 `JdbcZlibChunks.stage` 的事务边界、尾块借用期限、并发和输入大小限制，说明早期同版本制品不包含该方法。
- `pnpm run docs:build` 通过。提取新示例并合入页面的 `ChunkExample`，用 JDK 8、当前 java-db 和 SQLite JDBC 3.46.1.0 运行得到 `OK: 150000 bytes`。HTML、单页 Markdown、`llms-full.txt` 和 AI 分段均包含 `stage` 与 `writeTo`。

## 2026-12-17：本地 SQLite 压缩尾块

- 按 [java-db `ffae397`](https://github.com/io-nexus/java-db/commit/ffae397de7ed81d8ec847a33ad6c31c01979e816) 补充 `docs/jdbc-zlib-chunks.md`。说明四参数 `inserts` 对应的 SQL、可信本地驱动与专用缓冲区要求，以及同版本旧制品的区别。原三参数示例不变。
- `pnpm run docs:build` 通过。从正文提取两种写法，用 JDK 8、java-db 和 SQLite JDBC 3.46.1.0 分别编译运行，逐字节对照均输出 `OK: 150000 bytes`。构建 HTML、单页 Markdown、`llms-full.txt` 和 AI 分段均含新增绑定及 SQL。

## 2026-12-16：JDBC 单写连接

- 对照 [java-db `36b7807`](https://github.com/io-nexus/java-db/commit/36b78075b8bb84d9e0535a778ec5d32e6c4e0323) 新增 `docs/jdbc-single-writer.md`，说明串行范围、事务失败、关闭和 WAL 备份。从首页、静态侧栏和查询资源页链接到教程。注明早期 1.6.3 制品不含此类。
- 直接提取教程里的 `WriterExample.java`，用 JDK 8 和代理实装的 java-db、SQLite JDBC 运行，输出 `OK: 2 records`。`pnpm run docs:build` 通过；检查了构建 HTML 的示例代码、三个正文锚点、依赖链接和导航，以及站点地图、两份 LLM 文本、AI 索引、分段和单页 Markdown。

## 2026-12-16：java-db 1.6.3 与 JDBC 分块读写

- 按 [java-db `7f5cffb`](https://github.com/io-nexus/java-db/commit/7f5cffb59f847f37e18ee256feddd09188a644ef) 更新快速开始、入门、数据源和 Enjoy 示例的 Maven 版本。新增 `docs/jdbc-zlib-chunks.md`，从首页、侧栏、快速开始和查询资源页链接到教程。保留本站现有的扁平路径和静态侧栏。
- 从教程直接提取 `ChunkExample.java`，用 JDK 8 编译并运行。SQLite 内存库写入后逐字节比较通过，输出 `OK: 150000 bytes`。五页 Maven 示例的 XML、版本号和渲染后的代码块均已核对。
- `pnpm install --frozen-lockfile --ignore-scripts`、`pnpm run docs:build` 通过。仓库没有 `docs:check` 脚本，改用 HTML 解析检查构建产物。40 页的 278 个二、三级标题锚点及新增导航通过，站点地图、`llms.txt`、`llms-full.txt`、AI 索引、单页 Markdown 和新页的 5 个分段均包含新内容。
- 全站链接检查另发现 3 条已有的首页图片直链未命中构建产物：`assets/image.png`、`assets/image-1.png`、`assets/image-2.png`。这些链接在更新前已存在，构建时图片文件名会带哈希。本次未改动这些链接。
