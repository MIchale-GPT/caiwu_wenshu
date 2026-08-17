# 前端静态部署与外置 Embedding 模型

智能问数平台的 Vue 前端在部署环境使用 Node 执行 `npm run build`，构建产物放入 Nginx 指定目录，由 Nginx 提供静态页面并转发 API；Web 不作为常驻 Docker 服务。产品后端、DeepSeek Harness、SAG API 与项目内置的 Embedding 服务分别以容器运行。Embedding 容器只包含服务代码，模型文件从宿主机目录或持久化卷只读挂载，模型路径必须显式配置且缺失时启动失败，不把模型写入 Git 或 Docker 镜像，也不在运行时隐式下载。这使前后端保持独立发布，并避免大模型文件污染应用制品。
