# Farming 2: A Codex / Claude Code Remote Workbench in Your Browser

中文版本：[Farming 2：浏览器里的 Codex / Claude Code 远程工作台](Home)

Open source repository: [farming](https://github.com/zhuwenzhuang/farming)

Downloads: [Farming releases](https://github.com/zhuwenzhuang/farming/releases/tag/v2.0.5)

On Linux, Farming requires [glibc 2.28](https://github.com/liuliping0315/glibc2.28_for_CentOS7.git) or newer.

![Farming](https://raw.githubusercontent.com/zhuwenzhuang/farming/main/public/farming-2/images/avatar-watercolor-v1-bee-garden.png)

---

If you already hand real development work to Codex or Claude Code, you quickly run into a very practical problem: the work site gets split apart.

The agent runs in an SSH terminal, code lives in an IDE, status sits in another window, and long-running tasks on a remote Linux development machine stop feeling connected to the laptop or phone you are actually using. When you step away from the desk, checking progress or sending one short follow-up becomes harder than it should be.

**Farming 2 has a direct goal: put remote terminals, Codex / Claude Code, project files, search, lightweight editing, git blame, usage signals, and machine status into one browser workbench. Deploy it on the remote machine, keep coding agents alive there, and let the human re-enter the live work site from desktop or mobile.**

![Farming Code workspace](https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/01-code-workspace.png)

## What It Helps With

After assigning a task to an agent, the human usually needs to:

- see whether the agent is running, waiting, stale, or finished;
- open files mentioned by the agent and inspect a few lines;
- search for related files or symbols;
- check git blame to understand where a line came from;
- send one follow-up to steer the task back on track;
- close the laptop and later check progress from a phone.

Farming 2 pulls those actions into a single remote workbench. Agents, shells, files, and git state stay on the development machine; the desktop or mobile browser is only the entry point. You can think of it as a multi-agent management experience similar to desktop Codex, combined with a lightweight VS Code-style file and editor surface.

## Core Capabilities

### 1. Start Real Agents From The Browser

Farming can start Codex, Claude Code, bash, and zsh sessions from the browser. The commands still run on the development machine; the browser handles viewing and control.

![Start agent picker](https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/02-start-agent-picker.png)

When starting a session, choose a workspace and Farming places that session into the same project workbench.

![Start agent workspace](https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/03-start-agent-workspace.png)

The target machine should already have Codex / Claude Code installed and logged in, so `codex` or `claude` works from a normal SSH shell.

Session history lets you resume agents that already ran on the machine without memorizing resume IDs.

### 2. Terminal, Files, And State In One Page

The Farming Code skin places live terminals, project files, agent lists, the composer, usage signals, and machine status together.

Before Farming, when an agent printed `path:line`, you usually switched to an IDE and found the file manually. In Farming, you can open, search, inspect, and lightly edit from the same workbench.

### 3. Files, Search, Editor, And Git Blame

Farming 2 includes a project file tree, file search, a Monaco editor, git diff, and git blame. The intent is not to replace a full IDE. It covers the high-frequency intervention loop while supervising agents: inspect files, jump to a line, search code, make a small edit, and understand who last changed a line.

![Files editor blame](https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/04-files-editor-blame.png)

### 4. Mobile Access To The Same Work Site

The mobile view is meant for checking progress, switching sessions, starting a simple shell, or sending a short input while away from the desk.

Projects, agents, files, and search live in a drawer; the main area focuses on one terminal or file view at a time.

![Mobile agent chat](https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/05-mobile-agent-chat.jpg)

![Mobile files sidebar](https://raw.githubusercontent.com/zhuwenzhuang/farming/main/docs/products/code/assets/06-mobile-files-sidebar.jpg)

### 5. Main Agent

Farming keeps the longer-term Main Agent idea from Farming 1: a supervising agent can observe other agents, summarize activity, and coordinate multiple Farming agents when useful.

Whether Main Agent becomes the main task entry point still needs further exploration, especially in the Hive skin.

## One-Minute Start

Put Farming on a Linux development machine where Codex / Claude Code already works:

```bash
chmod +x farming
./farming daemon
```

The startup log prints a browser URL:

```text
http://linux-host:6694/farming?token=random-readable-passphrase
```

Open the URL, click `New Agent`, choose `Codex` / `Claude Code` / `bash` / `zsh`, fill in the workspace, and enter the remote workbench.

Linux app bundle:

```bash
tar -xzf farming-2.tar.gz
cd farming-2
./farming
```

## Security And Deployment Boundary

Farming controls real terminals and agent processes on the target machine. It is designed for trusted development machines and trusted networks.

By default, Farming generates a random startup token that protects both HTTP pages and WebSocket connections. In Chinese time zones, the token defaults to a Chinese haiku-style passphrase, which is easier to copy than a long hexadecimal secret.

For cross-network access, use an additional layer such as VPN, SSH tunnel, HTTPS reverse proxy, or network ACLs.

## Architecture

Farming 2, like Farming 1, separates product skins from backend capabilities. Skins organize the experience; the shared backend owns the real remote capabilities. Farming Code is the current default skin.

<img width="1672" height="741" alt="Farming 2 architecture" src="https://github.com/user-attachments/assets/37029746-feba-4926-bfbd-06770980200a" />

This structure keeps the core stable while allowing product skins to change. Terminal IO, agent lifecycle, files, git, usage collection, and token auth are maintained once. Farming Code organizes those capabilities into a Codex / Claude Code remote workbench; other skins can reuse the same backend for different task workflows.

## Why It Is Worth Trying

For teams whose code mainly lives on remote Linux development machines, Farming 2 offers a different shape of workflow.

Traditional terminal tools connect to the remote machine, but they are still raw channels. They can run commands and show output, but managing multiple agents, files, state, and history quickly becomes rough.

Local coding-agent apps on macOS can feel more complete, but when they operate remote code through SSH, the agent is not truly standing next to the code. Files, terminal state, and project context are still one layer away.

Farming 2 puts the Agent Web UI beside the remote code:

```text
Code and agents run on the remote machine
Farming manages terminals, files, and state on that same machine
Desktop or mobile browsers re-enter that live remote work site
```

It is not trying to replace every terminal or every local agent app. It gives Codex / Claude Code a more natural Web UI when remote development is the center of gravity.

If you already use Codex or Claude Code on a development machine, try one real small task: let the agent run remotely, then use Farming to watch output, inspect files, check blame, and send one follow-up. The experience is easier to judge from that loop than from any slogan.
