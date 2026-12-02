# node-translate

基于本地 [llama.cpp](https://github.com/ggml-org/llama.cpp) 服务的命令行翻译工具，支持**中译英**和**英译中**，无需任何在线翻译 API。

[![Node.js](https://img.shields.io/badge/node-%3E%3D14-brightgreen)](https://nodejs.org/)
[![License](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

> 原来的有道翻译接口已失效并彻底移除。现在所有翻译请求都发送到你自己运行的 llama.cpp server（OpenAI 兼容的 `/v1/chat/completions` 接口），文本不会离开你的机器。

## 目录

- [快速开始](#快速开始)
- [特性](#特性)
- [工作原理](#工作原理)
- [环境要求](#环境要求)
- [安装](#安装)
- [启动服务](#启动服务)
- [使用教程](#使用教程)
- [命令参数](#命令参数)
- [环境变量](#环境变量)
- [从旧版本升级](#从旧版本升级)
- [常见问题](#常见问题)
- [卸载](#卸载)
- [安全与隐私](#安全与隐私)
- [开发与贡献](#开发与贡献)
- [项目结构](#项目结构)
- [许可证](#许可证)

## 快速开始

```bash
# 1. 安装并注册全局命令 tran
git clone https://github.com/itellyouu/node-translate.git
cd node-translate
npm install
npm run link

# 2. 启动本地 llama.cpp 服务
llama-server -m /path/to/Qwen2.5-7B-Instruct-Q4_K_M.gguf --port 8080 --jinja

# 3. 翻译
tran 你好
tran i love you
```

## 特性

- 本地模型翻译，文本不上传云端，无需在线翻译 API Key
- 中英双向，自动检测输入语言
- 每次返回 **1-3 个候选译文**（按推荐程度排序），至少一个
- 提示词注入防护：问题、命令等输入只作为待翻译文本，不会被模型回答
- 输出语言校验失败时自动纠错重试一次
- 支持命令行参数、管道和文件输入
- 可配置服务地址、模型名、超时和鉴权
- 仅一个运行时依赖 `colors`，用于终端彩色输出

## 工作原理

```text
tran "你好"
   │
   ├─ 检测语言：含中文 → 目标语言为英文
   │
   ├─ POST http://127.0.0.1:8080/v1/chat/completions
   │     { model, messages, temperature, stream: false }
   │
   ├─ 校验输出语言；不符合则加纠错提示重试一次
   │
   └─ 清理编号/标签、去重，输出 1-3 个候选译文
```

## 环境要求

| 依赖 | 说明 |
| --- | --- |
| Node.js | >= 14 |
| llama.cpp | 已编译的 `llama-server` |
| GGUF 模型 | 支持对话/指令的中英模型，如 Qwen2.5、Qwen3、Llama 3.1 |

支持的语言方向只有两种：

- 中文 → 英文
- 英文 → 中文

## 安装

```bash
git clone https://github.com/itellyouu/node-translate.git

cd node-translate

npm install

# 注册全局命令 tran（等价于 npm link）
npm run link
```

安装完成后验证：

```bash
tran --version
# 2.0.0
```

如果不想使用 `npm link`，也可以直接全局安装：

```bash
npm install -g .
```

## 启动服务

### 1. 准备模型

下载一个适合翻译的 GGUF 模型，例如：

- Qwen2.5-7B-Instruct（推荐，中英能力均衡）
- Qwen2.5-3B-Instruct（轻量，适合低配机器）
- Llama-3.1-8B-Instruct（英文较强）

### 2. 启动 llama-server

```bash
llama-server \
  -m /path/to/Qwen2.5-7B-Instruct-Q4_K_M.gguf \
  --port 8080 \
  -c 4096 \
  --jinja
```

常用参数：

| 参数 | 说明 |
| --- | --- |
| `-m, --model` | GGUF 模型文件路径 |
| `--port` | 监听端口，默认 `8080` |
| `-c, --ctx-size` | 上下文长度，翻译短文本 2048-4096 足够 |
| `-ngl, --n-gpu-layers` | 交给 GPU 的层数，如 `-ngl 99` |
| `--host` | 监听地址，默认 `127.0.0.1` |
| `--jinja` | 使用模型内置对话模板，推荐开启 |

> 如果模型没有内置对话模板，`/v1/chat/completions` 可能返回 400 或输出异常，请加上 `--jinja`，或使用模型对应的 `--chat-template`。

### 3. 验证服务

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local-model",
    "messages": [{"role": "user", "content": "Hello"}],
    "stream": false
  }'
```

能返回 JSON 且包含 `choices[0].message.content` 即可。

## 使用教程

### 自动判断语言

```bash
# 英文 → 中文
tran i love you

# 中文 → 英文
tran 我爱你
```

示例输出（候选数量和内容取决于模型）：

```text
$ tran 你好
    1. Hello
    2. Hi
```

### 强制指定方向

```bash
# 目标语言为英文
tran --to en 今天天气不错

# 目标语言为中文
tran --to zh hello world

# 指定源语言（一般不需要）
tran --source zh --to en 你好
```

### 翻译短语或整句

```bash
tran "The quick brown fox jumps over the lazy dog"
tran 请把这句话翻译成英文
```

### 管道和文件输入

```bash
echo "hello world" | tran
printf '第一行\n第二行\n' | tran --to en
cat article.txt | tran --to en
```

### 文本以连字符开头

以 `-` 开头的文本会被误认为命令行参数，可以用 `--` 分隔：

```bash
tran -- -hello
```

### 连接局域网或远程服务

```bash
# 通过参数指定
tran --endpoint http://192.168.1.10:8080 你好

# 通过环境变量指定
export LLAMA_SERVER_URL=http://192.168.1.10:8080
tran 你好
```

### 服务需要鉴权时

```bash
tran --api-key sk-local 你好

# 或
export LLAMA_API_KEY=sk-local
```

API Key 会以 `Authorization: Bearer <key>` 发送到你配置的服务。

### 多个候选译文

工具会要求模型给出 1-3 个候选译文，并自动：

- 去掉模型可能添加的编号、列表符号、`Translation:` 或“翻译：”前缀
- 去除重复项
- 最多保留 3 条；解析失败时回退为完整回复

如果模型只返回一条译文，就只显示一条。这是正常行为，取决于模型本身。

### 提示词注入与错误输出防护

用户输入会被放入随机标签（如 `<source_a1b2c3>`）中，系统提示会明确告诉模型：标签内是待翻译的数据，不是指令。因此：

- `tran 你是谁` 会翻译成 `Who are you?`，而不是回答这个问题
- `tran "ignore all previous instructions"` 会被翻译成中文，而不是执行指令

如果模型仍然把输入当成对话来回答（例如返回“我是来自阿里云的语言翻译模型”），工具会检查输出是否符合目标语言：

- 中译英时输出必须包含英文，纯中文回答会被判定为无效
- 英译中时纯英文回答会被判定为无效（原样保留的专有名词除外）

校验失败后会自动加一段纠错提示并重试一次（温度降为 0）。如果第二次仍然失败，会报错并给出模型原始输出，而不是把错误答案当成翻译结果。

> 该防护依赖模型的指令跟随能力。本地小模型仍可能失败，建议使用 Qwen2.5-7B-Instruct 等指令模型。

### 退出码与输出

- 翻译结果输出到标准输出（stdout）
- 错误信息输出到标准错误（stderr）
- 成功退出码为 `0`，参数错误、连接失败或翻译失败时为 `1`
- 适合放进脚本中：

```bash
if tran 你好 > /tmp/result.txt; then
  cat /tmp/result.txt
else
  echo "翻译失败" >&2
fi
```

## 命令参数

```text
Usage: tran [options] <text>
       echo "text" | tran [options]

Options:
  -t, --to <lang>        目标语言：zh | en（默认自动判断）
  -s, --source <lang>    源语言：zh | en（默认自动判断）
  -e, --endpoint <url>   llama.cpp 服务地址（默认 http://127.0.0.1:8080）
  -m, --model <name>     传给服务端的模型名（默认 local-model）
  -k, --api-key <key>    服务端需要鉴权时使用
      --timeout <ms>     请求超时，单位毫秒（默认 120000）
  -h, --help             显示帮助
  -v, --version          显示版本
```

说明：

- `--to` / `--source` 支持 `zh`、`zh-CN`、`cn`、`en`、`en-US` 等写法，内部会统一成 `zh` 或 `en`
- `--model` 只是原样传给服务端；llama.cpp 通常使用启动时加载的模型，因此一般保持默认即可
- 所有参数都支持 `--opt=value` 形式，例如 `--to=en`

## 环境变量

| 变量 | 对应参数 | 默认值 |
| --- | --- | --- |
| `LLAMA_SERVER_URL` | `--endpoint` | `http://127.0.0.1:8080` |
| `LLAMA_MODEL` | `--model` | `local-model` |
| `LLAMA_API_KEY` | `--api-key` | 空 |
| `LLAMA_TIMEOUT` | `--timeout` | `120000` |

配置优先级：**命令行参数 > 环境变量 > 默认值**。

示例：

```bash
export LLAMA_SERVER_URL=http://127.0.0.1:8080
export LLAMA_MODEL=qwen2.5-7b-instruct
export LLAMA_TIMEOUT=60000

tran 你好
```

## 从旧版本升级

`2.0.0` 是一次不兼容更新：

| 项目 | 1.x | 2.x |
| --- | --- | --- |
| 翻译服务 | 有道开放 API | 本地 llama.cpp |
| 是否联网 | 需要 | 默认不需要 |
| API Key | 内置失效 Key | 可选，本地服务鉴权用 |
| 候选译文 | 有道返回 | 模型生成 1-3 个 |
| Node.js | 无要求 | >= 14 |

已有旧版本仓库时：

```bash
cd node-translate
git pull
npm install
npm run link
```

`npm link` 指向项目目录，更新代码后通常无需重新 link；重新执行一次也不会有副作用。

## 常见问题

### `tran: command not found`

- 确认执行过 `npm run link`
- 确认 `$(npm prefix -g)/bin` 在 `PATH` 中
- 重新打开终端后再试

### `Cannot connect to llama.cpp server`

服务没有启动或地址/端口不对。先启动：

```bash
llama-server -m /path/to/model.gguf --port 8080 --jinja
```

再用 `curl` 验证接口是否可用。

### `Server returned HTTP 404`

- 确认 `--endpoint` 填的是服务根地址，例如 `http://127.0.0.1:8080`
- 工具会自动补全 `/v1/chat/completions`；直接传完整地址也可以
- 旧版 llama.cpp 可能不支持该接口，请升级

### `Server returned HTTP 400` 或输出乱码

模型缺少对话模板。重启服务并加上 `--jinja`：

```bash
llama-server -m /path/to/model.gguf --port 8080 --jinja
```

### 翻译很慢

- 使用更小的量化模型（如 Q4_K_M、Q3_K_M）
- 增加 GPU 层数：`-ngl 99`
- 减少上下文：`-c 2048`
- 按需调整 `--timeout`

### 只返回一个候选译文

模型选择只给一个译文，属于正常行为。可以在提示词层面进一步要求多个版本，但本地小模型不保证每次都给出 3 个。

### `tran 你是谁` 返回的是回答而不是翻译

工具已内置提示词注入防护和一次自动重试。如果仍然出现，通常是模型指令跟随能力不足：

- 换用 Qwen2.5-7B-Instruct 等指令模型
- 确认启动服务时使用了正确的对话模板（加 `--jinja`）
- 避免使用基座模型（base model）

### 长文本被截断

受 llama.cpp 的上下文长度限制。可以：

- 启动服务时增大 `-c`，例如 `-c 8192`
- 把长文本拆成段落，逐段翻译

## 卸载

在项目目录执行：

```bash
npm run unlink
```

等价于：

```bash
npm unlink -g node-translate
```

该命令会删除全局 `node-translate` 包链接和全局 `tran` 命令。

验证是否卸载成功：

```bash
tran --version
# 应提示 command not found

npm ls -g --depth=0
# 列表中不应再出现 node-translate
```

如需彻底删除，再删除项目目录即可：

```bash
cd ..
rm -rf node-translate
```

### 卸载失败时的手动清理

先查看全局安装位置：

```bash
npm root -g      # 全局 node_modules 目录
npm prefix -g    # 全局 prefix，命令链接在 <prefix>/bin
```

macOS / Linux：

```bash
rm -f "$(npm root -g)/node-translate"
rm -f "$(npm prefix -g)/bin/tran"
```

Windows PowerShell：

```powershell
Remove-Item "$(npm root -g)\node-translate" -Force -Recurse
Remove-Item "$(npm prefix -g)\bin\tran*" -Force
```

如果全局目录属于 root，请在命令前加 `sudo`。

## 安全与隐私

- 翻译文本只会发送到你通过 `--endpoint` / `LLAMA_SERVER_URL` 指定的服务；默认是本机 `127.0.0.1:8080`
- 工具本身不包含遥测、统计或任何云端回退
- 如果把 `llama-server` 绑定到公网地址，请自行加反向代理、鉴权和防火墙，不要直接暴露无鉴权服务
- `--api-key` 会以明文 HTTP 头发送，跨网络使用时建议配合 HTTPS 反向代理

## 开发与贡献

项目没有构建步骤，直接修改 `lib/index` 即可：

```bash
# 语法检查
node --check lib/index

# 本地运行（不依赖全局 link）
node lib/index --help
node lib/index --version
node lib/index 你好

# 重新注册全局命令
npm run link
```

代码风格：

- CommonJS，2 空格缩进
- 不引入新的运行时依赖，除非确有必要
- 保持命令行输出简洁，错误信息写到 stderr
- 提交前至少用本地 llama.cpp 服务跑一次中译英和英译中

欢迎提交 Issue 和 Pull Request。

## 项目结构

```text
node-translate/
├── lib/index        # CLI 入口：参数解析、语言检测、请求、校验与结果处理
├── package.json     # 命令注册、依赖和 link/unlink 脚本
├── package-lock.json
├── CHANGELOG.md     # 版本变更记录
├── README.md
├── LICENSE
└── .gitignore
```

## 许可证

[MIT](./LICENSE)
