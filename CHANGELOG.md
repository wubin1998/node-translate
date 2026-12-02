# Changelog

本项目遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [2.0.0] - 2026-12-02

### Changed

- 移除已失效的有道翻译开放 API，改为调用本地 llama.cpp 的 OpenAI 兼容接口 `/v1/chat/completions`
- 重写 `lib/index`：加入参数解析、语言自动检测、超时与错误处理
- 翻译请求默认发送到 `http://127.0.0.1:8080`，不再依赖在线服务
- 输出改为编号列表，每次返回 1-3 个候选译文
- `package.json` 版本升级到 `2.0.0`，要求 Node.js >= 14

### Added

- 支持中译英和英译中，自动检测源语言
- 支持 `--to`、`--source`、`--endpoint`、`--model`、`--api-key`、`--timeout` 参数
- 支持 `LLAMA_SERVER_URL`、`LLAMA_MODEL`、`LLAMA_API_KEY`、`LLAMA_TIMEOUT` 环境变量
- 支持管道和文件输入，例如 `cat article.txt | tran --to en`
- 提示词注入防护：用户输入使用随机标签包裹，问题或命令只翻译不执行
- 输出语言校验与自动纠错重试，避免把模型的对话回答当成翻译结果
- 译文清理：去除编号、列表符号、标签和重复项
- `npm run link` / `npm run unlink` 脚本，方便注册和移除全局命令
- 完整的安装、使用、卸载、安全说明和常见问题文档
- 新增 `CHANGELOG.md`

### Removed

- 有道翻译 API 及内置的失效 API Key
- 旧版依赖的 `querystring` 拼 URL 逻辑
- 旧版 `data.web` 结果解析

## [1.0.0]

- 初始版本：基于有道开放 API 的命令行翻译工具
