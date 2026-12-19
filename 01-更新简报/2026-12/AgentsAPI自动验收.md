# Codex Mac 桌面端能设置自动验收次数吗？

[返回 2026 年 12 月 17 日早报](./2026-12-17-Codex-GPT.md)

**日常用 Codex 修 Bug，直接在聊天里写清验收标准和复测要求即可，无需另配 API Key。** 截至 2026 年 12 月 17 日，OpenAI 的[桌面端设置说明](https://learn.chatgpt.com/docs/app/settings)未列出 `outcome.max_iterations` 这个选项。

## 在 Mac 上，怎么让 Codex 修完再检查？

假设登录页在小屏 iPhone 上会挡住登录按钮，可以把这段话发到 Codex 项目会话里。

> 请修复登录页布局。在小屏 iPhone 模拟器上，检查大字号下标题是否完整、键盘弹出后登录按钮是否可见且能点击。请附上截图和点击测试结果。
>
> 如果有一项不通过，修复后按同样步骤再测一次。第二次仍失败就列出剩余问题。无法运行的检查标为「未验证」。

这里的「再测一次」是你给 Codex 的任务要求。[持续模式（∞）](https://learn.chatgpt.com/docs/long-running-work)可以让它继续推进多步任务，但开启后不会自动配备独立评估器，也不保证严格执行两轮验收。

## 早报里的「自动验收」多做了什么？

12 月 14 日发布的 [Agents API 公测功能](https://developers.openai.com/api/docs/changelog)允许开发者指定验收标准，再由独立评估器检查智能体提交的成果。以登录页为例，设置 `outcome.max_iterations = 2` 后，**最多评估两次，包含第一次检查**。

1. **首次检查**　如果证据足够，评估通过就结束。如果只交了截图，无法证明按钮能点击，评估器可以返回 `needs_revision`，要求补交点击测试结果。
2. **修改后复查**　智能体有一次机会修改或补充证据。第二次仍未通过，就达到本次评估上限。达到上限不代表通过。

评估器能判断提交的证据是否满足标准。要证明按钮真的能点击，仍需在模拟器或真机上执行操作。

## 需要自己写程序吗？

想让团队的自动化流程按上述规则验收，需要接入 Agents API。**不用从头开发完整应用**，可以用现有脚本、SDK 或终端里的 `curl` 发请求。

按[接入指南](https://developers.openai.com/api/docs/guides/agents-api/quickstart)创建有相应权限的项目 API Key，向会话发送 [`agent.session.input.set_outcome`](https://developers.openai.com/api/reference/resources/beta/subresources/agents/subresources/sessions/subresources/events/methods/create)，在 `outcome.input` 写标准，在 `outcome.max_iterations` 设上限。[API 用量与 ChatGPT 订阅分开结算](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform)。
