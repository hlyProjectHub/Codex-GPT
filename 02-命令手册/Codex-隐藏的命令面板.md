# 9. 隐藏的命令面板

在 Codex 的消息输入框中输入 `/`，可以查看当前环境支持的命令。具体可用功能取决于已连接的主机、应用版本和账户配置；桌面端、移动端和 CLI 的命令列表可能不同。

`<目标>` 表示需要替换的内容，`[问题]` 表示可选内容，使用时不用输入尖括号或方括号。这些命令输入在 Codex 聊天框中，不是在系统终端中。

以下速查表依据 [OpenAI 官方命令面板指南](https://developers.openai.com/blog/mastering-codex-remote-for-engineering)。核对日期：2026-11-10。

| 命令 | 用途 |
| --- | --- |
| `/plan` | 在开始实现之前，切换计划模式。 |
| `/goal <目标>` | 创建或更新一个持续推进的目标。 |
| `/side [问题]` | 提出旁支问题，不打断主聊天。 |
| `/review` | 审查本地修改，或将其与某个分支比较。 |
| `/status` | 查看会话、工作区、上下文和速率限制。 |
| `/compact` | 压缩长聊天的上下文。 |
| `/fork` | 根据当前历史创建新的主聊天。 |
| `/fast` | 在功能可用时，切换标准执行与更快执行。 |
| `/feedback` | 发送与当前会话关联的产品反馈。 |

## 逐项解释与例子

### 1. `/plan`：先讨论怎么做

适合需求还没有想清楚，或者改动涉及多个部分的时候。进入计划模式后，让 Codex 先分析、澄清需求并提出实施方案。

使用方法：先输入 `/plan`，再发送：

> 我想给这个项目增加登录功能。先分析现有结构，列出改动范围、实施步骤和验证方式。

你要检查的是方案是否合理，之后再切换到执行模式推进。

### 2. `/goal <目标>`：明确做到什么程度才结束

适合需要反复检查、调整的任务。目标会持续附着在聊天中，帮助 Codex 跨轮次推进。最好写清结果、验证方式和约束。

示例：

```text
/goal 修复登录失败的问题，通过相关测试，并保持现有登录接口不变。
```

支持相应功能的版本还可以使用：

```text
/goal          查看当前目标
/goal pause    暂停目标
/goal resume   恢复目标
/goal clear    清除目标
```

持续目标仍受运行条件、预算和阻塞情况限制。设置目标并不代表可以无限运行或绕过需要你处理的问题。详见 [官方 Goals 指南](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex)。

### 3. `/side [问题]`：工作进行时，单独问个问题

例如主聊天正在修复登录问题，你想理解它提到的术语：

```text
/side 你刚才提到的 OAuth 是什么？用一个简单例子解释。
```

旁支聊天适合解释、追问和理解当前工作。主任务仍由原聊天推进。相关区别见 [官方旁支聊天说明](https://developers.openai.com/blog/mastering-codex-remote-for-engineering)。

### 4. `/review`：检查代码改动

修改代码之后，使用它发起审查，关注可能的缺陷、遗漏和回归问题。按界面提示选择审查当前本地修改，或与指定分支比较。

例如：完成登录改动后，审查是否遗漏了失败处理、是否影响已有流程。

审查结果需要结合测试和实际运行判断；发现问题后，可以继续要求 Codex 修复。

### 5. `/status`：查看当前会话状态

当你想知道当前工作区、上下文使用情况或速率限制时，输入：

```text
/status
```

具体显示字段以当前版本为准。它适合查看运行状态；想知道任务做到哪里，可以直接问“目前完成了什么，还剩什么”。

### 6. `/compact`：给长聊天整理工作摘要

聊天积累了大量过程信息后，可以输入 `/compact`，将早期内容压缩为更简洁的上下文，为后续工作腾出空间。

压缩会减少细节。建议在使用前明确哪些要求必须保留，例如：

> 后续继续遵守：使用 SwiftUI；保留现有接口；先完成登录再处理设置页。

它处理的是聊天上下文，不是压缩项目文件。机制见 [官方命令说明](https://learn.chatgpt.com/docs/developer-commands?surface=cli)。

### 7. `/fork`：沿用当前历史，另开一个方向

例如已经讨论过两套登录方案，想分别继续探索，可以用 `/fork` 创建继承当前历史的新主聊天，再在新聊天中指定另一套方案。

`/side` 更适合临时追问，`/fork` 更适合另起一条完整工作线。两者区别见 [官方工作流指南](https://developers.openai.com/blog/mastering-codex-remote-for-engineering)。

不要把聊天分叉等同于 Git 分支或独立工作目录；如果两边都要修改代码，需要另行确认代码工作区是否隔离。

### 8. `/fast`：用更多额度换取更快响应

本节依据 OpenAI 官方文档补充，核对日期：2026-11-11。

**Fast 是当前模型的加速服务档位，会提高模型处理速度，同时增加用量消耗。** 官方将其定位为保持智能能力的同时提速。详见 [Speed：Fast mode](https://learn.chatgpt.com/docs/agent-configuration/speed)。

#### 如何开启和关闭

官方 CLI 命令文档说明：

1. 输入 `/fast`，开启当前模型的 Fast 档位。
2. 再次输入 `/fast`，关闭该档位。
3. 选择会被保存；CLI 可使用 `/statusline` 配置底部的 Fast 状态显示。
4. 当前模型未提供 Fast 档位时，不会显示 `/fast` 命令。

来源：[官方命令文档：Toggle Fast mode](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-toggle-fast-mode-with-fast)。桌面端的具体入口以当前版本界面为准。

#### 对额度和费用有什么影响

官方价格页按同一模型的 Standard 档位作为基准：

| 用量来源 | Standard | Fast |
| --- | --- | --- |
| 订阅套餐内含额度 | 1 倍 | 2.5 倍 |
| 购买的 credits、Enterprise 按量付费 | 1 倍 | 2 倍 |

举例：假设同样的工作在 Standard 下消耗 10 单位套餐额度，按上述倍率，Fast 下对应 25 单位。这个例子用于解释额度换算，不代表实际每次任务都消耗固定额度。

**2.5 倍指套餐额度的消耗倍率，不代表月订阅费变成 2.5 倍。** 使用 API key 登录时按 API token 价格计费，上述 ChatGPT 额度倍率不适用。

来源：[官方价格说明](https://learn.chatgpt.com/docs/pricing)及 [Speed：API billing](https://learn.chatgpt.com/docs/agent-configuration/speed)。

#### 到底能快多少

官方 Speed 页面对 GPT-5.6 标注的提速为 1.5 倍；不能把这个数字套用于所有模型。页面没有对全部支持模型承诺相同的速度倍率。

Fast 支持的模型包括 GPT-6.1 Sol、GPT-6.1 Terra、GPT-6 Astra、GPT-6 Sol 和 GPT-6 Luna，实际可用性取决于配置。官方列出的 ChatGPT 登录使用入口包括桌面应用、Codex CLI 和 IDE 扩展。

来源：[官方 Speed 说明](https://learn.chatgpt.com/docs/agent-configuration/speed)。

#### 如何理解它与其他设置的区别

| 设置 | 控制什么 |
| --- | --- |
| 模型选择 | 使用哪个模型 |
| 推理强度 | 模型投入多少推理 effort |
| Fast | 当前模型使用哪个速度服务档位 |

官方命令文档将 `--reasoning` 与 `--speed` 分别列为控制项，因此开启 Fast 不等于主动调低推理强度。

来源：[官方模型与速度命令说明](https://learn.chatgpt.com/docs/developer-commands?surface=cli)。

从使用成本考虑，可以在需要快速来回调试时开启；对等待时间不敏感的任务可使用 Standard。此处是使用建议，实际选择取决于你更看重等待时间还是额度消耗。

### 9. `/feedback`：向产品团队反馈体验问题

遇到界面异常、命令行为不符合预期，或者希望提出功能建议时，可以使用 `/feedback`。

建议描述：你做了什么、预期发生什么、实际发生什么，以及能否复现。提交时检查界面中是否包含会话或日志等信息。相关入口见 [官方命令说明](https://learn.chatgpt.com/docs/developer-commands?surface=cli)。

## 可以先尝试的顺序

1. `/status`：熟悉当前会话的状态信息。
2. `/side`：把工作中的临时疑问单独拿出来问。
3. `/plan`：在复杂任务开始前讨论方案。
4. `/review`：完成代码修改后检查问题。

需要反复推进时用 `/goal`，聊天很长时用 `/compact`，需要沿用历史探索另一方向时用 `/fork`。
