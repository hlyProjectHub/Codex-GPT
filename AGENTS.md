# Codex & GPT 项目

本机项目根目录为 `$HOME/Desktop/Projects/Codex&GPT`。本项目的文件操作和右侧终端均从此目录开始。若旧聊天仍显示 `~/Desktop/codex知识点`，请使用实际路径。Shell 中使用 `cd "$HOME/Desktop/Projects/Codex&GPT"`。

## 资料归档

- 每日简报按新加坡日期保存到 `01-更新简报/YYYY-MM/YYYY-MM-DD-Codex-GPT.md`，缺少月份目录时创建。同月总览与日报放在一起，使用相对链接。
- 命令手册、任务与协作指南、配置资料分别放入 `02-命令手册/`、`03-任务与协作/`、`04-配置参考/`。项目导航见 [README.md](README.md)。

## Git 提交与同步

用户已授权每次完成本项目更新后提交并推送到 [hlyProjectHub/Codex-GPT](https://github.com/hlyProjectHub/Codex-GPT) 的 `main` 分支。手动交办的修改和每日定时简报都适用。

1. 更新前检查工作区、当前分支和 `origin` 地址。工作区干净时，使用 `git pull --ff-only origin main` 获取远程更新。保留用户已有改动。
2. 完成后核对文档、链接与差异，只暂存本次更新的文件，检查是否包含密钥、个人信息或无关内容。用简短中文说明提交内容。不要夹带其他暂存改动或创建空提交。
3. 使用 `git push origin main` 同步，核对远端 `main` 与本地提交一致。上次因网络失败而未推送的本项目提交也要核实并补推。
4. 若远端地址或分支不符、历史分叉或遇到冲突，保留本地成果，说明原因和未同步的内容。禁止强推或覆盖他人的修改。
