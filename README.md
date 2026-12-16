# material_lib

素材库能力库：封装素材文件、类型、版本、标签与内容搜索，由 cyctron 以 `/material_lib` 暴露；
页面和插件不直连数据库与文件系统。

- MCP 服务规范：[`docs/mcp.md`](docs/mcp.md)（24 个工具、输入 / 输出 Schema、错误码与插件统一约定）
- 项目管理 / 设计文件 / 版本相关能力走 `workspace_lib`（`../workspace_lib/docs/mcp.md`）
- 构建：`cargo build --release` → `target/release/material_lib.dll`
