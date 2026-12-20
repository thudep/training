# 主流 Agent Harness 怎么选

选 Harness 可以分开看两个问题。**模型接入**关心它是优先适配自家模型，还是把跨厂商切换作为日常用法。**任务场景**关心它能操作什么、适合谁用、最终能交付什么。例如，Codex 和 OpenCode 都面向编程，但模型接入的侧重点不同。

## 按模型接入看

### 模型厂商的原厂 Harness

原厂工具通常优先围绕自家模型调试上下文管理、推理设置和多轮工具调用，适合体验模型与运行框架联调后的能力。各家对其他模型的开放程度不同，具体要看客户端入口、API 协议和服务端实现。

| 工具 | 原厂搭配 | 第三方模型接入 |
| --- | --- | --- |
| **Claude Code** | Anthropic 的编程 Agent，主要围绕 Claude 系列设计。 | Anthropic 的官方支持范围限于 Claude 模型。DeepSeek 等服务商通过兼容 Anthropic Messages API 提供自己的接入方案。历史版本发送的某些系统消息格式曾让部分兼容服务返回 400。 [网关文档](https://code.claude.com/docs/en/llm-gateway) · [DeepSeek 接入](https://api-docs.deepseek.com/guides/anthropic_api/) · [兼容性问题记录](https://github.com/anthropics/claude-code/issues/77698) |
| **ZCode** | 智谱的桌面开发工具，ZCode Agent 针对 GLM 系列的长程任务、上下文和多轮工具调用做了联调。 | 提供 Kimi、MiniMax、DeepSeek、阿里云百炼等预设，也支持自定义的 Anthropic 或 OpenAI 兼容模型服务。 [ZCode Agent](https://zcode.z.ai/cn/docs/agents) · [连接模型](https://zcode.z.ai/cn/docs/configuration) |
| **Codex** | OpenAI 的编程 Agent，原厂搭配是 OpenAI 的 GPT 系列模型。 | Codex CLI 支持配置其他模型服务商。课程里用 Responses API 接入并行智算云上的 DeepSeek 模型，服务端需要支持该协议及实际使用的工具调用。 [自定义模型服务商](https://learn.chatgpt.com/docs/config-file/config-advanced#custom-model-providers) |
| **DeepSeek Harness（DSH）** | DeepSeek 提供的 Harness，有桌面、网页和命令行入口。 | 支持配置自定义模型 API。本课用桌面版连接并行智算云，再在本地练习目录操作文件。 [项目说明](https://github.com/deepseek-ai/deepseek-harness) · [模型配置](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/providers.md) |

Claude Code 还有一个容易和协议兼容混在一起的历史案例。2026 年有媒体报道旧版客户端曾在系统提示里加入隐蔽标记。Claude Code 团队成员称其为防滥用和反蒸馏实验，并称移除改动已于 7 月 1 日合入。第三方模型能否正常使用，应按当前客户端版本、服务商和工具调用结果来判断。 [The Register 报道](https://www.theregister.com/ai-and-ml/2026/07/01/anthropic-is-removing-its-covert-code-for-catching-chinese-competitors/5265366) · [Tom’s Hardware 报道](https://www.tomshardware.com/tech-industry/artificial-intelligence/alibaba-bans-anthropics-claude-code-after-an-alleged-hidden-china-detection-backdoor-is-uncovered-employees-told-to-switch-to-qoder-as-the-rift-between-the-firms-widens)

### 原生多模型 Harness

这类工具把选服务商、切模型做进了日常操作。只要接入适配完整，切换后可以沿用熟悉的项目界面、文件工具和审批流程，保留读写文件和运行检查等核心能力。图片输入、推理设置、上下文长度和多轮工具调用仍取决于具体模型和接入渠道。

| 工具 | 怎么切换 | 适合谁 |
| --- | --- | --- |
| **GitHub Copilot** | 通过模型选择器切换产品提供的多家模型。可选范围随套餐和入口变化，VS Code 的部分功能支持自带 API Key 或自定义端点。 | 平时在 VS Code 或 GitHub 上协作，想在熟悉的开发环境里切换模型。 [Copilot 模型列表](https://docs.github.com/en/copilot/reference/ai-models/supported-models) · [VS Code 模型接入](https://code.visualstudio.com/docs/agents/concepts/language-models) |
| **OpenCode** | 开源编程 Agent，提供多家服务商目录，支持自定义端点，也可连接 Ollama 等本地模型服务。 | 手里有多个平台的 API Key，或希望在本地与云端模型之间切换。 [OpenCode 服务商文档](https://opencode.ai/docs/providers/) |

## 按任务和使用人群看

面向特定任务的 Agent 会围绕该领域配置数据源、工具和交付方式。有些作为独立客户端提供，有些直接集成在现有软件里。

| 场景 | 代表工具 | 可以交给它的任务 |
| --- | --- | --- |
| **编程开发** | Claude Code、Codex、ZCode、GitHub Copilot、OpenCode | 阅读代码仓库、修改文件、运行测试、核对代码差异。比如让 Agent 修复一个失败的测试，并用测试输出验证改动。 |
| **行政办公与材料整理** | 腾讯 **WorkBuddy** | 整理活动材料、写会议纪要、汇总 Excel 表格、编辑 Word 和 PPT。比如根据会议记录生成纪要，并在原文档里继续调整排版。 [WorkBuddy 协作编辑](https://wb.tencentbuddy.com/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Knowledge-Base/Cowriting) |
| **科研文献调研** | **Consensus Research Agent** | 围绕研究问题规划多轮检索、追踪引用、比较论文，并给出可追溯的文献来源。 [Consensus 使用说明](https://help.consensus.app/en/articles/12641232-research-agent) |
| **界面与交互设计** | **Figma Agent** | 读取已有组件和设计稿，在画布上尝试不同布局、生成交互流程、修改可编辑的设计内容。 [Figma Agent](https://www.figma.com/agent/) |

体验第三方模型时，可以用一件小任务验收。让它从练习目录读一份笔记、生成清单、再回读核对。能完成这一轮，就验证了这套 **Harness、模型和服务商** 的组合能跑通基本文件任务。

本课先用 **DeepSeek Harness 桌面版**做这个练习，再用 **Codex CLI**体验终端里的项目操作。接下来先 [领取算力券并申请 API Key](./compute.md)。
