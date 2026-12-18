# 安装 DeepSeek Harness 桌面版

## 1. 下载并安装

打开 [DeepSeek Harness 官方发布页](https://github.com/deepseek-ai/deepseek-harness/releases)，下载适合自己系统的桌面安装包。Windows 双击下载的安装程序，按提示完成安装，然后打开 DeepSeek Harness。

## 2. 接入并行智算云

1. 打开 **设置 → 模型（Settings → Models）**，添加模型提供方，选择 **Custom model API**。
2. 按 [上一节](./compute.md) 准备的信息填写下表。

| 字段 | 填什么 |
| --- | --- |
| Provider ID | `paratera` |
| Base URL | `https://llmapi.paratera.com`，可在并行智算云的 API 密钥页面复制 |
| API 协议 | 如果示例使用 `chat.completions`，选 **OpenAI Chat Completions** |
| API Key | 你在并行智算云创建的密钥 |
| 模型 ID | 调用示例中 `model` 的值，保留大小写 |

3. 保存后，新建会话并选中刚添加的模型。发送“请只回复连接成功”，检查是否收到回复。

## 3. 试一次文件操作

新建一个练习文件夹，在里面创建 `note.txt`，写入“科协 Agent 培训”。在 DSH 中打开这个文件夹，发送“读取 `note.txt`，复述内容，别修改文件”。能读出这一行，就可以继续练习。

| 想做什么 | 怎么选 |
| --- | --- |
| 看懂一个项目 | 用只读权限，先让 Agent 解释目录和入口 |
| 先商量怎么改 | 输入 `/plan`，看完方案再决定是否执行。输入 `/plan off` 可退出 |
| 让 Agent 改文件 | 选择工作区写入权限，在练习文件夹里操作 |

计划模式决定 Agent 是否先给方案，文件能否写入由权限设置决定。插件可以扩展工具和模型接入，需要额外能力时再查 [DSH 插件文档](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/cli/README.md)。

## 4. 两个常见排查场景

- **对话正常，联网搜索却报 402。** Desktop `0.2.3-alpha.2` 有用户遇到过切换第三方模型后，搜索仍走 DeepSeek 账户的情况。先确认是搜索报错，还是普通对话也失败。 [问题记录](https://github.com/deepseek-ai/deepseek-harness/discussions/15600)
- **重新登录后，模型或推理强度变了。** 新会话的默认值曾会被重置。先重新选好模型与强度，`0.3.0-rc.1` 的发布说明已列出这项修复。 [版本说明](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1)

接下来可以做 [Agent 使用练习](./practice.md)。想用终端的同学可以先看 [Codex CLI](./codex.md)。
