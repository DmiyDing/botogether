<p align="center"><img src="assets/mark.png" width="72" alt="Botogether" /></p>
<h1 align="center">Botogether</h1>
<p align="center"><strong>本地优先的 AI 智能体协作桌面应用，支持 Mac 和 Windows。</strong></p>
<p align="center">用 Claude Code、Codex、Cursor 等工具创建助手，让它们在同一个项目里分工、复查，交付可核对的文件。</p>
<p align="center">简体中文 · <a href="README.en.md">English</a></p>

<p align="center">
  <strong><a href="https://github.com/DmiyDing/botogether/releases/download/v0.1.0-preview.16/Botogether-0.1.0-preview.16-mac-arm64.dmg">下载 Apple 芯片 Mac 版（DMG）</a></strong><br />
  <strong><a href="https://github.com/DmiyDing/botogether/releases/download/v0.1.0-preview.16/Botogether-0.1.0-preview.16-win-x64.exe">下载 Windows x64 版（EXE）</a></strong>
</p>
<p align="center"><a href="https://botogether.dingdada.dev/">官网</a> · <a href="https://github.com/DmiyDing/botogether/releases/tag/v0.1.0-preview.16">preview.16 发行说明</a> · <a href="#安装帮助">安装帮助</a> · <a href="https://github.com/DmiyDing/botogether/releases">所有版本</a></p>

应用免费使用，所选工具或模型服务可能另行收费。

官网新增中英双语专题：Grok Bot 免费本地平替、Botogether vs OpenBot。对比本机协作、独立核对与 CodeBuddy 支持，并说明 Cursor Agent 与独立 Grok Build CLI 的接入边界。

## 试试让两位助手一起做

> 给这个项目补一份安装指南。请一位助手写初稿，再请另一位对照实际项目，检查命令和步骤。

你也可以让一位助手修改代码，另一位专门检查边界情况和测试覆盖。需要改分工时，直接用 `@` 点名。文件任务完成后，可以打开、预览或下载交付文件。

![Botogether 群聊中的分工、执行和检查](assets/demo/zh-CN/group.gif)

## preview.16 公开预览

preview.16 已公开发布，支持 Apple Silicon Mac ARM64 与 Windows x64；Intel Mac 继续暂停。Mac 版没有 Developer ID 签名与 Apple 公证，Windows 版没有发布者代码签名。

- 群聊支持更明确的分工、独立核对与完成结果展示。
- 原生工具安装、登录与更新的失败恢复更清晰。
- 文件结果支持保存的静态预览；页面脚本和外部资源受限，交互仍需单独验证。
- 官网补充三篇双语指南：有界分工与独立核对、多工具共享工作区、授权边界与文件保护。

## 从一个小任务开始

- **已经在用 AI 工具**　打开「设置 → 智能体」，查看本机检测到的工具。用左侧 `+` 创建助手。想试分工，就建一个群聊、选择项目目录并加入至少两位助手。
- **第一次用 AI 工具**　在应用里点「免费开始」，安装 OpenCode，选择当时可用的免费模型。先开一个单聊，让助手为你熟悉的项目整理一份文件，打开结果看看。

[完整入门指南](docs/getting-started.md) · [常见安装问题](docs/troubleshooting.md) · [数据与隐私](docs/privacy.md)

## 界面预览

![从免费助手开始](assets/screenshots/zh-CN/welcome.png)
![群聊中的任务分工](assets/screenshots/zh-CN/group.png)
![查看与管理智能体](assets/screenshots/zh-CN/agents.png)
![预览交付文件](assets/screenshots/zh-CN/showcase.png)

## 工具、数据和许可

- **接入已有工具**　可接入 Claude Code、Codex CLI、Cursor Agent、OpenCode 等本机工具。登录、模型可用性和费用由所选工具或服务商管理。
- **对话和结果存本机**　Botogether 在本机保存对话、配置与文件快照。使用云端模型时，所选智能体可能把任务所需数据发给对应模型服务。[隐私说明](docs/privacy.md)
- **公开下载和使用指南**　桌面应用按[专有发行许可](LICENSE.md)分发，应用源码由项目维护者私有维护。

## 安装帮助

<details>
<summary>首次启动被拦截？Mac 与 Windows 操作说明</summary>

仅从[官方 Releases](https://github.com/DmiyDing/botogether/releases) 下载，并核对下方校验和。

**Mac：** 打开 DMG，将 Botogether 拖入「应用程序」并尝试打开。如 macOS 拦截，前往「系统设置 → 隐私与安全性」，找到 Botogether 的提示，点击「仍要打开」。[Apple 官方说明](https://support.apple.com/zh-cn/102445)

**Windows：** 运行 EXE。如出现「Windows 已保护你的电脑」，核对来源后点「更多信息 → 仍要运行」。如被 Smart App Control 或单位策略阻止，请保留保护并反馈提示。[Microsoft 官方说明](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)

遇到「已损坏」或恶意软件警告，请重新核对下载，不要忽略。

</details>

<details>
<summary>校验和与备用下载</summary>

- **Mac ARM64 preview.16：** [ZIP](https://github.com/DmiyDing/botogether/releases/download/v0.1.0-preview.16/Botogether-0.1.0-preview.16-mac-arm64.zip) · [SHA256SUMS](https://github.com/DmiyDing/botogether/releases/download/v0.1.0-preview.16/Botogether-0.1.0-preview.16-mac-arm64-SHA256SUMS.txt)
- **Windows x64 preview.16：** [ZIP](https://github.com/DmiyDing/botogether/releases/download/v0.1.0-preview.16/Botogether-0.1.0-preview.16-win-x64.zip) · [SHA256SUMS](https://github.com/DmiyDing/botogether/releases/download/v0.1.0-preview.16/Botogether-0.1.0-preview.16-win-x64-SHA256SUMS.txt)
- **Intel Mac：** 暂停新构建，保留[历史 preview.7](https://github.com/DmiyDing/botogether/releases/tag/v0.1.0-preview.7)（实验版本）

Mac 核对：`shasum -a 256 文件名`；Windows 核对：`Get-FileHash -Algorithm SHA256 文件名`

</details>

---

## 反馈与参与

遇到问题？在 [Issues](https://github.com/DmiyDing/botogether/issues) 里告诉我，附上版本号、系统和复现步骤。Issues 公开可见，请勿上传凭据或私人文件。

[发行许可](LICENSE.md) · [隐私说明](docs/privacy.md) · [项目致谢](docs/getting-started.md#acknowledgments)
