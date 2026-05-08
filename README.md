# 项目说明

这是一个面向代码仓库的本地 AI 编码代理项目。它的目标不是替代开发流程，而是把重复、耗时、可并行的工作交给代理执行，让你把精力放在设计和决策上。

> 说明：本文档以本仓库当前的二进制命令 `kwaak` 为例。如果你已经将重构版本改名，请把文中的命令替换为你的实际命令。

## 目录

- [项目简介](#项目简介)
- [主要能力](#主要能力)
- [与其他工具的区别](#与其他工具的区别)
- [快速开始](#快速开始)
  - [环境要求](#环境要求)
  - [安装](#安装)
  - [初始化](#初始化)
  - [启动](#启动)
- [工作方式](#工作方式)
- [配置说明](#配置说明)
  - [通用配置](#通用配置)
  - [命令配置](#命令配置)
  - [密钥管理](#密钥管理)
  - [Docker 与 GitHub 配置](#docker-与-github-配置)
  - [LLM 配置](#llm-配置)
  - [重试配置](#重试配置)
  - [其他配置](#其他配置)
- [常见问题](#常见问题)
- [贡献](#贡献)
- [许可证](#许可证)

## 项目简介

本项目提供一个类似聊天终端的交互界面，允许你在本地仓库上运行多个自治 AI 代理。代理可以读取代码、执行命令、修改文件、运行测试、生成补丁，甚至创建拉取请求。

项目支持使用你自己的 API Key，也支持通过本地模型接入。代码执行默认在 Docker 沙箱中完成，尽量降低对宿主机的影响。

![demo](./images/demo.gif)

## 主要能力

- 支持多个代理并行执行
- 终端式聊天交互
- 基于 Rust 实现，启动和执行速度较快
- 代理可以读取上下文、调用工具、修改代码
- 支持查看、拉取和生成代码变更
- 默认通过 Docker 执行命令，降低风险
- 可接入 OpenAI、Anthropic、Ollama、Azure、OpenRouter 等模型
- 适用于 Python、TypeScript/JavaScript、Go、Java、Ruby、Solidity、C、C++、Rust 等项目

## 与其他工具的区别

本项目的重点是“把工作交给代理”。很多工具是辅助你在编辑器里更快完成任务，而这里更偏向批量处理任务、并行推进工作、自动执行可验证步骤。

## 快速开始

### 环境要求

- Docker
- 一个可用的 LLM API Key，或可用的本地模型
- 如果需要创建拉取请求、搜索 GitHub 代码或自动推送，还需要 GitHub Token

### 安装

可以通过以下任一方式安装：

```bash
brew install <your-tap>/kwaak
```

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://<your-domain>/kwaak-installer.sh | sh
```

```bash
cargo binstall kwaak
```

```bash
cargo install kwaak
```

Arch Linux 用户也可以通过 `pacman` 安装：

```bash
pacman -S kwaak
```

### 初始化

进入你的项目目录后执行：

```bash
kwaak init
```

初始化流程会引导你生成配置文件。你也可以直接编辑 `kwaak.toml`，并使用 `kwaak.local.toml` 覆盖本地差异配置。

密钥可以使用以下前缀读取：

- `env:` 从环境变量读取
- `text:` 直接写入文本值
- `file:` 从文件读取

### 启动

在项目根目录运行：

```bash
kwaak
```

首次启动会对代码库建立索引，仓库较大时需要一点时间。完成后，后续启动会快很多。

常用快捷键：

- `Ctrl-S`：发送当前消息
- `Ctrl-X`：退出当前代理
- `Ctrl-Q`：退出程序
- `Ctrl-N`：创建新代理
- `Page Up`：上滚聊天记录
- `Page Down`：下滚聊天记录
- `Tab`：切换代理

还可以使用斜杠命令，输入 `/help` 查看可用命令。

## 工作方式

程序启动后会先为代码库建立索引，并把索引用于上下文检索。随后你可以在终端里像聊天一样给代理发任务。

当你发起一个任务时，当前分支的代码会被复制到临时 Docker 容器中，代理在容器里执行命令和修改操作。任务完成后，系统可以按配置执行格式化、测试、提交和推送，也可以生成拉取请求。

默认编辑模式是基于补丁的，只发送变更行，这通常更省 token，也更高效。如果遇到问题，可以切换为 `whole` 或 `line` 模式。

## 配置说明

本项目支持按任务拆分不同的模型配置，例如索引、查询和嵌入可以使用不同模型。配置文件位于项目根目录的 `kwaak.toml`，可由 `kwaak.local.toml` 和环境变量覆盖。

### 通用配置

- `project_name`：默认使用当前目录名
- `language`：项目语言，例如 Rust、Go、Python、JavaScript

### 命令配置

建议显式配置测试、覆盖率和格式化命令，这会明显改善代理的执行效果。

- `test`：测试命令，例如 `cargo test`
- `coverage`：覆盖率命令，例如 `cargo llvm-cov --summary-only`
- `lint_and_fix`：静态检查并自动修复命令，例如 `cargo clippy --fix --allow-dirty; cargo fmt`

### 密钥管理

API Key 和 Token 可以通过环境变量、配置文件文本值或文件路径注入，适合不同团队的本地环境。

### Docker 与 GitHub 配置

- `docker.dockerfile`、`docker.context`：Dockerfile 和构建上下文路径
- `github.repository`、`github.main_branch`、`github.owner`、`github.token`：GitHub 仓库信息和访问令牌

### LLM 配置

支持的提供商包括：

- OpenAI
- Ollama
- Anthropic
- Azure OpenAI
- OpenRouter

可以为索引、查询和嵌入分别配置不同模型。建议按你的任务规模和成本目标做拆分，不要默认使用同一组模型。

### 重试配置

网络调用支持指数退避重试。可以通过 `backoff` 段配置初始间隔、倍增系数、随机因子和最大累计时间。

### 其他配置

- `agent_custom_constraints`：额外的系统级约束
- `cache_dir`、`log_dir`：缓存和日志目录
- `indexing_concurrency`：索引并发数
- `indexing_batch_size`：索引批大小
- `endless_mode`：持续运行模式，主要用于调试和评估
- `otel_enabled`：开启 OpenTelemetry
- `tool_executor`：工具执行器，默认是 `docker`
- `tavily_api_key`：启用 Tavily 网页搜索
- `agent_edit_mode`：编辑模式，默认 `patch`
- `git.auto_push_remote`：完成后自动推送
- `git.auto_commit_disabled`：禁用自动提交
- `tools`：按名称启用或禁用工具
- `ui.hide_header`：隐藏顶部标题
- `num_completions_for_summary`：汇总前的完成次数
- `git.agent_user_name`、`git.agent_user_email`：代理提交时使用的姓名和邮箱

## 常见问题

**问：代理经常失败或输出异常怎么办？**  
答：先检查模型额度是否足够，再尝试切换编辑模式。对代码代理来说，过低的 token 限制很容易导致任务中断。

**问：为什么会觉得很慢？**  
答：优先给 Docker 更多资源，尤其是在 Docker Desktop 中。仓库很大时，首次索引也会占用时间。

**问：聊天过程中出错会丢进度吗？**  
答：如果开启了自动提交或推送，通常可以从提交记录恢复。建议保留自动提交能力，或者至少保留补丁文件。

**问：Docker 套接字报错怎么办？**  
答：检查 Docker Desktop 是否启用了默认套接字，并确认宿主机权限正常。

**问：不同开发者本地配置不一致怎么办？**  
答：使用 `kwaak.local.toml` 并加入 `.gitignore`，或者通过环境变量覆盖配置。

## 贡献

如果你要继续扩展这个重构版本，建议先补齐：

- 文档
- 测试
- 评估用例
- 基准测试

代码变更后，尽量同步更新配置说明和使用示例，避免文档漂移。

## 许可证

请根据你自己的重构项目选择并维护许可证文件。若仓库仍沿用原许可证，请在根目录保留对应文件并在此处说明。
