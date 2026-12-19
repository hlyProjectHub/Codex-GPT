# Webhook 测试返回 HTTP 500，为什么还显示成功？

[返回 2026 年 12 月 17 日早报](./2026-12-17-Codex-GPT.md)

**判断回调地址是否成功接收通知，看 `status_code`。** 在 OpenAI 的组织级 Webhook 测试接口中，只要拿到了测试结果，`success` 就是 `true`。它只告诉你测试请求已完成。

## 一次测试，两个结果

Webhook 是服务器之间的通知机制。假设团队配置了一个接收告警的网址，想确认它能否收到 OpenAI 发来的通知。

1. **你的管理脚本 → OpenAI**　脚本请求 OpenAI 发送一条测试告警。
2. **OpenAI → 你的回调地址**　服务器收到了请求，但处理时出错，返回 HTTP 500。
3. **OpenAI → 你的管理脚本**　OpenAI 完成了测试，把服务器的响应状态带回给脚本。

此时，[测试接口](https://developers.openai.com/api/reference/resources/admin/subresources/organization/subresources/webhooks/methods/test)返回的两个关键字段可以同时是下面这样。

```json
{
  "success": true,
  "status_code": 500
}
```

如果脚本只检查 `success`，这次失败的回调就会被误报为通过。

## 怎么判断，出错后查哪里？

| `status_code` | 回调地址的响应 | 下一步 |
| --- | --- | --- |
| 200、204 等 2xx | 已确认接收 | 核对告警是否入队、通知是否送达 |
| 401 | 身份验证未通过 | 检查回调服务的认证要求和签名校验日志 |
| 404 | 未找到对应接口 | 核对域名、环境和路由路径 |
| 500 | 服务端处理出错 | 按测试时间查服务端错误日志，修复后重测 |

拿到 Python SDK 返回的测试结果 `result` 后，可以这样判断。

```python
if 200 <= result.status_code < 300:
    print("回调地址已确认接收")
else:
    print(f"回调测试失败，HTTP {result.status_code}")
```

**收到通知和处理完通知是两件事。** 例如，服务器把告警放入队列后就返回 204，后台发送消息仍可能失败。要验证整条流程，还要检查队列和实际通知记录。参见 [OpenAI Webhook 接收指南](https://developers.openai.com/api/docs/guides/webhooks)。

## 这次更新和我有关吗？

只用 ChatGPT 或 Codex 写代码，无需调整客户端或定时任务。维护 OpenAI API 后端的团队可用 [Python SDK 3.71.0](https://github.com/openai/openai-python/releases/tag/v3.71.0) 或 [Node.js SDK 7.76.0](https://github.com/openai/openai-node/releases/tag/v7.76.0)，通过[管理员 API 密钥管理组织级 Webhook](https://developers.openai.com/api/docs/changelog)。上面的 500 是示例，实际排查以自己的测试结果和服务日志为准。
