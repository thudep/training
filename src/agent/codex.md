# 进阶：在终端使用 Codex CLI

Codex CLI 在当前目录中工作。它可以读取项目、编辑文件和运行检查。终端所在目录决定了这次任务的工作范围，第一次请在新建的练习目录里操作。

## 安装并检查环境

Windows 用 PowerShell，已经配置 [WSL](../linux/install.md) 的同学也可以用 Bash。安装、配置和运行都在同一个环境里完成。

1. 安装 [Node.js 的 LTS 版本](https://nodejs.org/zh-cn/download) 和 [Git](https://git-scm.com/install/)，然后重新打开终端。在 WSL 中请安装 Linux 版工具。
2. 在终端依次执行下面的命令。前三条应显示版本号，最后一条用于确认 Codex 已经能从当前终端启动。

```text
node --version
npm --version
git --version
npm install -g @openai/codex@latest
codex --version
```

如果 PowerShell 提示无法加载 `npm.ps1` 或 `codex.ps1`，把命令中的 `npm` 或 `codex` 换成 `npm.cmd` 或 `codex.cmd`。 [Codex CLI 安装文档](https://learn.chatgpt.com/docs/codex/cli)

## 接入并行智算云

使用 [算力与密钥准备](./compute.md) 中申请的并行智算云 API Key，通过 **Responses API** 调用 `DeepSeek-V4.1-Flash-1214`。

1. 打开 Codex 配置文件，Windows 用 `%USERPROFILE%\.codex\config.toml`，WSL 用 `~/.codex/config.toml`。没有就新建。已有配置时，把 `model` 和 `model_provider` 放在第一个方括号标题之前，同名配置只保留一份。 [Codex 配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)

```toml
model = "DeepSeek-V4.1-Flash-1214"
model_provider = "paratera"

[model_providers.paratera]
name = "并行智算云"
base_url = "https://llmapi.paratera.com/v1"
env_key = "PARATERA_API_KEY"
wire_api = "responses"
```

Codex 会在 `base_url` 后拼接 `/responses`。

2. 在将要启动 Codex 的同一个终端中读入密钥。使用下列命令后再粘贴密钥，输入不会显示在终端里。关闭窗口后，下次运行需要重新设置。

   PowerShell

   ```powershell
   $secret = Read-Host "并行智算云 API Key" -AsSecureString
   $env:PARATERA_API_KEY = [System.Net.NetworkCredential]::new("", $secret).Password
   Remove-Variable secret
   ```

   Bash

   ```bash
   read -rsp '并行智算云 API Key: ' PARATERA_API_KEY
   printf '\n'
   export PARATERA_API_KEY
   ```

3. 在同一个终端创建并进入练习目录，再启动 Codex。下列命令适用于 PowerShell 和 Bash，请选择尚未使用的目录名。

```text
mkdir agent-cli-demo
cd agent-cli-demo
git init
codex
```

先发送“只回复连接成功”，再发送“列出当前目录中的文件，包含隐藏项。只读，不修改文件”。第一条用于确认模型能应答，第二条用于确认 Agent 能调用本地工具。检查工具调用结果是否与实际目录一致。如果出现信任或命令审批提示，先核对当前目录与操作内容。

| 现象 | 优先检查 |
| --- | --- |
| 提示缺少密钥或 HTTP 401 | 环境变量名与 `env_key` 是否相同，是否从设置密钥的终端启动，密钥是否属于配置的服务商。 |
| HTTP 404 | 对照服务商文档检查 API 基础地址、Responses 请求路径和模型 ID。 |
| 能对话，工具调用仍报错 | 检查终端给出的错误，区分本地操作审批与服务商的工具调用、流式输出兼容问题。 |

可以在 Codex CLI 中重做 [学习清单练习](./practice.md)，对照桌面版的工具调用、权限提示和文件产物。
