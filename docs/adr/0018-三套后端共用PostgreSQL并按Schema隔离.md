# 三套后端共用 PostgreSQL 并按 Schema 隔离

智能问数产品后台、DeepSeek Harness 和 SAG 的关系数据统一存放在 `sql-agent-loop` 所用的 PostgreSQL 数据库中，并由各服务在不同 schema 内维护自己的数据表和迁移记录。SAG 不再使用本地 LanceDB 作为生产向量库，而是在自己的 schema 中通过 `pgvector` 保存和检索知识向量。数据库连接和各自 schema 名称在 Docker 启动时通过环境变量指定，不依赖镜像内固定地址，也不允许在管理网页修改平台系统数据库凭据。该数据库只承载平台运行数据，与管理员在网页配置、供 SQL 查询插件访问的多个业务数据源严格区分。
