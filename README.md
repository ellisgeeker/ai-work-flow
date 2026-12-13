# AI Workflow · AI 全栈开发手册

一份面向 Claude Code 和 Codex CLI 用户的中文交互式手册。选好开发场景、技术栈和本次交付范围，就能看到下一步该发什么指令、哪些检查交给 AI，以及怎样确认结果。

**[下载单文件手册](https://github.com/ellisgeeker/ai-work-flow/raw/refs/heads/main/AI-Workflow.html)** · [查看 HTML 源码](./AI-Workflow.html)

下载后用浏览器打开 `AI-Workflow.html` 即可离线使用，无需安装依赖、构建或启动本地服务。

## 从哪里开始

1. **选择任务模式。** 目标明确、改动局部且容易验证时选「轻量任务」。需要规划、多人协作或涉及高风险变更时选「标准任务」。
2. **选择开发范围。** 指定全栈、仅前端或仅后端，再选择技术栈和客户端。手册会据此调整步骤和命令。
3. **按「手动执行」逐步操作。** 将 `【】` 中的占位内容替换为实际需求、路径或任务编号。标有「终端」的命令在项目根目录执行，其余指令发到 AI 会话。
4. **核对结果。** 查看每一步的验收说明，确认实际改动、测试结果和未验证项，再勾选「已核对」。

首次使用时，可打开「项目规则」，将生成的内容合并到 Claude Code 的 `CLAUDE.md` 或 Codex CLI 的 `AGENTS.md`。单体项目可使用一份完整规则，Monorepo 可以分别生成根目录和各模块的规则。

## 两种任务模式

| | 轻量任务 | 标准任务 |
| --- | --- | --- |
| 如何开始 | 一条指令说明改动位置和预期结果 | 按场景进入需求、调试、重构或性能优化流程 |
| 需求与规划 | 直接实现，无需新建规划文档 | 需求开发使用 Spec Kit，已有方案和任务清单可复用 |
| 代码审查 | 先自查，按需发起独立审查 | 实现后发起独立审查，逐项核实反馈 |
| 完成前验证 | 按改动范围执行 | 按改动范围执行 |

标准模式覆盖新项目初始化、已有项目首次接入、新增独立功能、已有功能迭代、Bug 修复、代码重构和性能优化。轻量模式省去项目接入和初始化步骤。

### 前后端共用一份 Spec 时怎么选

| 本次开发目标 | 适用情况 |
| --- | --- |
| 完成全部任务 | 本轮负责整份任务清单，实现后用 Converge 检查遗漏 |
| 只完成部分任务 | 只执行指定编号，按本轮范围验收，保留其他人的任务和进度 |
| 开发已完成，进行整体验收 | 各模块已完成，从 Converge 开始核对整个功能，无需重新规划 |

## 三类步骤

- **手动执行** — 由开发者发起，手册提供可复制的命令或指令。
- **AI 自动执行** — 由 Agent 按项目规则主动完成。根据实际命令和输出确认执行结果。
- **按需执行** — 满足触发条件时再使用，包括浏览器功能验收、编写 E2E 用例，以及补齐 Converge 新发现的任务。

## 技术栈与工具

| 场景 | 技术栈或工具 |
| --- | --- |
| 需求、方案与任务管理 | [Spec Kit](https://github.com/github/spec-kit) |
| 调试、测试驱动开发、代码审查与验证 | [Superpowers](https://github.com/obra/superpowers) |
| 前端 | React + Vite、Next.js（App Router / Pages Router） |
| 后端 | Node.js、Fastify、Go、Python |
| 设计与还原 | Figma MCP、[Impeccable](https://github.com/pbakaus/impeccable) |
| 浏览器验收与性能分析 | [Playwright CLI](https://github.com/microsoft/playwright-cli)、[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)、[Next DevTools MCP](https://github.com/vercel/next-devtools-mcp) |

手册只在浏览器中生成操作指南，不读取你的项目、不调用模型，也不执行命令。实际开发需要在对应客户端中完成。用到的 Skills、MCP 和 CLI 需另行配置，具体命令以本机已安装版本为准。
