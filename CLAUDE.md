# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 提供本仓库的工作指引。

## 项目概述

Pi Agent Harness 是一个 TypeScript monorepo，用于构建可扩展的 AI 编程 agent 系统。包含以下包：

- **`packages/ai`** (`@earendil-works/pi-ai`): 统一多提供商 LLM API（OpenAI、Anthropic、Google、Bedrock、Mistral 等）
- **`packages/agent`** (`@earendil-works/pi-agent-core`): Agent 运行时——工具调用、状态管理、上下文压缩
- **`packages/coding-agent`** (`@earendil-works/pi-coding-agent`): 交互式编程 agent CLI，含会话管理、工具、扩展系统
- **`packages/tui`** (`@earendil-works/pi-tui`): 差分渲染终端 UI 库
- **`packages/web-ui`** (`@earendil-works/pi-web-ui`): AI 聊天界面 Web 组件

构建依赖顺序：tui → ai → agent → coding-agent → web-ui。所有包锁定同步版本号。

## 常用命令

```bash
npm install                    # 安装依赖
npm run build                  # 构建所有包（按上述顺序）
npm run check                  # Biome lint/格式化 + tsgo 类型检查 + 浏览器冒烟测试（需先 build）
./test.sh                      # 运行测试（清除 API key，跳过 LLM 相关测试）
./pi-test.sh                   # 从源码运行 pi CLI
./pi-test.sh --no-env          # 不带 API key 运行
```

运行单个测试（从包根目录执行，非仓库根目录）：
```bash
npx tsx ../../node_modules/vitest/dist/cli.js --run test/specific.test.ts
```

**注意**：`npm run check` 需要先执行 `npm run build`（web-ui 的 tsc 依赖已编译的 `.d.ts` 文件）。

## 架构

### 入口与流程

CLI 入口：`packages/coding-agent/src/cli.ts` → `main.ts` → `createAgentSessionRuntime()`。main 模块解析 CLI 参数，创建服务，委托给对应模式（Interactive/Print/RPC）。

### 核心抽象

- **扩展系统**：插件通过 `ExtensionFactory(pi: ExtensionAPI)` 注册，可添加工具、命令、快捷键、模型 Provider 和事件处理器。
- **工具系统**：工具用 TypeBox schema 定义类型安全的参数。每个工具声明执行模式（顺序/并行），可提供自定义渲染。
- **Agent 循环**：基于轮次的对话，通过 `AgentEvent` 区分联合类型的事件流（`AgentEventStream`）驱动。支持上下文压缩/摘要。
- **Provider 注册表**：LLM provider 在 `packages/ai/src/providers/register-builtins.ts` 中懒加载注册。每个 provider 实现 `stream()` 和 `streamSimple()`，返回 `AssistantMessageEventStream`。

### 包间通信

- Agent 依赖 AI（LLM 访问）和 TUI（渲染）
- Coding Agent 依赖 Agent Core、AI 和 TUI
- 事件向上流动：LLM provider → agent loop → TUI/web-ui，通过事件流传递

## 代码规范

- **禁止 emoji**：commit、issue、PR 评论、代码中均不使用
- **禁止内联 import**：不允许 `await import("./foo.js")`，不允许在类型位置使用动态 import。只用顶层 import。
- **禁止直接修改** `packages/ai/src/models.generated.ts`；应更新 `packages/ai/scripts/generate-models.ts`
- **禁止使用** `any` 类型，除非绝对必要
- **格式化**：tab 缩进（宽度 3），120 字符行宽（Biome）
- TypeScript 严格模式，ES2022 target，Node16 modules

## 测试规范

- 测试框架：Vitest，测试文件与源码同目录
- `packages/coding-agent/test/suite/` 使用 `test/suite/harness.ts` + faux provider，不用真实 API key 或付费 token
- 回归测试放在 `packages/coding-agent/test/suite/regressions/`，命名为 `<issue-number>-<short-slug>.test.ts`
- 创建或修改测试文件后，必须运行并迭代直到通过

## 并行 Agent 的 Git 规则

多个 agent 可能在同一 worktree 中工作。关键规则：

- 只提交本会话中你修改的文件
- 使用 `git add <具体文件路径>` — 禁止 `git add -A` 或 `git add .`
- 提交前用 `git status` 验证暂存区
- 禁止使用：`git reset --hard`、`git checkout .`、`git clean -fd`、`git stash`、`git commit --no-verify`
- commit 信息中关联 issue 用 `fixes #<number>` 或 `closes #<number>`
- 禁止 force push

## 添加新 LLM Provider

需要跨多文件协调修改（完整清单见 AGENTS.md）：

1. `packages/ai/src/types.ts` — 添加 API 标识和选项类型
2. `packages/ai/src/providers/<provider>.ts` — 实现 `stream()` 和 `streamSimple()`
3. `packages/ai/package.json` — 添加 subpath export
4. `packages/ai/src/providers/register-builtins.ts` — 懒加载注册
5. `packages/ai/src/env-api-keys.ts` — 凭据检测
6. `packages/ai/scripts/generate-models.ts` — 模型生成
7. `packages/ai/test/` — 添加到 stream.test.ts 及 provider 矩阵测试
8. `packages/coding-agent/` — model resolver、display names、args、文档

## Changelog

每个包有自己的 `CHANGELOG.md`。新条目添加到 `## [Unreleased]` 下。可用段落：`### Breaking Changes`、`### Added`、`### Changed`、`### Fixed`、`### Removed`。已发布的版本段落不可修改。
