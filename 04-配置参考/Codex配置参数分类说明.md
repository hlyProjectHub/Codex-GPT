# Codex 配置参数分类说明

原文按两份配置文件划分；按用途理解，可以归纳为 **15 类**。这 15 类是便于阅读的归类，并非原文规定的分类。

## 两份配置文件的区别

| 文件 | 作用 | 通常由谁设置 |
| --- | --- | --- |
| `config.toml` | 设置 Codex 如何运行，例如模型、权限、工具和界面偏好 | 用户，也可有项目级配置 |
| `requirements.toml` | 设置强制限制，例如允许哪些权限、工具和登录方式 | 管理员，用户不能覆盖其限制 |

同一个参数可能在两份文件中出现：前者表达用户配置，后者可能强制指定值或限定允许范围。

## 按用途划分的 15 类参数

| 类别 | 主要设置什么 | 代表参数 |
| --- | --- | --- |
| **1. 模型与推理** | 使用哪个模型、推理强度、输出详细程度、服务速度层级 | `model`、`review_model`、`model_reasoning_effort`、`model_verbosity`、`service_tier` |
| **2. 模型提供商与认证** | 连接哪个模型服务、API 地址、密钥来源、请求协议、超时及重试 | `model_provider`、`model_providers.*` |
| **3. 上下文与历史压缩** | 上下文窗口大小、何时压缩历史、压缩提示词 | `model_context_window`、`model_auto_compact_token_limit`、`compact_prompt` |
| **4. 审批与自动审核** | 哪些操作需要审批、由用户还是自动审核代理判断、采用什么审核规则 | `approval_policy`、`approvals_reviewer`、`auto_review.*` |
| **5. 沙箱与文件权限** | 命令能读写哪些目录、使用什么沙箱、默认采用哪个权限配置档 | `sandbox_mode`、`sandbox_workspace_write.*`、`default_permissions`、`permissions.*.filesystem` |
| **6. 网络与网页搜索** | 命令能否联网、代理和域名规则，以及网页搜索使用缓存还是实时检索 | `features.network_proxy`、`permissions.*.network`、`network_proxy.*`、`web_search` |
| **7. 浏览器与桌面应用操作** | 代理能访问哪些网站和原生应用，能否上传、下载、读取历史或保存授权 | `browser_use.*`、`computer_use.*`、`in_app_browser.*` |
| **8. 应用、MCP 与插件** | 启用哪些外部工具、如何连接 MCP、工具审批、插件安装来源 | `apps.*`、`mcp_servers.*`、`plugins.*`、`marketplaces.*` |
| **9. 技能与指令** | 加载哪些技能、技能目录占多少上下文、使用哪些项目或开发者指令 | `skills.*`、`developer_instructions`、`model_instructions_file`、`project_doc_*` |
| **10. 多代理、目标与执行预算** | 是否允许子代理、并发数量、子代理模型、目标 token 预算和提醒 | `agents.*`、`features.goals`、`goals.*`、`features.rollout_budget.*` |
| **11. 记忆** | 是否生成和使用记忆、哪些会话参与生成、记忆保留及整合规则 | `features.memories`、`memories.*` |
| **12. 命令执行与环境** | 登录 shell、子进程继承哪些环境变量、执行工具和后台等待行为 | `allow_login_shell`、`shell_environment_policy.*`、`features.unified_exec`、`background_terminal_max_timeout` |
| **13. 钩子与命令规则** | 在工具调用、会话开始等事件前后运行什么逻辑，哪些命令需要审批或禁止 | `hooks.*`、`rules.prefix_rules` |
| **14. 界面、通知与本地记录** | 终端主题和快捷键、通知、文件打开方式、聊天历史和本地存储位置 | `tui.*`、`notify`、`desktop.custom_file_handlers.*`、`history.*`、`sqlite_home` |
| **15. 企业管理、日志与遥测** | 登录和工作区限制、配置服务器、功能开关、更新、反馈及日志导出 | `allowed_*`、`config_server.*`、`enforce_residency`、`features.*`、`otel.*`、`analytics.enabled` |

> 表中的 `*` 表示一组相关配置项的概括写法，不是可直接复制使用的完整配置键。

## 两个容易混淆的概念

- **审批和权限是两个维度**：审批决定“是否需要审核”，沙箱和权限决定“能访问什么”。`approval_policy = "never"` 本身不会授予完全访问权限。
- **网络限制分多条路径**：命令联网、网页搜索、MCP/应用工具、浏览器访问各有设置。配置命令代理的域名允许列表，并不等于同时限制了其他工具。

## 个人日常配置的阅读顺序

如果只是配置个人日常使用，建议先看以下五类：

1. 模型与推理
2. 审批与自动审核
3. 沙箱与文件权限
4. 网络与网页搜索
5. 应用、MCP 与插件
