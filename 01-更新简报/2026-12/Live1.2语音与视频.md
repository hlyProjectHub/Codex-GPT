# Live 1.2 使用指南｜用 iPhone 演示问题，给自己的 App 接入语音和视频

[返回 2026 年 12 月 19 日早报](./2026-12-19-Codex-GPT.md)

**想让 ChatGPT 看你操作真机，直接用手机端共享屏幕，测试 App 无需改代码。** 想让用户在你开发的 App 内边说边展示画面，再接入 GPT-Live-1.2 API。

## Live 能看到什么？

Live 支持双向实时对话。它在回答时仍能听你说话，你可以随时补充「先看底部按钮」。要让它看见画面，需要主动开启摄像头或屏幕共享。

| 想做的事 | 选哪个入口 | 具体用法 |
| --- | --- | --- |
| 复现 iPhone 上的界面问题 | ChatGPT 语音 → ＋ → 共享屏幕 | 你操作手机，ChatGPT 观察画面并口头反馈。 |
| 展示另一台测试设备 | ChatGPT 语音 → 摄像头，或 ＋ → 实时视频 | 用镜头对准设备，边演示边提问。 |
| 用手机追问 Mac 上的开发进度 | [Codex 语音](https://learn.chatgpt.com/docs/features/voice) | iPhone 配对电脑后，可询问测试结果、追加任务。 |
| 在 Mac 上边操作边听指导 | [Skydive](https://learn.chatgpt.com/docs/features/skydive) | 请它在当前窗口圈出控件，按需授权操作。 |
| 让 Codex 重复验证同一条路径 | [Computer Use](https://learn.chatgpt.com/docs/computer-use) | 指定测试模拟器、操作步骤和预期结果。 |

## 真机示例｜键盘弹出后，提交按钮还在吗？

1. **准备测试环境。** 使用测试账号，关闭通知预览，避开密码和真实用户数据。先让提交按钮完整显示。
2. **开始共享。** 在 iPhone 的 ChatGPT 对话里点语音图标，选「＋ → 共享屏幕」，按 iOS 提示确认，再切回测试 App。
3. **先说观察目标，再操作。** 点输入框弹出键盘，停留两秒，收起键盘。用同一组数据重复一次。

> 请只观察提交按钮。分别告诉我键盘弹出前、弹出后和收起后，按钮是完整可见、部分遮挡还是完全看不到。看不清请标为未确认，最后整理出复现步骤。

4. **结束共享，核对结果。** 回到 ChatGPT 点停止共享，或用 iOS 系统控件停止。用前后截图确认遮挡，短暂闪烁用录屏逐帧检查。按钮是否可点击还需手动点按或用 UI 测试验证。

共享屏幕不会把手机操作权交给 ChatGPT。上面是测试示例，未在具体项目上实测。

**找不到入口？** 按 [12 月 18 日发布说明](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)和 [ChatGPT Voice 使用指南](https://help.openai.com/en/articles/20001274-chatgpt-voice)，依次检查以下条件。

- **平台和版本**　iPhone 需 ChatGPT 1.2026.314 或更高版本。共享入口在手机端 Chat 或 Work 的语音对话中，网页版、Mac 桌面语音和 Codex 语音不提供此入口。
- **套餐和开放进度**　Plus、Pro 分批开放，Free 和 Go 仅支持音频。团队账号还受工作区权限影响。已有 Live 1.2 语音时，共享按钮也可能稍后才出现。
- **用量**　Plus、Pro 和 Business 开视频不会加快共享额度消耗，但视频和屏幕共享可能各有上限。达到上限后仍可能继续语音对话。

## 开发接入｜让用户在 App 内边说边展示画面

[GPT-Live-1.2](https://developers.openai.com/api/docs/models/gpt-live-1.2) 负责听、看和语音回答。比如做一款设备支持 App，用户可以先描述故障，再打开摄像头展示指示灯。如果要共享 App 画面，开发者还需实现屏幕采集、授权和视频传输。

### 让它等用户说完

以下是创建 `POST /v1/live/sessions` 时的会话配置片段。完整连接还需要 [WebRTC 协商](https://developers.openai.com/api/docs/guides/voice-webrtc?api=live)。

```json
{
  "session": {
    "model": "gpt-live-1.2",
    "speech_eagerness": "low",
    "audio": {
      "output": { "voice": "bailin" }
    }
  }
}
```

- **接话时机**　`low` 给停顿留出更多时间，适合描述故障或练习口语。默认 `medium`，`high` 更早接话。这个参数不改变说话速度。要比较效果，用同一句带停顿的话分别测试两次新会话。
- **普通话音色**　`bailin` 为女声，`tanyang` 为男声。音色与接话时机都在会话创建时指定，修改需新建会话。此次 ChatGPT 新增 15 种音色，[API 新增 10 种](https://developers.openai.com/api/docs/changelog)，完整标识见[会话配置表](https://developers.openai.com/api/docs/guides/live-conversations)。
- **通话中开关摄像头**　在创建 WebRTC offer 前协商单向发送的视频通道。等用户主动开启摄像头时请求权限、接入视频轨道，通话无需重启。
- **让后台模型听原声**　做口语纠音时，可在 Responses 委托模式下开启 [`session.delegation.responses.include_input_audio`](https://developers.openai.com/api/docs/guides/live-delegation)。后台模型需支持音频输入，收到的内容包括转写文本和用户最近一轮发言末尾最多 15 秒的可用音频。默认关闭。

### 一通电话要花多少钱？

按 [OpenAI API 计费说明](https://developers.openai.com/api/docs/pricing#live-session-duration)，活跃会话按秒计费，纯音频每分钟 0.05 美元，开启视频期间合计每分钟 0.07 美元。

**示例**　一次 10 分钟的通话，前 8 分钟只说话，后 2 分钟开摄像头。会话费用为 `8 × 0.05 + 2 × 0.07 = 0.54` 美元。后台模型和工具调用另计。这个估算只适用于 API，ChatGPT App 按账号套餐计算用量。
