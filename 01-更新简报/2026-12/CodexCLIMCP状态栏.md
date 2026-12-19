# Codex CLI 状态栏怎么用？什么时候需要自己写 MCP？

[返回 2026 年 12 月 17 日早报](./2026-12-17-Codex-GPT.md)

**想看模型、Git 分支、剩余上下文，直接用 `/statusline` 选字段就够了。** 想把最近一次 iOS 测试的结果也放在输入框下方，再考虑用 MCP 接入自己的数据。

## 在 Mac 上，变化出现在哪里？

[Codex CLI 0.178.0](https://github.com/openai/codex/releases/tag/rust-v0.178.0) 开放了自定义状态栏。它显示在**终端里运行的 Codex 交互界面底部**。这次更新没有给 Mac 桌面版的主聊天框增加一条状态栏。

| 你正在哪里输入 | 应该怎么做 |
| --- | --- |
| Mac「终端」或 Codex 桌面端右侧的终端，能看到 shell 提示符 | 输入 `codex`，进入本地 CLI 会话 |
| 终端里已经能和 Codex 聊天 | 输入 `/statusline` |
| Codex 桌面版主聊天框 | 无需配置。想体验时，打开右侧终端，按第一行操作 |

这里的 MCP 是让 Codex 向外部工具读取内容的一种协议。**“MCP 状态栏”指由 MCP 工具提供内容的整条状态栏**，并不专指显示哪些 MCP 服务在线。普通的 Xcode、Figma MCP 也要专门声明支持状态栏，才会出现在选项里。

## 先试内置字段，随时能换

在 **Codex CLI 聊天框**发送下面这一行，只改当前会话。字段从左到右排列。

```text
/statusline model project-name git-branch context-remaining
```

显示效果示意，实际数值和样式以当前会话为准。

```text
GPT-6.3 Astra  ·  MyApp  ·  feature/login  ·  68% context left
```

| 想知道什么 | 对应字段 |
| --- | --- |
| 正在用哪个模型、推理强度多高 | `model`、`reasoning` |
| 在哪个项目和分支，改动多少 | `project-name`、`git-branch`、`branch-changes` |
| 正在执行还是等待，用什么权限 | `run-state`、`permissions` |
| 这段对话还能容纳多少内容 | `context-remaining`、`used-tokens` |
| 账号额度和 CLI 版本 | `five-hour-limit`、`weekly-limit`、`codex-version` |

想长期保留，单独发送 `/statusline`，在菜单中勾选、排序并确认。CLI 会保存到 `config.toml` 的 `tui.status_line`。账号额度字段是否有值取决于服务端提供的数据。[查看官方命令说明](https://learn.chatgpt.com/docs/developer-commands?surface=cli)

## 自定义 MCP，先决定数据从哪来

假设团队希望把构建和测试也放在底部。下面是**设计示例**，需要接入项目已有的记录。

```text
GPT-6.3 Astra  ·  工作中  ·  上下文剩余 68%
MyApp  ·  feature/login  ·  8 个文件有改动
Debug  ·  iPhone 17 Pro  ·  最近测试 32/32  ·  10:42
```

- **第一行从 Codex 读取。** CLI 把当前会话的状态快照交给所选服务，其中有模型、运行状态、工作目录和上下文用量等信息。
- **第二行从 Git 读取。** 用快照里的 `thread.workspace.cwd` 定位当前工作树，再查分支与改动。切换会话时，避免沿用上一个项目的路径。
- **第三行从项目读取。** 让现有测试流程在结束时保存配置、设备、结果和时间。状态栏只读最近记录，缺数据就显示「未验证」。代码已变化时标明「上次结果」，避免误当成本次验证通过。

选用自定义服务后，它负责绘制整条状态栏。想保留内置栏里的信息，也要在自己的布局里把相关数据放回去。

## 动手做一个最小版本

### 1. 准备官方模板

把 [官方 Python 模板](https://github.com/openai/codex/blob/rust-v0.178.0/codex-rs/skills/src/assets/samples/create-statusline/assets/statusline.py) 的完整源码保存为 `~/.codex/statusline/ios_statusline.py`，目录不存在时先创建。保留模板里的通信代码，将 `TOOL` 中的 `title` 改成 `iOS 开发状态栏`，方便在菜单里找到它。

### 2. 替换模板中的 `render(state)`

先用会话自带的数据把第一行跑通。下面的函数只负责显示模型、运行状态和上下文，不会启动 Xcode、编译或测试。

```python
def render(state):
    thread = state["thread"]
    model = thread["model"].get("display_name") or "Codex"
    status = thread["agent"]["state"]
    labels = {"starting": "启动中", "ready": "就绪", "working": "工作中",
              "waiting": "等待中", "thinking": "思考中"}
    used = thread["usage"]["context"].get("used_percentage")
    left = "未知" if used is None else f"{100 - used:.0f}%"

    return {
        "type": "row",
        "props": {"gap": 2, "wrap": "wrap", "rowGap": 0},
        "children": [
            {"type": "text", "children": [model]},
            {"type": "badge", "children": [labels.get(status, status)]},
            {"type": "text", "children": [f"上下文剩余 {left}"]},
        ],
    }
```

**怎么改排版？** 调整 `children` 的先后顺序就能换位置，`gap` 控制间隔。熟悉 SwiftUI 的同事可以把 `row` 和 `col` 分别理解为 `HStack` 和 `VStack`。要做三行，用一个 `col` 包住三个 `row`，每个容器都设置 `gap`。还可以用 `spacer` 把右侧内容推到行尾，用 `bold`、`icon`、`link` 强调或链接信息。[查看可用字段和组件](https://github.com/openai/codex/blob/rust-v0.178.0/codex-rs/skills/src/assets/samples/create-statusline/references/statusline.d.ts)

### 3. 注册并选中它

确认模板已保存、电脑上有 Python 3。以下命令在 **Mac 系统终端**执行，会注册一个本地 MCP 服务。

```bash
codex mcp add ios-statusline -- python3 -u "$HOME/.codex/statusline/ios_statusline.py"
```

在项目里新开一个本地 CLI 会话，输入 `/statusline` → **Choose a status line provider** → **iOS 开发状态栏**。发送一条消息，看状态能否从「就绪」变成「工作中」等状态。再切换会话，核对模型和上下文是否随之变化。

**恢复默认**　沿同一路径选择 **Default status line**，即可恢复内置栏并停止向该服务发送状态快照。只选择可信的服务，快照可能包含工作目录和账号用量。

## 切换不用重启，为什么改了代码却没变化？

- **切换已连接的服务**　从 [0.178.0 起](https://github.com/openai/codex/pull/66774)，无需开启实验选项或重启 CLI。已有管理策略仍然有效。
- **新增服务或修改脚本**　首次注册后新开会话连接服务。改了 Python 文件，需要重启对应的 MCP 进程才能加载新代码。
- **菜单里找不到服务**　先检查脚本路径和 Python 环境。自己写协议时，`tools/list` 要声明 `statusline` 入口，`resources/read` 要把布局作为 JSON 返回。官方模板已处理这两步。
- **显示停止刷新**　快照变化后会等待约 300 毫秒再读取，每次成功读取结束约 1 秒后也会刷新。单次读取限时 5 秒，避免在里面跑构建或测试。修复错误后，在菜单里重新选择服务。

[官方开发指南与刷新规则](https://github.com/openai/codex/blob/rust-v0.178.0/codex-rs/skills/src/assets/samples/create-statusline/SKILL.md) · [MCP 注册说明](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)

*本文按 CLI 0.178.0 整理。界面与测试数字均为示意，未在本机注册服务或实测终端显示。*
