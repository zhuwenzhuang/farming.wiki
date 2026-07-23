# Farming 2：浏览器中的 AI Coding Agent 工作台

English version: [Farming 2: A Browser Workbench for AI Coding Agents](English)

**Farming 是一个开源的远程 Web 工作台，用来在开发机上运行和监督 AI Coding Agent。** Agent、PTY、代码和 Git 状态留在你的开发机上；浏览器把结构化 Chat、真实 Terminal、Project Files、Review、History 和运行状态组织到同一个可以持续返回的工作现场。

[开源仓库](https://github.com/zhuwenzhuang/farming) · [最新发布](https://github.com/zhuwenzhuang/farming/releases/latest) · [完整产品文档](https://github.com/zhuwenzhuang/farming/tree/main/docs/products)

## 60 秒开始

前提：Node.js 22+，并且至少一个受支持的 Coding Agent CLI 已经安装、登录，能在普通 Shell 中运行。

```bash
npm install --global farming-code@latest
farming daemon
```

启动日志会打印带 Token 的鉴权 URL。打开它，选择 **New Agent → Agent → Workspace → Chat 或 Terminal**，再交给它一个真实的小任务。`farming url` 只打印不带 Token 的本机入口，适合已经通过 Cookie 鉴权的浏览器；新浏览器仍需使用启动日志中的鉴权 URL。

> 启动 URL 是访问凭证。不要分享、收藏或粘贴到公开日志，也不要把 Farming 直接暴露到公网。主服务首次鉴权会写入 HttpOnly Cookie，但不会自动移除地址栏里的 Token 参数；鉴权后可手动打开同一个不带 Token 的地址。请使用可信网络，并在跨越不可信网络时叠加 VPN、SSH Tunnel、HTTPS Reverse Proxy 或等价访问控制。

## Farming 解决什么问题

当多个 Agent 同时工作，人的注意力才是稀缺资源。Farming 让你：

- **注意到**：按 Project 和 Agent 组织正在运行、等待介入和可恢复的工作；
- **介入**：从结果展开计划、推理和 Tool Call，必要时立即进入真实 Terminal、文件或 Git 证据；
- **回来继续**：离开浏览器后 Agent 继续运行，之后可从 History、另一台电脑或手机回到同一个现场。

Farming 保留各个 CLI 的真实能力，不把 Terminal 截图伪装成网页，也不把所有 Provider 压成一套虚构的聊天协议。

## 两套界面，同一个 Agent

**Farming Code** 是默认的桌面和手机工作台。它突出结果，把计划、推理、Tool Call、权限请求和 Patch 按需展开，并把 Project Files、Git 和 Review 放在当前任务旁边。

**Farming CRT** 是完整的键盘优先控制室。它用稳定的机位同时展示多个 Agent，可直接打开同一批 Agent 的结构化 Chat 或真实 Terminal，并提供 Search、History、Billing 和显示控制。

两套界面连接同一批 Backend Session。切换 Code 与 CRT 不会重启或复制 Agent。

[Farming Code 指南](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/README.zh_cn.md) · [Farming CRT 指南](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/crt/README.zh_cn.md) · [跨界面能力总览](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/README.zh_cn.md)

## 围绕一个任务理解、介入和 Review

1. **先读结构化结果。** Codex、Claude Code、OpenCode 和 Qoder 的结构化 Chat 保留有序的用户消息、Agent 结果与工具活动；过程可以折叠，但不会丢掉原始顺序和工具证据。
2. **需要时进入真实 Terminal。** xterm.js 渲染原生 PTY，保留 ANSI、全屏 TUI、IME、选择复制、滚动历史和快捷键。Chat / Terminal 是 Runtime 切换，不是展示主题。
3. **回到代码证据。** Project Files 提供文件树、Path / Content Search、Monaco 轻量编辑、Git Changes、Diff 和 Blame。
4. **对具体 Revision 做 Review。** 当前 Review 会分别捕获已跟踪和未跟踪的工作区修改，把 Inline Comment 与 Reviewed State 留在该 Snapshot 上，并可比较后续修复；跨多轮持续跟踪同一组 Finding 的体验仍在完善。

## 离开后继续

Search 同时覆盖当前 Project、Live Agent 和可恢复的 Provider Session。History 合并 Farming Run、已移入 History 的受支持 Agent，以及尚未被 Live Agent 占用的 Provider Session，并按 Identity 去重。

关闭页面不会终止 Agent。独立 Native PTY Host 可以在 Farming Server 正常重启时继续持有受支持的实时 Terminal；浏览器回来后会重新连接并恢复权威屏幕状态。

手机端与窄桌面窗口使用同一套紧凑布局，一次聚焦一个 Chat、Terminal 或 File。它适合检查进度、切换 Agent、阅读结果或补一句短输入，而不是把桌面 IDE 硬塞进窄屏幕。

<p align="center">
  <img src="https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/05-mobile-agent-chat.png" alt="在手机上回到仍在运行的 Farming Code Agent" width="320">
</p>

[手机端指南](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/mobile-guide.zh_cn.md)

## 支持的 Agent

| Agent | 结构化 Chat | 原生 Terminal | History / Resume |
| --- | --- | --- | --- |
| Codex | ACP | ✓ | ✓ |
| Claude Code | ACP | ✓ | ✓ |
| OpenCode | ACP | ✓ | ✓ |
| Qoder | ACP | ✓ | ✓ |
| Qwen Code / Aider / GitHub Copilot CLI / Amazon Q | — | ✓ | 取决于 CLI |
| bash / zsh | — | ✓ | 无 Provider Resume |

Farming 会发现开发机上实际可用的 CLI，不替代它们的安装、登录、凭证或 Provider 账号。

## 信任边界与远程访问

Farming 控制开发机上的真实进程、终端和文件。默认安装使用 Token 保护 HTTP 与 WebSocket，并把启动 Token 保存在 `~/.farming/.session-token` 以供重启复用。

- 只在可信开发机和可信网络中运行；
- 不要把未额外保护的 Farming 端口直接暴露到公网；
- 远程访问优先使用 VPN、SSH Tunnel、HTTPS Reverse Proxy 或等价控制；
- `FARMING_DISABLE_AUTH=1` 只用于可信的本地开发。

[安全与部署边界](https://github.com/zhuwenzhuang/farming/blob/main/SECURITY.md) · [Farming Net 指南](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/net/README.zh_cn.md)

## 版本与下一步

版本特定的变化、校验结果和构建产物统一放在 [Latest Release](https://github.com/zhuwenzhuang/farming/releases/latest)。如果已有 daemon 正在运行，手动升级时先停止旧进程：

```bash
farming stop
npm install --global farming-code@latest
farming daemon
```

继续了解：

- [安装、更新与常用命令](https://github.com/zhuwenzhuang/farming/blob/main/README.zh_cn.md)
- [Farming Code 完整指南](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/README.zh_cn.md)
- [Farming CRT 完整指南](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/crt/README.zh_cn.md)
- [ACP 运行时](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/acp-runtime.zh_cn.md)
- [Review 基础](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/review-foundation.zh_cn.md)
- [贡献指南](https://github.com/zhuwenzhuang/farming/blob/main/CONTRIBUTING.zh_cn.md)

拿一个真实的小任务跑一遍，是判断 Farming 是否适合你的最快方式。
