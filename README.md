# 智能问数平台 V2

本仓库用于建设智能问数平台 V2：保留 `sql-agent-loop` 的产品体验与固定业务能力，使用 DeepSeek Harness 作为 Agent Runtime，使用 SAG 管理和检索知识，通过受控只读 SQL 查询 PostgreSQL 业务数据，并复用现有 Vue/ECharts 展示结果。

## 当前阶段

需求访谈和架构决策已经完成，当前处于 PRD 确认与实施任务拆分阶段，尚未迁入产品代码。

## 文档入口

- [V2 产品需求文档](docs/spec/intelligent-data-agent-v2/PRD-智能问数平台V2.md)
- [统一业务术语](CONTEXT.md)
- [架构决策](docs/adr/)
- [Agent 工作约定](AGENTS.md)

## 安全提示

本仓库禁止提交 `.env`、数据库密码、模型密钥、业务数据库内容、用户上传文件、运行日志、知识向量数据和外置 Embedding 模型文件。
