# Agent 使用技巧与练习

## 给自己做一张学习清单

在电脑上新建一个「科协练习」文件夹，用记事本新建 `notes.txt`，写下下面三行。然后用 DSH 或 Codex 打开这个文件夹。

```text
已完成：安装 DeepSeek Harness，成功发出第一条消息
接下来：看完网页上的 Agent 教程，用 Agent 读取一个文件
还没想好：要不要试 Codex CLI
```

先试一句“帮我制定学习计划”，看看它是否读了你的笔记、有没有自行加任务。再新开会话，试试下面的说法。

> 读取 `notes.txt`，只新建 `checklist.md`。把我已经完成的事写成已勾选的条目，接下来要做的事写成未勾选的条目。还没决定的事单独标成“待决定”。写完后逐条对照原笔记。

打开清单，核对安装 DSH 有没有被正确勾选、Codex 有没有被误列成必做项，再确认原笔记还在。下一次布置任务时，可以沿用这个顺序：**要什么、用什么、能改哪里、如何检查**。

## 让 Agent 做得更稳

- **先对齐，再动手。** 一句话讲不清的任务，先让 Agent 查看现状，给出准备改哪些文件、怎么验收。明确结果后，再让它开始改。
- **给它可用的材料。** 看网页教程遇到报错时，把正在做的步骤、输入的命令和报错原文交给 Agent，请它解释原因，并给一条可以马上试的检查命令。修代码时，可以先让它运行现有测试，再改动和复查。 [Simon Willison：先运行测试](https://simonwillison.net/guides/agentic-engineering-patterns/first-run-the-tests/)
- **用结果反馈。** 发现清单有误，就说“我还没决定要不要装 Codex，请移到‘待决定’，并重新对照原笔记”。长任务每完成一段就检查一次实际产物。 [Anthropic：有效的 Agent 工作流](https://www.anthropic.com/research/building-effective-agents)

## 哪些经验值得留下

| 遇到的问题 | 用什么 | 例子 |
| --- | --- | --- |
| 每次整理笔记都要重新教步骤 | **Skill** | 在 `SKILL.md` 写下生成学习清单的做法 |
| 想直接让 Agent 查资料 | **插件或连接器** | 接入网页读取工具，核对官方教程的安装步骤 |
| 换会话就忘了做到哪一步 | **记忆或进度文件** | 写下已完成事项、卡点和下一步，让新会话先读 |
| 想让这一个文件夹里的任务都遵守同样的约定 | **项目规范** | 在练习文件夹的 `AGENTS.md` 写明原笔记怎么处理、输出放哪里 |

### Skill：给重复任务留一份做法

把下面的示例保存为 `study-checklist/SKILL.md`，放到客户端支持的技能目录。下次学 Git 或 Python，就能请 Agent 用这个 Skill 整理自己的笔记。 [Agent Skills 格式](https://agentskills.io/specification) · [Superpowers 的技能测试方法](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md)

```markdown
---
name: study-checklist
description: 把学习笔记整理成 Markdown 清单，用于复盘课程和安排下一步练习。
---

读取学习笔记，把已完成和待办事项写成复选框。
未决定的事项单列为“待决定”。写完后逐项对照笔记。
```

### 插件：补上任务需要的工具

遇到安装命令看不懂时，可以给 Agent 一个公开教程的链接，让它用网页读取工具找出适合你系统的命令，并附上原文段落。先点开链接核对一遍。MCP 是客户端连接这类工具的一种协议。 [MCP 架构说明](https://modelcontextprotocol.io/docs/learn/architecture)

### 记忆：让下一次接得上

练习结束时，把“DSH 已连通”“文件读取练习还没做”“下次先读 `notes.txt`”写进 `progress.md`。下次开新会话，先让 Agent 读进度，再接着练。 [Anthropic：跨会话交接](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

### 规范：把共享约定写进项目

如果你用 Codex，可以在自己的练习文件夹里新建 `AGENTS.md`，写上“保留原始笔记。生成的清单用 Markdown 保存，文件名加 `-checklist` 后缀”。下次整理另一门课的笔记时，检查 Agent 有没有照做。 [Codex 的 AGENTS.md 指南](https://developers.openai.com/codex/guides/agents-md/) · [HumanLayer：精简项目指令](https://www.humanlayer.dev/blog/writing-a-good-claude-md)

想用终端完成同样的任务，可以继续学习 [Codex CLI 安装与第三方模型接入](./codex.md)。
