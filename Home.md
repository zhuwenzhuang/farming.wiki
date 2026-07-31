# Farming 2：浏览器中的 AI Coding Agent 工作台

English version: [Farming 2: A Browser Workbench for AI Coding Agents](English)

**Farming Code 是一个开源、自托管的浏览器工作区，用来在开发机上运行和监督 Codex、Claude Code、OpenCode 及其他 AI Coding Agent。** 它是 Farming 2 的默认界面；Agent、PTY、代码和 Git 状态留在你的开发机上，浏览器把结构化 Chat、真实 Terminal、Project Files、Review、History 和运行状态组织到同一个可以持续返回的工作现场。

[开源仓库](https://github.com/zhuwenzhuang/farming) · [最新发布](https://github.com/zhuwenzhuang/farming/releases/tag/v2.2.32) · [完整产品文档](https://github.com/zhuwenzhuang/farming/tree/main/docs/products)

## 60 秒开始

前提：Node.js 22.13 LTS（22.x）或 Node.js 24+，以及至少一个可用的 Coding Agent 账号。Farming 可以在启动前准备版本精确的 Codex 与 Claude Code Executable；OpenCode、Qoder 和其他 Terminal Agent 仍需要对应 CLI 已安装。Provider 登录、凭证和账号配置始终由用户负责。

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

[Farming Code 产品页面](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/README.zh_cn.md) · [Farming CRT 产品页面](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/crt/README.zh_cn.md) · [跨界面能力总览](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/README.zh_cn.md)

## 人和 Agent 共享同一个浏览器

Browser Resource 让人和 Agent 在 Farming 中查看、操作同一个网页。Browser 默认关闭；进入 **插件 → 浏览器**，可以选择 Farming 发现到的本机 Chromium 系浏览器，或始终可见的 **Isolated Browser**。普通用户界面不暴露 Raw CDP 配置。已选择的本机浏览器消失时，Browser 会明确变为不可用，不会静默切换到另一份本机安装或隔离来源。

每个存活 Agent 拥有自己的 Browser Resource。同一 Agent、同一 Browser Source 下的多个 Resource，是同一个 `agent-browser` Session 中的带标签 Tab；不同 Agent 不共享 Session、Profile、Cookie 或 Storage。使用 Isolated Browser 时，Agent 可见的 Computer 是唯一容器和桌面 Owner；Farming 显式准备版本锁定的 Computer Image 与 Linux Chromium Cache，通过宿主回环 Relay 连接同一份锁定版 `agent-browser`。停止 Browser 会关闭 Tab 与 Browser Session，但不会隐藏或删除 Agent 的 Computer。

用户可以在 Viewer 中导航、点击、输入和滚动。Browser 启用后，新建 ACP Session 会自动获得对应的结构化 Browser 能力；Terminal Agent 通过 `farming capabilities` 与 `farming browser` 发现并操作同一身份。Farming 的正常安装、更新和启动只准备版本锁定的 `agent-browser` Runtime，不会自动下载 Chromium；准备 Isolated Browser 是显式操作，并在 Docker 不可用时直接说明要求。Farming 不在 Production Package 中加入 Playwright、Puppeteer、WebDriver 或第二套 Raw CDP 实现。

[Farming Browser Agent CLI](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/browser-agent-cli.zh_cn.md) · [Computer 与隔离 Browser](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/computer-use.zh_cn.md) · [插件与 Extension 模型](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/extension-model.zh_cn.md)

## 查看 Agent Home 中的扩展

**插件 → 扩展**按 Agent Home 展示 Farming 能够从 Provider 原生目录中确认的 Skill、MCP、Hook、Plugin 与 Command。它支持 Agent Plugins v1，以及 Codex、Claude 和 Qoder 等原生布局；每一项都保留相对 Home 的来源文件，并可直接在现有 Home 编辑器中打开。

第一版目录刻意保持只读。Farming 只在 Provider 原生配置明确给出时显示“已启用”或“已停用”，其余显示“已配置”；它不维护第二套 Enablement、不推测 Runtime 是否正在运行，也不会展示 Provider 可能忽略的假开关。即使对应 CLI 当前不可执行，已经注册的 Home 仍然可见。

## 围绕一个任务理解、介入和 Review

1. **先读结构化结果。** Codex、Claude Code、OpenCode 和 Qoder 的结构化 Chat 保留有序的用户消息、Agent 结果与工具活动；过程可以折叠，但不会丢掉原始顺序和工具证据。Codex 协作活动会显示为具名的 `updated` / `finished` 时间线；点击事件会展开并聚焦对应的准确 Process 证据，但不会把内部协作事件伪装成独立可写 Agent。
2. **需要时进入真实 Terminal。** xterm.js 渲染原生 PTY，保留 ANSI、全屏 TUI、IME、选择复制、滚动历史和快捷键。Chat / Terminal 是 Runtime 切换，不是展示主题。
3. **回到代码证据。** Project Files 提供文件树、Path / Content Search、Monaco 轻量编辑、Git Changes、Diff 和 Blame。
4. **对具体 Revision 做 Review。** 当前 Review 会分别捕获已跟踪和未跟踪的工作区修改，把 Inline Comment 与 Reviewed State 留在该 Snapshot 上，并可比较后续修复；跨多轮持续跟踪同一组 Finding 的体验仍在完善。

## 离开后继续

Search 同时覆盖当前 Project、Live Agent 和可恢复的 Provider Session。History 合并 Farming Run、已移入 History 的受支持 Agent，以及尚未被 Live Agent 占用的 Provider Session，并按 Identity 去重。

关闭页面不会终止 Agent。独立 Native PTY Host 可以在 Farming Server 正常重启时继续持有受支持的实时 Terminal；浏览器回来后会重新连接并恢复权威屏幕状态。

手机端与窄桌面窗口使用同一套紧凑布局，一次聚焦一个 Chat、Terminal 或 File。它适合检查进度、切换 Agent、阅读结果或补一句短输入，而不是把桌面 IDE 硬塞进窄屏幕。回归套件现已覆盖 iPhone WebKit 下的长 Chat、Terminal 往返、文件、Permission、Authentication、Fork 与后台连续性等 Production-shaped 场景。

<p align="center">
  <img src="https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/05-mobile-agent-chat.png" alt="在手机上回到仍在运行的 Farming Code Agent" width="320">
</p>

[Farming Code 产品页面](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/README.zh_cn.md)

## 了解本机 Agent 的 Token 活动

Farming 从开发机上的 Codex、Claude Code 本地历史和 OpenCode Session Export 中读取 Processed Token 用量。Codex 与 Claude 的原始历史始终保持只读；Farming 只为这两类本地历史维护一份可自动重建的增量 SQLite Cache 和目录清单。OpenCode 不进入这份 Cache。三者最终汇总成按天、按小时的总量、Provider 构成、缓存占比、活跃日期和峰值。

Processed Token 总量包含 Cache Read。这不是 Provider 账单，也不承诺等同于实际费用。它更适合回答“最近哪些天和哪些 Agent 最活跃”“上下文缓存占了多少”“一次异常峰值来自哪里”。第一次面对很大的 Codex/Claude 历史目录时会在后台逐步建立索引；之后只验证有界的一批目录和文件，并从已校验的字节位置继续。

Farming Code 把它放在侧栏底部的 **Usage → Activity**：

<p align="center">
  <img src="https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/15-code-usage-activity.png" alt="Farming Code 的 52 周 Token 活动、小时分布和摘要" width="900">
</p>

Farming CRT 的 **Billing** 使用同一份用量结果，同时保留控制室式的日期详情、Provider Share、Quota Window 和实时 Channel：

<p align="center">
  <img src="https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/crt/assets/06-crt-billing-days.png" alt="Farming CRT 的 Token 热力图、选中日期详情和 Provider Channel" width="900">
</p>

[Farming Code 产品页面](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/README.zh_cn.md) · [Farming CRT 产品页面](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/crt/README.zh_cn.md)

## 支持的 Agent

| Agent | 结构化 Chat | 原生 Terminal | History / Resume |
| --- | --- | --- | --- |
| Codex | ACP | ✓ | ✓ |
| Claude Code | ACP | ✓ | ✓ |
| OpenCode | ACP | ✓ | ✓ |
| Qoder | ACP | ✓ | ✓ |
| Qwen Code / Aider / GitHub Copilot CLI / Amazon Q | — | ✓ | 取决于 CLI |
| bash / zsh | — | ✓ | 无 Provider Resume |

Farming 会在启动前准备并校验版本精确的 Codex 与 Claude Code Executable，也会发现开发机上实际可用的其他 CLI。它不替代任何 Provider 的登录、凭证或账号配置，也不替代 OpenCode、Qoder 和其他 Terminal Agent 的 CLI 安装。

## 信任边界与远程访问

Farming 控制开发机上的真实进程、终端和文件。默认安装使用 Token 保护 HTTP 与 WebSocket，并把启动 Token 保存在 `~/.farming/.session-token` 以供重启复用。

- 只在可信开发机和可信网络中运行；
- 不要把未额外保护的 Farming 端口直接暴露到公网；
- 远程访问优先使用 VPN、SSH Tunnel、HTTPS Reverse Proxy 或等价控制；
- `FARMING_DISABLE_AUTH=1` 只用于可信的本地开发。

[安全与部署边界](https://github.com/zhuwenzhuang/farming/blob/main/SECURITY.md) · [Farming Net 指南](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/net/README.zh_cn.md)

## 版本与下一步

版本特定的变化、校验结果和构建产物统一放在 [Latest Release](https://github.com/zhuwenzhuang/farming/releases/tag/v2.2.32)。npm 安装可以在 **设置 → 更新** 中使用两阶段流程：先把新版本及其版本锁定的 Codex、Claude Code 和 `agent-browser` 启动依赖下载、校验到独立 Staging，当前服务继续运行；只有用户再点击 **重启并应用** 才会应用新版本并重启。如果准备失败，旧服务保持不变；如果 npm 目录切换失败，Farming 会恢复旧包。源码、Standalone 与 App Bundle 不使用应用内自更新，应通过各自的手动部署流程升级。

手动升级时先完成安装，只有安装成功后再让 daemon 切换到新版本：

```bash
npm install --global farming-code@latest
farming daemon
```

继续了解：

- [安装、更新与常用命令](https://github.com/zhuwenzhuang/farming/blob/main/README.zh_cn.md)
- [Farming Code 产品页面](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/README.zh_cn.md)
- [Farming CRT 产品页面](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/crt/README.zh_cn.md)
- [ACP 运行时](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/acp-runtime.zh_cn.md)
- [Review 基础](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/review-foundation.zh_cn.md)
- [贡献指南](https://github.com/zhuwenzhuang/farming/blob/main/CONTRIBUTING.zh_cn.md)

拿一个真实的小任务跑一遍，是判断 Farming 是否适合你的最快方式。
