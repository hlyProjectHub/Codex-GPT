# Daybreak 别名弃用后，Codex 和 API 用户要改什么？

[返回 2026 年 12 月 16 日早报](./2026-12-16-Codex-GPT.md)

**在 Mac 上用 Codex 写 SwiftUI、修 Bug 或审查代码，照常使用即可。** 这次需要检查的是项目发给 Responses API 的模型名称，无需为此升级客户端、修改 `config.toml` 或申请 Daybreak。

## 为什么弃用？模型升级了吗？

Daybreak Blue 和 Red 是面向网络安全工作的两级专项授权。以前用 `gpt-daybreak-blue-latest` 或 `gpt-daybreak-red-latest` 发请求，实际使用的模型可能随时间和授权变化。现在开发者直接指定模型，另行选择已获批的访问级别，更容易确认一次请求用了哪个模型。

[官方弃用说明](https://developers.openai.com/api/reference/python/resources/responses/methods/create)没有披露弃用原因，也没有宣布模型性能升级。**2026 年 12 月 14 日**是官方为获批延期组织列出的计划停用日，仅针对这两个别名。

## 怎么判断自己是否受影响？

- **用 ChatGPT 账号登录 Codex**　个人已获批 Daybreak Blue 时，用获批账号登录即可。个人授权不包含 API 密钥访问权限，详见[账号与授权说明](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access)。
- **自己的应用调用 API**　在后端代码、部署配置和环境变量中查找上面两个完整别名。若用的是具体模型 ID，无需因这次弃用改动。若命中的是实际请求配置，按下面的步骤迁移。

## 旧 API 请求怎么改？

1. 确认组织已获批，管理员已在指定的非默认项目中启用对应权限，并使用该项目的 API 密钥。
2. 对 `responses.create` 和 `responses.compact`，将 `model` 换成项目可用的具体模型 ID。创建响应时，按[官方模型与权限对照表](https://developers.openai.com/api/docs/guides/daybreak)选择匹配的 `access_programs.cyber`。
3. 在测试环境发一次普通请求，核对返回的 `model` 和 `access_programs` 是否符合预期。

例如，已获批 Blue 且可用 `gpt-6-sol` 的项目，可将创建响应时的 `"model": "gpt-daybreak-blue-latest"` 换成以下两个字段。这里只展示改动部分，实际选型取决于项目权限。

```json
{
  "model": "gpt-6-sol",
  "access_programs": { "cyber": "daybreak_blue" }
}
```
