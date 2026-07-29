# Farming 2: A Browser Workbench for AI Coding Agents

中文版本：[Farming 2：浏览器中的 AI Coding Agent 工作台](Home)

**Farming Code is an open-source, self-hosted browser workspace for running and supervising Codex, Claude Code, OpenCode, and other AI coding agents on a development machine.** It is the default Farming 2 interface. Agents, PTYs, code, and Git state stay on that machine, while the browser organizes structured Chat, real Terminals, Project Files, Review, History, and runtime signals into one work site you can keep returning to.

[Open-source repository](https://github.com/zhuwenzhuang/farming) · [Latest release](https://github.com/zhuwenzhuang/farming/releases/latest) · [Complete product documentation](https://github.com/zhuwenzhuang/farming/tree/main/docs/products)

## Start in 60 Seconds

Prerequisites: Node.js 22.13 LTS (22.x) or Node.js 24+ and at least one usable coding-agent account. Farming can prepare exact Codex and Claude Code executables before startup; OpenCode, Qoder, and other Terminal Agents still require their corresponding CLI to be installed. Provider login, credentials, and account configuration always remain the user's responsibility.

```bash
npm install --global farming-code@latest
farming daemon
```

The startup log prints an authenticated URL containing the token. Open it, choose **New Agent → Agent → Workspace → Chat or Terminal**, then give the Agent one real task. `farming url` prints only a token-free local entry point, so it is for browsers already authenticated by cookie; a new browser still needs the authenticated URL from the startup log.

> Treat the startup URL as an access credential. Do not share, bookmark, or paste it into public logs, and do not expose Farming directly to the public internet. The main service stores an HttpOnly cookie after the first successful authentication, but it does not automatically remove the token query from the address bar; after authentication, you can manually open the same address without the token. Use a trusted network and add a VPN, SSH tunnel, HTTPS reverse proxy, or equivalent access control across untrusted boundaries.

## What Farming Changes

When several Agents work at once, human attention becomes the scarce resource. Farming helps you:

- **Notice**: organize running, waiting, and resumable work by Project and Agent;
- **Intervene**: expand plans, reasoning, and tool calls from the result, then move directly into the real Terminal, files, or Git evidence;
- **Return**: leave the browser while Agents continue, then resume from History, another computer, or a phone.

Farming preserves the real capabilities of each CLI. It does not disguise a Terminal screenshot as a web product or flatten every provider into an invented chat protocol.

## Two Interfaces, the Same Agent

**Farming Code** is the default desktop and mobile workbench. It keeps results prominent, leaves plans, reasoning, tool calls, permission requests, and patches expandable, and places Project Files, Git, and Review beside the current task.

**Farming CRT** is a complete keyboard-first control room. Stable bays make several Agents easy to scan. The same Agents open directly into structured Chat or a real Terminal, with Search, History, Billing, and display controls.

Both interfaces connect to the same backend sessions. Switching between Code and CRT does not restart or duplicate an Agent.

[Farming Code product page](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/README.md) · [Farming CRT product page](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/crt/README.md) · [Cross-interface capability overview](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/README.md)

## Share One Browser Between the Person and Agent

Browser Resources let a person and Agent view and operate the same web page inside Farming. Open **Plugins → Browser** to select an installed Chromium-based system browser, explicitly install a Farming-managed Chromium matched to the current `agent-browser` version, or enter a user-managed loopback CDP endpoint, then enable Browser. Normal Farming installation, update, and startup prepare only the version-locked `agent-browser` runtime; they never download Chromium automatically or ship Playwright, Puppeteer, or a second raw-CDP automation implementation.

With a local source, Browser Resources in one Project share a Farming-owned browser process, isolated profile, login state, and Browser Session. With external CDP, they share a Session connected to the external owner's browser, profile, and login state; Farming owns only the tabs it creates and the connection. In both cases, each Resource remains a separately visible tab. The person can navigate, click, type, and scroll in the Viewer. The Agent discovers the capability with `farming capabilities`, then uses `farming browser` for structured navigation, interaction, inspection, debugging, and Project file transfer. Browser MCP is enabled only when a caller explicitly configures it and is not mounted into every Agent automatically.

Chrome running in Docker uses the same path: the user or Agent owns the container and browser, and exposes CDP through a secure tunnel to a loopback address on the Farming machine. Farming does not access the Docker socket, select images, manage containers, or close an externally owned browser process.

[Farming Browser for Agents](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/browser-agent-cli.md) · [Connect an external CDP browser](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/external-cdp-browser.md) · [Plugins and extension model](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/extension-model.md)

## Understand, Intervene, and Review One Task

1. **Read the structured result first.** Structured Chat for Codex, Claude Code, OpenCode, and Qoder preserves ordered user messages, Agent results, and tool activity. Process detail can fold away without discarding original order or tool evidence. Codex collaboration activity appears as a named `updated` / `finished` timeline; selecting an event expands and focuses its exact Process evidence without presenting internal collaboration events as separate writable Agents.
2. **Enter the real Terminal when needed.** A native PTY rendered with xterm.js preserves ANSI, full-screen TUIs, IME, selection and copy, scrollback, and shortcuts. Chat / Terminal is a runtime switch, not a presentation theme.
3. **Return to code evidence.** Project Files provides a file tree, path and content search, light Monaco editing, Git Changes, Diff, and Blame.
4. **Review a concrete revision.** The current Review flow captures tracked and untracked workspace changes separately, keeps inline comments and reviewed state with that snapshot, and can compare a later fix. Continuous tracking of the same findings across several review rounds is still being developed.

## Leave and Return

Search covers current Projects, live Agents, and resumable provider sessions. History combines Farming runs, supported Agents moved to History, and provider sessions not claimed by a live Agent, deduplicated by identity.

Closing the page does not stop an Agent. A separate native PTY host can retain supported live Terminals across a normal Farming server restart. The browser reconnects and restores the authoritative screen when you return.

Phone and narrow desktop windows use the same compact layout, focusing one Chat, Terminal, or File at a time. It is designed for checking progress, switching Agents, reading a result, or sending a short intervention—not for squeezing a desktop IDE into a narrow screen.

<p align="center">
  <img src="https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/05-mobile-agent-chat.png" alt="Returning to a running Farming Code Agent from a phone" width="320">
</p>

[Farming Code product page](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/README.md)

## Understand Local Agent Token Activity

Farming reads processed-token usage from local Codex and Claude Code history plus the OpenCode session export. The Codex and Claude source histories remain read-only; Farming keeps a disposable, incrementally rebuilt SQLite cache and directory census only for those two local-history sources. OpenCode does not enter that cache. The three sources are combined into fast daily and hourly totals, provider composition, cache share, active days, and peaks.

Processed-token totals include cache reads. This is not a provider invoice and is not promised to equal billed cost. It is designed to answer questions such as “which days and Agents were most active,” “how much context came from cache,” and “where did an unusual peak come from.” A very large Codex or Claude history directory is indexed progressively in the background on first use; later refreshes validate a bounded set of directories and files and resume changed files from verified byte positions.

Farming Code exposes it under **Usage → Activity** at the bottom of the sidebar:

<p align="center">
  <img src="https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/15-code-usage-activity.png" alt="Farming Code 52-week token activity, hourly distribution, and summaries" width="900">
</p>

Farming CRT uses the same usage result in **Billing**, with control-room-style selected-day detail, provider shares, quota windows, and live channels:

<p align="center">
  <img src="https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/crt/assets/06-crt-billing-days.png" alt="Farming CRT token heatmap, selected-day detail, and provider channels" width="900">
</p>

[Farming Code product page](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/README.md) · [Farming CRT product page](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/crt/README.md)

## Supported Agents

| Agent | Structured Chat | Native Terminal | History / resume |
| --- | --- | --- | --- |
| Codex | ACP | Yes | Yes |
| Claude Code | ACP | Yes | Yes |
| OpenCode | ACP | Yes | Yes |
| Qoder | ACP | Yes | Yes |
| Qwen Code / Aider / GitHub Copilot CLI / Amazon Q | — | Yes | CLI-dependent |
| bash / zsh | — | Yes | No provider resume |

Farming prepares and verifies exact Codex and Claude Code executables before startup and discovers other CLIs that exist on the development machine. It does not replace provider login, credentials, or account configuration, and it does not replace installation of OpenCode, Qoder, or other Terminal Agent CLIs.

## Trust Boundary and Remote Access

Farming controls real processes, terminals, and files on the development machine. The default installation protects HTTP and WebSocket traffic with a token and stores the startup token in `~/.farming/.session-token` for reuse across restarts.

- Run it only on a trusted development machine and network.
- Do not expose an otherwise unprotected Farming port directly to the public internet.
- Prefer a VPN, SSH tunnel, HTTPS reverse proxy, or equivalent control for remote access.
- Use `FARMING_DISABLE_AUTH=1` only for trusted local development.

[Security and deployment boundary](https://github.com/zhuwenzhuang/farming/blob/main/SECURITY.md) · [Farming Net guide](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/net/README.md)

## Releases and Next Steps

Version-specific changes, verification results, and build artifacts live in the [Latest Release](https://github.com/zhuwenzhuang/farming/releases/latest). npm installations can use the two-stage flow in **Settings → Updates**: **Prepare** downloads and verifies the new version plus its version-locked Codex, Claude Code, and `agent-browser` startup dependencies in separate staging while the current service stays available; only **Restart to update** applies the new version and restarts Farming. A preparation failure leaves the old service untouched, and a failed npm directory switch restores the previous package. Source checkouts, standalone executables, and app bundles do not use in-app self-update and must follow their manual deployment path.

For a manual upgrade, finish the install first and ask the daemon to switch only after installation succeeds:

```bash
npm install --global farming-code@latest
farming daemon
```

Continue with:

- [Installation, updates, and useful commands](https://github.com/zhuwenzhuang/farming/blob/main/README.md)
- [Farming Code product page](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/README.md)
- [Farming CRT product page](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/crt/README.md)
- [ACP runtime](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/acp-runtime.md)
- [Review foundation](https://github.com/zhuwenzhuang/farming/blob/main/docs/products/code/review-foundation.md)
- [Contributing guide](https://github.com/zhuwenzhuang/farming/blob/main/CONTRIBUTING.md)

Running one real task is the fastest way to decide whether Farming fits your workflow.
