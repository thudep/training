# 什么是 Agent

Agent（智能体）围绕一个目标工作。它观察环境、决定下一步、调用工具采取行动，再根据实际结果继续判断。这就是 **感知 → 决策 → 行动 → 反馈** 的闭环。 [OpenAI：Codex 的 Agent 循环](https://openai.com/index/unrolling-the-codex-agent-loop/)

## 从开环对话到闭环执行

以整理学习笔记为例，目标是根据 `notes.txt` 生成一份 `checklist.md`，并核对清单是否忠实于原文。

- **普通文本对话近似开环。** 模型根据你发来的内容给出清单草稿。你需要自己打开笔记、核对条目，如果发现遗漏，再把原文和遗漏项发回去。多轮对话也能纠偏，这里的反馈由你收集和转达。
- **Agent 在系统内部闭环。** 你给出目标和允许操作的范围。Agent 通过工具读笔记、写清单，再打开清单核对。工具返回的文件内容、错误或执行结果会进入下一次判断。 [OpenAI：Codex 的工具调用与结果回传](https://openai.com/index/unrolling-the-codex-agent-loop/)

| 环节 | 整理学习清单时发生了什么 |
| --- | --- |
| 感知 | Agent 获得任务目标、可用工具和已经观察到的文件状态。 |
| 决策 | 模型判断要先读原笔记，并选择读取工具。 |
| 行动 | 运行框架检查权限，调用工具读取 `notes.txt`。 |
| 反馈 | 工具返回原文或报错，运行框架把结果传给模型，作为下一轮的输入。 |

读到笔记后，下一轮可以写清单并回读核对。遇到“文件不存在”，模型也可以先列出目录，确认是否有改名为 `notes.md` 的笔记，或者在无法确定来源时询问你。Agent 可以在核对通过后结束，也可以在遇到阻塞时暂停并说明原因。

## 模型和 Harness 各做什么

**Agent = 模型 + Harness（运行框架）**。模型根据当前信息决定下一步，Harness 把模型、工具和工作环境接起来，负责执行这套循环。 [OpenAI：Codex 的 Agent 循环](https://openai.com/index/unrolling-the-codex-agent-loop/)

| 部分 | 负责什么 | 举例 |
| --- | --- | --- |
| 模型 | 理解任务、选择下一步、生成文字或提出工具调用 | DeepSeek、GPT、Claude 系列中的具体模型 |
| Harness | 组织上下文、提供工具、管理权限、执行工具调用并回传结果 | Codex CLI 背后的运行框架、DeepSeek Harness |

## Agent 和固定工作流怎么区分

看**谁决定下一步做什么**。固定工作流（Workflow）可以调用多次模型、执行工具，也可以根据检查结果重试。运行路径由程序预先编排。Agent 在给定目标和权限内，由模型根据反馈决定下一步用什么工具、如何继续，或者何时请人介入。一个系统也可以把两者结合起来。 [Anthropic：Agent 与 Workflow 的区别](https://www.anthropic.com/research/building-effective-agents)

同样是整理笔记，固定工作流可以规定「读取指定文件 → 调用模型生成清单 → 保存」，读不到文件就按预设规则报错。Agent 遇到同样的错误，可以先查看目录，再根据实际文件判断是否继续。**有没有报错处理**和**报错后由谁决定怎么处理**是两个问题。

## 模型、Harness 和模型服务商

换模型会改变判断和生成的表现。换 Harness 可能会改变模型看到的上下文、能调用的工具、操作权限和任务记录。即使底层模型相同，通过不同 Harness 完成同一任务时，过程和结果也可能不同。 [OpenAI：Codex Harness 的执行与会话管理](https://openai.com/index/unlocking-the-codex-harness/)

模型服务商负责通过 API 提供模型调用。以本课的桌面实践为例，**DeepSeek 是模型系列，并行智算云是模型服务商，DeepSeek Harness 是操作练习目录的客户端及其运行框架**。配置里的模型 ID 指定调用哪个模型，Base URL 指定向哪里发请求，API 协议规定请求和响应的格式，API Key 用于鉴权。

接下来了解 [主流 Agent Harness 怎么选](./tools.md)。
