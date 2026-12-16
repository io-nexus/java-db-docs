# 文档维护记录

## 2026-12-16：java-db 1.6.3 与 JDBC 分块读写

- 按 [java-db `7f5cffb`](https://github.com/io-nexus/java-db/commit/7f5cffb59f847f37e18ee256feddd09188a644ef) 更新快速开始、入门、数据源和 Enjoy 示例的 Maven 版本。新增 `docs/jdbc-zlib-chunks.md`，从首页、侧栏、快速开始和查询资源页链接到教程。保留本站现有的扁平路径和静态侧栏。
- 从教程直接提取 `ChunkExample.java`，用 JDK 8 编译并运行。SQLite 内存库写入后逐字节比较通过，输出 `OK: 150000 bytes`。五页 Maven 示例的 XML、版本号和渲染后的代码块均已核对。
- `pnpm install --frozen-lockfile --ignore-scripts`、`pnpm run docs:build` 通过。仓库没有 `docs:check` 脚本，改用 HTML 解析检查构建产物。40 页的 278 个二、三级标题锚点及新增导航通过，站点地图、`llms.txt`、`llms-full.txt`、AI 索引、单页 Markdown 和新页的 5 个分段均包含新内容。
- 全站链接检查另发现 3 条已有的首页图片直链未命中构建产物：`assets/image.png`、`assets/image-1.png`、`assets/image-2.png`。这些链接在更新前已存在，构建时图片文件名会带哈希。本次未改动这些链接。
