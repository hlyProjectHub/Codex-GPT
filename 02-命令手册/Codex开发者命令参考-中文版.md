# Codex 开发者命令参考（中文版）

这份手册分为两部分：

- **终端命令**：在 Shell 中运行，例如 `codex resume`。
- **会话内命令**：在 Codex 输入框中运行，例如 `/model`。

命令、参数、配置键和 JSON 字段名保留英文，方便直接使用。

> 本文根据用户提供的英文文档翻译整理，未另行核对最新版本。原文中的动态参数表没有包含实际数据，因此未列出其中的参数；需要完整参数时，请查看对应命令的帮助。

## 目录

- [一、快速开始](#一快速开始)
- [二、终端命令](#二终端命令)
- [三、会话内斜杠命令](#三会话内斜杠命令)
- [四、键盘快捷操作](#四键盘快捷操作)
- [五、容易混淆的命令](#五容易混淆的命令)
- [六、参考资料](#六参考资料)

---

## 一、快速开始

### 启动 Codex

在项目目录中运行：

```bash
codex
```

Codex 会打开交互式终端界面，简称 TUI。

对于希望减少操作中断、同时将写入范围限制在工作区内的本地工作，可以使用：

```bash
codex --sandbox workspace-write --ask-for-approval on-request
```

### 最常用的操作

| 想做什么 | 使用方式 |
|---|---|
| 启动交互式 Codex | `codex` |
| 执行一次非交互任务 | `codex exec "任务描述"` |
| 恢复已有会话 | `codex resume` |
| 从已有会话创建分支 | `codex fork` |
| 切换模型 | `/model` |
| 调整权限 | `/permissions` |
| 先讨论执行计划 | `/plan` |
| 查看修改 | `/diff` |
| 审查代码 | `/review` |
| 查看会话状态 | `/status` |
| 开始新聊天 | `/new` |
| 压缩长聊天的上下文 | `/compact` |
| 退出 | `/quit` 或 `/exit` |

### 配置从哪里读取

大多数默认设置来自：

```text
~/.codex/config.toml
```

命令行传入的配置覆盖只影响本次调用，优先于配置文件中的对应设置：

```bash
codex -c key=value
```

参考：[配置优先级](https://learn.chatgpt.com/docs/config-file/config-basic#configuration-precedence)。

---

## 二、终端命令

以下命令在系统终端中运行。

### 1. 交互式工作与会话管理

#### `codex`：启动交互界面

```bash
codex
```

支持全局参数和图片附件。

网页搜索默认使用缓存模式。添加 `--search` 可切换到实时浏览：

```bash
codex --search
```

#### `codex resume`：继续已有会话

```bash
codex resume
```

| 用法 | 作用 |
|---|---|
| `codex resume <SESSION_ID>` | 恢复指定会话 |
| `codex resume --last` | 恢复当前目录下最近的会话 |
| `codex resume --last --all` | 恢复所有目录中最近的会话 |

支持覆盖模型和沙箱设置，**不支持 `--worktree`**。

如果当前目录与会话保存的目录不同，Codex 会询问使用哪个目录。可以在配置中设置：

```toml
[tui]
resume_cwd = "current"
```

可选值：

- `"current"`：使用当前目录。
- `"session"`：使用会话保存的目录。

显式指定的 `--cd` 或 `-C` 优先于此设置。

#### `codex fork`：从已有会话创建分支

```bash
codex fork
```

默认打开会话选择器。

| 用法 | 作用 |
|---|---|
| `codex fork --last` | 分支当前目录下最近的会话 |
| `codex fork --last --all` | 分支所有目录中最近的会话 |
| `codex fork <SESSION_ID> --worktree` | 在新的托管 Git 工作树中创建分支会话 |

使用 `--worktree` 时，必须提供明确的会话 ID，并在本地执行；不支持 `--last` 或会话选择器。

工作目录的选择规则与 `codex resume` 相同。

#### `codex archive` / `codex unarchive`：归档与恢复

```bash
codex archive <SESSION>
codex unarchive <SESSION>
```

`<SESSION>` 可以是会话 ID 或会话名称，ID 优先。

归档会从活跃列表中隐藏会话，同时保留聊天记录。Codex 还会尝试同步归档或恢复该会话创建的子智能体会话，包括所有后代会话。

#### `codex delete`：永久删除会话

```bash
codex delete <SESSION>
```

通过 UUID 删除时，可以使用：

```bash
codex delete <SESSION_UUID> --force
```

**删除会永久移除聊天记录。**

`--force` 只能与会话 UUID 一起使用。按名称删除仍需要确认，以避免误删重名会话。

#### `codex agents`：打开命令中心

```bash
codex agents
```

用于浏览共享服务器上的聊天，并在智能体之间切换。

| 参数 | 作用 |
|---|---|
| `--remote <URL>` | 连接远程服务器 |
| `--cd <DIR>` | 设置新远程任务的目录 |

不支持 `--no-daemon`。

#### `codex queue`：向已有会话追加排队消息

```bash
codex queue --thread <SESSION_ID> --message "运行剩余检查"
```

- `--thread` 接受 UUID 或精确的会话名称。
- 会话重名时应使用 UUID。
- 只接受文本。
- 消息使用目标会话的模型。

添加 `--resume`，可以在加入消息后尝试恢复尚未加载的会话：

```bash
codex queue --thread <SESSION_ID> --message "运行剩余检查" --resume
```

恢复需要本地守护进程正在运行，或通过 `--remote` 指定服务器。服务器需要令牌时，使用 `--remote-auth-token-env`。

如果无法恢复，Codex 会输出警告，但命令仍以成功状态退出。

### 2. 非交互任务与代码审查

#### `codex exec`：执行脚本或 CI 任务

```bash
codex exec "任务描述"
```

简写：

```bash
codex e "任务描述"
```

适用于希望无需人工交互即可完成的运行。

| 选项 | 作用 |
|---|---|
| `--json` | 输出按行分隔的 JSON 事件，每次状态变化对应一个事件 |
| `--output-last-message` | 保存最终回复 |
| `--output-schema` | 指定输出 Schema |
| `--image` | 附加图片 |
| `--ephemeral` | 使用临时会话 |
| `--worktree` | 为新的运行创建托管 Git 工作树 |

在 CI 中，可以组合 `--json` 与 `--output-last-message`，分别获取机器可读的进度和最终自然语言总结。

**继续已有非交互任务**

使用 `codex exec resume`。其中：

- `--last`：选择当前目录下最近的会话。
- `--all`：将查找范围扩展到所有会话。

**从已有会话创建分支**

```bash
codex exec fork <SESSION_ID> [PROMPT]
```

会话参数接受 UUID 或名称。

不提供提示词时，只创建分支，不启动新轮次。将提示词设为 `-`，可从标准输入读取。

使用图片、`--output-schema`、`--output-last-message` 或 `--ephemeral` 时，必须提供提示词。

**在工作树中运行**

```bash
codex exec --worktree "实现下一步"
codex exec fork <SESSION_ID> --worktree "尝试另一种方案"
```

`--worktree` 仅支持本地执行，不能与以下选项或子命令组合：

- `resume`
- `review`
- `--ephemeral`
- `--ignore-user-config`

#### `codex review`：非交互式代码审查

```bash
codex review
```

可以选择一个审查目标，或提供自定义审查提示词。

以下目标彼此互斥，只能选择一个：

| 目标 | 含义 |
|---|---|
| `--uncommitted` | 未提交修改 |
| `--base` | 相对于指定基准的修改 |
| `--commit` | 指定提交 |
| 自定义 `PROMPT` | 自定义审查指令 |

`--title` 只能与 `--commit` 一起使用。

#### `codex apply`：应用云端修改

将 Codex 云端聊天中最新的差异补丁应用到本地仓库。

要求已完成身份验证，并拥有对应聊天的访问权限。

Codex 会输出应用补丁的文件。如果 `git apply` 失败，例如出现冲突，则以非零状态码退出。

### 3. 云端任务

#### `codex cloud`：操作云端聊天

| 命令 | 作用 |
|---|---|
| `codex cloud` | 打开交互式选择器 |
| `codex cloud exec` | 直接提交任务 |
| `codex cloud list` | 列出最近的云端聊天 |

使用与主 CLI 相同的身份验证凭据。任务提交失败时，以非零状态码退出。

#### `codex cloud list`：查看最近任务

支持筛选和分页。

普通输出先显示任务 URL，再显示状态详情。自动化场景可使用 `--json`。

JSON 包含 `tasks` 数组和可选的 `cursor`。每个任务包含：

```text
id
url
title
status
updated_at
environment_id
environment_label
summary
is_review
attempt_total
```

### 4. 登录与退出

| 命令 | 作用 |
|---|---|
| `codex login` | 默认打开浏览器，执行 ChatGPT OAuth 登录 |
| `codex login status` | 检查是否存在凭据；存在时返回状态码 `0` |
| `codex logout` | 删除已保存的 API 密钥和 ChatGPT 登录凭据 |

`codex login` 也支持使用 API 密钥或访问令牌进行身份验证。

`codex logout` 没有参数。

### 5. MCP 与插件

#### `codex mcp`：管理 MCP 服务器

管理保存在以下文件中的服务器条目：

```text
~/.codex/config.toml
```

`add` 子命令支持：

- stdio 传输。
- 可流式 HTTP 传输。

OAuth 的 `login`、`logout` 操作仅适用于支持 OAuth 的可流式 HTTP 服务器。

#### `codex plugin`：管理插件

从已配置的插件市场安装、列出或移除插件。

| 命令 | JSON 输出 |
|---|---|
| `codex plugin add --json` | 插件 ID、名称、市场名称、版本、安装路径和认证策略 |
| `codex plugin list --json` | `installed` 和 `available` 数组 |
| `codex plugin remove --json` | 插件 ID、名称和市场名称 |

安装操作的字段：

```text
pluginId
name
marketplaceName
version
installedPath
authPolicy
```

列表条目的字段：

```text
pluginId
name
marketplaceName
version
installed
enabled
source
installPolicy
authPolicy
```

可用时，还会返回 `marketplaceSource`，说明市场来源类型和值。

#### `codex plugin marketplace`：管理插件市场来源

添加市场时支持：

- GitHub 简写：`owner/repo` 或 `owner/repo@ref`。
- HTTP / HTTPS Git URL。
- SSH Git URL。
- 本地市场根目录。

| 选项或命令 | 作用 |
|---|---|
| `--ref` | 固定 Git 引用 |
| 重复使用 `--sparse PATH` | 对 Git 市场仓库使用稀疏检出 |
| `marketplace list` | 查看当前范围内的市场名称和根目录 |

列表包括隐式发现的默认市场和已配置的市场快照。

add、list、upgrade、remove 均支持 `--json`：

| 操作 | 主要返回字段 |
|---|---|
| add | `marketplaceName`、`installedRoot`、`alreadyAdded` |
| list | `marketplaces` 数组，包含 `name`、`root` 和可选的 `marketplaceSource` |
| upgrade | `selectedMarketplaces`、`upgradedRoots`、`errors` |
| remove | `marketplaceName`、`installedRoot` |

#### 已移除：`codex mcp-server`

以下命令和程序已移除：

```text
codex mcp-server
codex-mcp-server
```

请改用 [Codex 应用服务器](https://learn.chatgpt.com/docs/app-server)。

### 6. 应用服务器与远程连接

#### `codex app-server`：启动应用服务器

主要用于开发和调试，接口可能随时变化。

**传输方式**

| 启动方式 | 作用 |
|---|---|
| `codex app-server --listen stdio://` | 使用默认的 JSONL 标准输入输出传输 |
| `codex app-server --stdio` | 与上一项等效 |
| `codex app-server --listen ws://IP:PORT` | 启用 WebSocket 传输 |
| `codex app-server --listen unix://` | 使用默认 Unix 套接字 |
| `codex app-server --listen unix:///absolute/path.sock` | 指定 Unix 套接字路径 |

服务器接受 `ws://` 监听地址。客户端通过 `wss://` 连接时，需要 TLS 终止服务或安全代理。

生成客户端绑定 Schema 时，添加 `--experimental`，可包含受功能开关限制的字段和方法。

**连接远程 Code Mode 主机**

```bash
codex app-server --code-mode-host https://code-mode.example.com
```

这会通过 gRPC，将该应用服务器进程中的所有线程连接到远程 Code Mode 主机。

`--listen` 控制客户端如何连接应用服务器。

#### 从 TUI 连接应用服务器

```bash
codex --remote ws://host:port
codex --remote wss://host:port
```

Unix 套接字连接方式：

```bash
codex --remote unix://
codex --remote unix://PATH
```

服务器要求 Bearer Token 时，添加：

```text
--remote-auth-token-env <ENV_VAR>
```

#### `codex remote-control`：启用远程控制

| 命令 | 作用 |
|---|---|
| `codex remote-control` | 条件允许时通过托管后台服务器运行，否则回退到前台 |
| `codex remote-control --no-daemon` | 明确在前台运行 |
| `codex remote-control start` | 启动启用远程控制的本地应用服务器守护进程 |
| `codex remote-control stop` | 停止该进程 |
| `codex remote-control pair` | 创建并输出短期有效的手动配对码 |

这些命令用于托管远程控制客户端和 SSH 远程工作流。开发本地协议客户端时，应使用 `codex app-server --listen`。

所有 remote-control 命令都支持 `--json`。`pair` 的 JSON 包含：

```text
pairingCode
manualPairingCode
environmentId
expiresAt
```

`--no-daemon` 只能用于不带子命令的 `remote-control`，不能与 `start`、`stop` 或 `pair` 组合。

#### `codex app`：启动桌面应用

在 macOS 或 Windows 上，从终端启动 ChatGPT 桌面应用。应用未安装时，会启动安装程序。

- **macOS**：可打开提供的工作区路径。
- **Windows**：输出安装后需要打开的路径。

### 7. 调试、诊断与维护

| 命令 | 用途 |
|---|---|
| `codex doctor` | 生成本地诊断报告 |
| `codex debug models` | 以 JSON 输出 Codex 看到的原始模型目录 |
| `codex debug models --bundled` | 只查看当前程序内置的模型目录，不从远程刷新 |
| `codex debug prompt-input` | 以 JSON 输出模型实际可见的提示输入列表 |
| `codex debug app-server send-message-v2` | 通过内置测试客户端调试应用服务器 V2 消息流程 |
| `codex update` | 在版本支持自更新时，检查并应用 CLI 更新 |
| `codex completion` | 生成 Shell 自动补全脚本 |
| `codex features` | 管理持久化功能开关 |
| `codex execpolicy check` | 检查执行策略规则文件 |

**诊断报告**

`codex doctor` 检查安装、配置、身份验证、运行环境、Git、终端、应用服务器和线程清单的健康状况，适合在排查故障或提交支持问题前运行。

**应用服务器消息调试**

`codex debug app-server send-message-v2` 会：

1. 使用 `experimentalApi: true` 初始化。
2. 创建线程。
3. 发送一个轮次。
4. 流式接收服务器通知。

适合在本地复现应用服务器协议行为。

**功能开关**

`codex features` 管理 `$CODEX_HOME/config.toml` 中的功能开关。

`enable` 和 `disable` 会保存更改，影响后续会话。此子命令不接受 `--profile`。

**执行策略检查**

`codex execpolicy check` 接受一个或多个 `--rules`，输出最严格的决策和匹配规则。添加 `--pretty` 可格式化 JSON。

此命令目前处于预览阶段。

**Shell 自动补全**

例如，为 Zsh 生成补全脚本：

```bash
codex completion zsh > "${fpath[1]}/_codex"
```

**版本更新**

`codex update` 需要已安装版本支持自更新。调试构建会提示改为安装正式发行构建。

### 8. 沙箱

`codex sandbox` 用于在与 Codex 内部相同的策略下运行命令，涵盖 macOS Seatbelt、Linux 沙箱和 Windows 沙箱。

**移除旧版 Windows 沙箱**

1. 停止使用该沙箱的应用。
2. 如果已安装沙箱预配服务，也将其停止。
3. 以管理员身份运行：

```bash
codex sandbox uninstall
```

此命令会删除系统级沙箱账户和网络规则，保留 Codex 主目录，包括沙箱目录和文件系统权限。

**权限设置建议**

- 能限制在工作区内的无人值守任务，使用 `--sandbox workspace-write`。
- 需要额外目录写入权限时，优先使用 `--add-dir`。
- 除非处于专用沙箱虚拟机中，否则避免使用 `--dangerously-bypass-approvals-and-sandbox`。

---

## 三、会话内斜杠命令

在 Codex 输入框中输入 `/`，即可打开命令列表。继续输入命令名称可以筛选。

Codex 正在工作时，可以输入斜杠命令并按 `Tab`，将其加入下一轮队列。命令会在实际运行时解析，因此相关菜单或错误会在当前轮次结束后显示。

### 1. 模型与运行模式

| 命令 | 作用 |
|---|---|
| `/model` | 选择模型和可用的推理强度 |
| `/fast` | 开启或关闭 Fast 服务层级 |
| `/daybreak` | 在符合条件时开启或关闭 Daybreak |
| `/plan` | 切换到计划模式 |
| `/goal` | 管理持续任务目标 |
| `/voice` | 管理语音对话 |

#### `/model`：选择模型

输入 `/model` 后，从列表中选择模型。列表只显示当前账户和工作区可用的模型。

也可以直接设置：

```text
/model [model] [--reasoning=<level>] [--speed=<tier>]
```

例如，保留当前模型，只将推理强度设为高：

```text
/model --reasoning=high
```

模型需要支持对应设置。修改后可运行 `/status` 验证。

如果列表中没有 GPT-6.1 Sol，请选择其他模型。参考：[模型可用性](https://learn.chatgpt.com/docs/models#gpt-6.1-sol)。

#### `/fast`：切换 Fast 模式

输入一次开启，再次输入关闭。选择会被保存。

如果模型目录没有声明当前模型支持 Fast 层级，Codex 不会显示 `/fast`。

可以使用 `/statusline` 在页脚显示 Fast 模式状态。

#### `/daybreak`：切换 Daybreak

使用 OpenAI 提供商，并且账户与模型具备 [Daybreak 访问权限](https://learn.chatgpt.com/docs/cyber-safety) 时可用。

选择会应用于当前聊天，并保存为后续聊天的默认值。

#### `/plan`：先制定计划

```text
/plan
```

也可直接附上请求：

```text
/plan 为此服务提出迁移计划
```

支持粘贴内容和附加图片。Codex 会将命令后的文字作为第一个规划请求。

Codex 正在工作时，`/plan` 暂时不可用。

#### `/goal`：设置持续目标

| 用法 | 作用 |
|---|---|
| `/goal <目标>` | 设置目标 |
| `/goal` | 查看当前目标 |
| `/goal edit` | 修改目标 |
| `/goal pause` | 暂停目标 |
| `/goal resume` | 恢复目标 |
| `/goal clear` | 移除目标 |

例如：

```text
/goal 完成迁移并保持测试通过
```

目标会持续关联到当前聊天。目标不能为空，最多 4,000 个字符；更长的说明可以写入文件，并在目标中引用。

#### `/voice`：语音交流

要求当前 CLI 构建和会话支持语音。

| 用法 | 作用 |
|---|---|
| `/voice` 或 `F8` | 启动或停止语音对话 |
| `/voice mute` | 开启或关闭麦克风 |
| `/voice stop` | 结束语音对话 |
| `/voice settings` | 为后续对话选择语音 |

### 2. 权限与功能设置

| 命令 | 作用 |
|---|---|
| `/permissions` | 调整权限和审批方式 |
| `/approve` | 重试一次被自动审查拒绝的操作 |
| `/experimental` | 切换实验性功能 |
| `/memories` | 配置记忆使用和生成 |
| `/skills` | 选择并使用技能 |

#### `/permissions`：调整权限

打开选择器后，可以选择 `Auto`、`Read Only` 等审批预设。

启用命名权限档案时，也会显示自定义档案及其说明。

直接选择档案：

```text
/permissions <profile-id> [--approval-policy=<policy>] [--reviewer=user|auto_review]
```

例如：

```text
/permissions :workspace --approval-policy=on-request --reviewer=user
```

这会选择工作区访问权限，并在配置允许时将审批请求发送给你。

#### `/approve`：重试被拒绝的操作

适用于最近有操作被自动审查拒绝的情况。

1. 输入 `/approve`。
2. 查看 Codex 显示的被拒绝操作。
3. 确认重试。

Codex 会在当前会话策略下重试一次。

#### `/experimental`：实验性功能

打开后可以切换网络代理、运行时防止休眠等功能。

选择会保存到配置中。如果提示需要重启，请重启 Codex。

#### `/memories`：记忆设置

选择是否：

- 使用已有记忆。
- 生成新记忆。
- 保持记忆功能关闭。

设置影响后续会话。

#### `/skills`：使用技能

打开技能列表并选择技能。Codex 会插入该技能的上下文，使下一条请求遵循对应指令。

### 3. 新建、恢复与整理聊天

| 命令 | 作用 |
|---|---|
| `/new` | 开始新聊天 |
| `/clear` | 清空终端并开始新聊天 |
| `/rename` | 重命名当前聊天 |
| `/resume` | 恢复已保存聊天 |
| `/fork` | 从当前聊天创建分支 |
| `/side`、`/btw` | 启动临时侧边聊天 |
| `/archive` | 归档当前会话 |
| `/delete` | 永久删除当前会话 |
| `/app` | 在桌面应用中继续 |
| `/agents` | 打开聊天命令中心 |
| `/subagents` | 切换子智能体线程 |

#### 新聊天：`/new` 与 `/clear`

| 命令 | 是否新建聊天 | 是否先清空终端视图 |
|---|---|---|
| `/new` | 是 | 否 |
| `/clear` | 是 | 是 |
| `Ctrl+L` | 否 | 是 |

创建时可以直接命名：

```text
/new 缺陷排查
/clear 发布准备
```

使用 `/new` 时，如果出现检出位置选项，可以选择当前目录或新工作树。

任务进行期间，`/clear` 和 `Ctrl+L` 不可用。

#### `/rename`：修改聊天名称

```text
/rename 新名称
```

也可只输入 `/rename`，再按提示命名。只修改名称，不改变聊天记录。

#### `/resume`：恢复聊天

打开后选择搜索范围：

| 范围 | 搜索内容 |
|---|---|
| `Cwd` | 当前目录中的聊天 |
| `Repo` | 可用时，包含关联本地工作树中对应目录的聊天 |
| `All` | 所有目录中的聊天 |

选择后会加载原有记录，从上次结束的位置继续。

#### `/fork`：探索另一种方案

将当前聊天复制为具有新 ID 的聊天，保留原始记录。

如果出现检出位置选项，可选择当前目录或新工作树。

要为某个已保存会话创建分支，请在系统终端运行 `codex fork`。

#### `/side`：临时侧边聊天

```text
/side 检查这个计划是否存在明显风险
```

侧边聊天有独立记录。处于侧边模式时，TUI 仍会显示父聊天的状态，方便观察主聊天是否仍在运行。

完成讨论后返回父聊天。

在侧边聊天内部及审查模式下，`/side` 不可用。

#### `/archive`：归档当前会话

输入命令并确认后：

- 保留聊天记录。
- 连接共享服务器时，返回命令中心。
- 没有共享服务器时，退出 Codex。
- 如果有轮次正在运行，会先停止该轮次。

之后可在终端恢复：

```bash
codex unarchive <SESSION>
```

#### `/delete`：永久删除当前会话

输入命令并确认后，会永久删除聊天记录及其创建的后代会话。

连接共享服务器时返回命令中心，否则退出 Codex。

聊天正在运行时，以及侧边聊天中，此命令不可用。

#### `/app`：切换到桌面应用

在 macOS 或 Windows 上，打开桌面应用中的同一个已保存聊天。

如果应用未安装或未运行，Codex 会提示先安装或启动。

#### `/agents` 与 `/subagents`

- `/agents`：浏览所连接服务器上的聊天、查看状态并切换。需要共享的本地或远程服务器。
- `/subagents`：选择子智能体线程，查看或继续其工作。

### 4. 目录、工作树与后台服务器

| 命令 | 作用 |
|---|---|
| `/pwd`、`/cwd` | 查看当前目录 |
| `/cd <path>` | 切换工作目录 |
| `/worktree` | 在托管 Git 工作树中启动或继续聊天 |
| `/daemon` | 管理后台服务器 |

#### `/cd`：切换目录

```text
/pwd
/cd <path>
```

单独输入 `/cd` 会切换到用户主目录。

要求主会话处于空闲状态，且没有排队输入或后台终端。

#### `/worktree`：使用独立工作树

在本地 Git 仓库中输入 `/worktree`，然后选择：

- 在新工作树中开始新聊天。
- 在新工作树中继续当前聊天。

选择 **Browse worktrees（浏览工作树）**，可查找已有工作树及其所属聊天。

要求支持本地工作树，且任务运行期间不可用。

#### `/daemon`：管理后台服务器

可以检查连接，并选择为本地后台服务器安装最新公开稳定版，或使用当前 CLI 构建。

确认更新会退出 Codex，可能中断正在进行的工作。

选择 **Restart background server（重启后台服务器）** 并确认后，Codex 会自动重连。重启可能影响其他聊天中正在运行或排队的工作。

远程服务器需要在其所在主机上管理。

### 5. 文件、IDE 与代码审查

| 命令 | 作用 |
|---|---|
| `/ide` | 将可用的 IDE 上下文加入下一条提示 |
| `/mention <path>` | 将文件附加到聊天 |
| `/diff` | 查看 Git 差异 |
| `/review` | 审查当前工作树 |
| `/init` | 生成 `AGENTS.md` 框架 |

#### `/ide`

可在命令后说明如何处理当前选区或已打开文件。Codex 会在下一条提示中包含可获取的 IDE 上下文。

#### `/mention`

```text
/mention src/lib/api.ts
```

从弹窗选择匹配文件后，该文件会加入聊天，供后续轮次直接引用。

#### `/diff`

显示：

- 已暂存修改。
- 未暂存修改。
- Git 尚未跟踪的文件。

#### `/review`

重点检查行为变化和缺失测试。

默认使用当前会话模型；如果在 `config.toml` 中设置了 `review_model`，则使用该模型。

#### `/init`

在目标目录中运行，生成持久指令文件 `AGENTS.md` 的框架。

生成后应检查内容，并根据仓库约定完善，再提交供后续会话使用。

### 6. 上下文、摘要、导出与复制

| 命令 | 作用 |
|---|---|
| `/recap` | 生成聊天摘要，保留现有上下文 |
| `/compact` | 用摘要替换较早轮次，释放上下文空间 |
| `/export` | 将完整聊天导出为 Markdown |
| `/copy` | 复制回复、代码块或引用 |
| `/presets` | 保存并复用提示词、命令或设置 |

#### `/recap` 与 `/compact`

- 想快速了解之前聊了什么：使用 `/recap`。
- 想释放上下文容量：使用 `/compact`。

`/recap` 需要 Codex 空闲，即使 `tui.auto_recap = false` 也会生成摘要。

`/compact` 会在确认后，用简洁摘要替换较早轮次，保留关键信息。

#### `/export`

输入后选择：

- **Copy to clipboard**：复制到剪贴板。
- **Save to file**：保存到文件。

也可以直接指定文件：

```text
/export session.md
```

请等待当前轮次完成后再导出。

#### `/copy`

在回滚模式下，可选择复制最近一条已完成回复的全部内容、代码块或引用。

在全屏模式下，选择聊天记录中的内容块，然后按 `Enter` 复制。

其他方式：

- `Ctrl+O`：直接复制最近一条已完成回复。
- `/status` 后运行 `/copy`：复制完整状态或单个字段。

#### `/presets`

打开后：

| 按键 | 操作 |
|---|---|
| `n` | 将提示词或斜杠命令保存到编号槽位 |
| `s` | 根据当前模型、权限、终端标题或状态栏创建预设 |
| 对应数字 | 运行已保存的预设 |

### 7. 状态、用量与后台任务

| 命令 | 作用 |
|---|---|
| `/status` | 查看当前会话配置和 token 用量 |
| `/usage` | 查看账户用量或使用可用的限额重置 |
| `/debug-config` | 检查配置层与策略来源 |
| `/warnings` | 查看保留的警告和诊断 |
| `/ps` | 查看后台终端及最近输出 |
| `/stop` | 停止当前会话的所有后台终端 |

#### `/status`

显示当前模型、审批策略、可写根目录和 token 用量。

远程连接时，还会显示远程地址和服务器版本。

#### `/usage`

打开用量菜单，或直接选择视图：

```text
/usage daily
/usage weekly
/usage cumulative
```

分别查看每日、每周和累计 token 活动。

没有 Codex 服务账户身份验证时，会提示登录。

#### `/debug-config`

显示配置层顺序，按优先级从低到高排列，并列出启用状态和策略来源。

已配置时，会包含：

```text
allowed_approval_policies
allowed_sandbox_modes
mcp_servers
rules
network_proxy
```

适合排查“实际设置为什么与 `config.toml` 不一致”。

#### `/ps` 与 `/stop`

`/ps` 显示各后台终端的命令，以及最近最多三行非空输出。

后台终端通常在使用 `unified_exec` 时出现，否则列表可能为空。

`/stop` 停止当前会话的所有后台终端，必要时会要求确认。`/clean` 仍可作为别名使用。

### 8. 界面、主题与快捷键

| 命令 | 作用 | 保存位置或生效方式 |
|---|---|---|
| `/config` | 浏览和搜索终端偏好设置 | 自动保存 |
| `/tui` | 选择回滚或全屏模式 | 下次启动生效 |
| `/theme` | 选择语法高亮主题 | `tui.theme` |
| `/statusline` | 配置页脚状态栏 | `tui.status_line` |
| `/title` | 配置终端窗口或标签页标题 | `tui.terminal_title` |
| `/keymap` | 修改 TUI 快捷键 | `tui.keymap` |
| `/vim` | 切换输入框 Vim 模式 | 当前会话 |
| `/raw` | 切换原始回滚模式 | 可设置默认值 |
| `/pets`、`/pet` | 选择或隐藏终端宠物 | 保存选择 |

#### `/config`

按组浏览设置，或按 `/` 搜索。更改自动保存。

#### `/tui`

选择回滚模式或全屏模式，确认后重启 Codex。

`--no-alt-screen` 等启动覆盖仍然有效。

#### `/statusline`

选择、开关并排序页脚项目，立即生效。

可显示模型、推理强度、上下文、限额、Git 分支、token 计数、会话 ID、目录、项目根目录和版本等信息。

仅修改当前会话：

```text
/statusline model project-name
```

隐藏当前会话的全部项目：

```text
/statusline --clear
```

#### `/title`

可显示应用名称、项目、加载指示器、状态、线程、Git 分支、模型和任务进度。

仅修改当前会话：

```text
/title project-name model
```

清空当前会话的标题项目：

```text
/title --clear
```

#### `/keymap`

选择快捷键上下文和操作后，输入新绑定或移除旧绑定。

按键名称示例：

```text
ctrl-a
shift-enter
page-down
```

特定上下文的绑定优先于 `tui.keymap.global`。空绑定列表表示解除绑定。

#### `/vim`

切换当前会话输入框的 Vim 模式。

要让新会话默认启用，可在配置中设置：

```toml
[tui]
vim_mode_default = true
```

#### `/raw`

```text
/raw
/raw on
/raw off
```

减少回滚输出的格式干扰，方便选择和复制。默认快捷键为 `Alt+R`。

设置为默认开启：

```toml
[tui]
raw_output_mode = true
```

#### `/pets`

选择内置宠物、自定义宠物，或关闭显示。

```text
/pets off
```

宠物会在支持的终端中显示。

### 9. 应用、插件与集成

| 命令 | 作用 |
|---|---|
| `/mcp` | 查看当前可用的 MCP 服务器和工具 |
| `/apps` | 浏览应用，并向输入框插入应用引用 |
| `/plugins` | 浏览和管理插件 |
| `/hooks` | 查看和管理生命周期钩子 |
| `/import` | 导入 Claude Code 或 Cursor 的设置和资料 |

#### `/mcp`

```text
/mcp
/mcp verbose
/mcp login <name>
```

分别用于查看工具、查看详细服务器诊断，以及登录已配置服务器。

#### `/apps`

选择应用后，Codex 会以 `$app-slug` 形式将引用插入输入框，之后即可请求使用该应用。

#### `/plugins`

可查看已安装插件、配置允许发现的插件和插件状态。

选中已安装插件后，按 `Space` 切换启用状态。

#### `/hooks`

选择钩子事件，检查匹配的处理程序，并根据需要信任、禁用或重新启用非托管钩子。

托管钩子会明确标记，不能在用户钩子浏览器中禁用。

#### `/import`

1. 选择 Claude Code 或 Cursor。
2. 选择需要迁移的设置、项目文件或最近聊天。
3. 按提示完成导入。

Codex 最多查找过去 30 天内的 50 个聊天。

连接本地守护进程或远程服务器时，读取和导入的是服务器所在机器上的文件。

请等待当前任务结束后再导入。

参考：[从其他智能体导入](https://learn.chatgpt.com/docs/import)。

### 10. Windows 沙箱、反馈与退出

| 命令 | 作用 |
|---|---|
| `/setup-default-sandbox` | 设置提升权限的 Windows 沙箱 |
| `/feedback` | 向维护者提交反馈和诊断 |
| `/logout` | 清除当前用户会话的本地登录凭据 |
| `/quit`、`/exit` | 立即退出 CLI |

`/setup-default-sandbox` 仅在 Windows 使用降级的受限令牌沙箱时显示。按管理员设置流程完成后，Codex 会配置提升权限的沙箱，并选择对应的自动审批预设。

使用 `/feedback` 时，按提示选择要包含的日志或诊断信息，再提交给维护者。

退出前，请保存或提交重要工作。

---

## 四、键盘快捷操作

| 操作 | 效果 |
|---|---|
| 输入 `/` | 打开斜杠命令列表 |
| 输入 `@` | 搜索工作区文件，将路径加入提示词 |
| `↑` / `↓` | 恢复历史草稿 |
| `Ctrl+R` | 搜索提示词历史 |
| 搜索后按 `Enter` | 使用匹配的历史提示 |
| 搜索后按 `Escape` | 取消历史搜索 |
| `Ctrl+O` | 复制最近一条已完成回复 |
| 行首输入 `!` | 按当前审批和沙箱设置运行本地 Shell 命令 |
| 工作期间按 `Tab` | 将提示词、斜杠命令或 Shell 命令加入下一轮队列 |
| 工作期间按 `Enter` | 向当前轮次注入新指令 |
| 空输入框中连续按两次 `Escape` | 编辑上一条用户消息，并从该处创建聊天分支 |
| `Ctrl+L` | 清空终端视图，保留聊天 |
| `Alt+R` | 切换原始回滚模式 |
| `F8` | 在支持时启动或停止语音对话 |
| `Ctrl+C` | 关闭会话 |

---

## 五、容易混淆的命令

| 命令 | 关键区别 |
|---|---|
| `/new` 与 `/clear` | 都开始新聊天；`/clear` 还会清空终端视图 |
| `/recap` 与 `/compact` | 前者生成摘要；后者还会替换较早上下文，释放容量 |
| `/resume` 与 `/fork` | 前者继续原聊天；后者复制为新聊天 |
| `/archive` 与 `/delete` | 前者保留记录，可恢复；后者永久删除 |
| `/permissions` 与 `/approve` | 前者调整权限策略；后者只重试一次最近被自动审查拒绝的操作 |
| `/status` 与 `/usage` | 前者查看当前会话；后者查看账户用量 |
| `/diff` 与 `/review` | 前者展示修改；后者分析修改中的问题 |
| `codex app` 与 `/app` | 前者从终端启动桌面应用；后者将当前会话转到桌面应用继续 |
| `/agents` 与 `/subagents` | 前者管理服务器上的聊天；后者切换当前会话中的子智能体线程 |

---

## 六、参考资料

- [完整文档索引](https://learn.chatgpt.com/llms.txt)
- [Codex CLI 概览](https://learn.chatgpt.com/docs/codex/cli)
- [配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)
- [高级配置](https://learn.chatgpt.com/docs/config-file/config-advanced)
- [配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)
- [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [应用服务器](https://learn.chatgpt.com/docs/app-server)
- [功能成熟度说明](https://learn.chatgpt.com/docs/feature-maturity)

文档中的 Experimental、Beta、Stable 和 Deprecated，分别表示实验性、测试版、稳定版和已弃用。文档页面 URL 后添加 `.md`，可访问 Markdown 版本。
