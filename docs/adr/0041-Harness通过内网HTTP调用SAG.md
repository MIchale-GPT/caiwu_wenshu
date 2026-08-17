# Harness 通过内网 HTTP 调用 SAG

知识检索插件运行在 DeepSeek Harness 一侧，通过 Docker 内网调用 SAG 为 V2 提供的专用结构化 HTTP 接口。调用链为 `浏览器 → 产品后台 → Harness → 知识检索插件 → SAG 内部接口`。产品后台仍是浏览器和平台用户的唯一入口，后台服务之间可以在隔离的容器网络内直接通信。

Harness 不使用 SAG MCP，不直接读取 SAG 的 PostgreSQL 表，也不把 SAG 的 Python 实现复制或安装到 Harness 容器。SAG 内部地址和服务凭证通过 Docker 启动环境变量注入；该接口不经 Nginx 向浏览器或外部网络公开。

产品后台为问数任务生成不可由 Agent 修改的用户身份、角色和会话上下文，Harness 在插件调用时继续携带。SAG 接口返回适合 SQL 规划的结构化 JSON，并保留知识文档和章节引用；插件负责协议适配和稳定错误映射，不复制 SAG 的知识图谱、向量检索或实体解析实现。
