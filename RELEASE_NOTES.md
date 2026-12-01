# 2026-12-02 Python 版本发布

- 仅发布用户提供的 Python 源码，直接位于仓库根目录；不包含 Java 或 Web 前端。
- 将 README、说明文档、API 文档标题和 CLI 对外名称调整为 SmartMind。
- 保留模型 SDK、自定义 Agent 编排、RAG、记忆、Skills、MCP、评测和监控代码。
- 保留内部配置与模型提示词，排除凭据、数据库、日志、依赖环境和旧 Git 历史。
- 移除依赖未发布 Java/前端目录的 Web Compose 叠加文件，保留 Python 的 Docker Compose。
- Python 测试 165 项通过；本次不部署，不运行真实模型或性能测试。

原始来源和许可范围见 SOURCE_NOTICE.md；本次验证记录见 docs/verification/publication-20261202/。
