# Mac mini Remote AI Dev Server

> One always-on Mac mini server. Persistent AI coding sessions across all your Macs and PCs over Tailscale, OpenSSH, and `tmux`.

- **Live Visual Workflow:** https://somratpro.github.io/remote-development-skill/
- **Automated Setup Prompt:** [SETUP-PROMPT.md](./SETUP-PROMPT.md)

## Overview

Keep all repositories, Git state, and running AI agent sessions on your central **Mac mini** (`24/7` awake on AC power), and attach natively from your **Office Mac**, **Laptop Mac**, or **Windows** machine with zero screen-sharing lag.

### Supported Workflows
- **Persistent CLI Sessions (`tmux`):** `s-claude` (Claude Code), `s-codex` (Codex CLI), `s-agy` (Antigravity CLI), and `s-hermes` (Hermes Agent), plus `s-new`, `s-projects`, `s-list`, and `s-ssh`.
- **Native Desktop Apps:** VS Code Remote-SSH, Claude Desktop SSH, ChatGPT / Codex Desktop SSH, and Antigravity Remote Control.
- **Installed-Only Safety:** Configures only AI tools and agents already present on each machine without silently downloading or bootstrapping new AI products.

## Quick Setup

1. **On your Main Mac mini (Once):**
   Open [SETUP-PROMPT.md](./SETUP-PROMPT.md) — or click **Copy Setup Prompt** on the [live workflow diagram](https://somratpro.github.io/remote-development-skill/) — and paste it into your AI agent on the Mac mini.
2. **On your Office Mac, Laptop, or Windows PC (Per Client):**
   Paste the **Client Setup Prompt** generated at the end of Step 1 to set up Tailscale, passwordless SSH (`main-mac`), and matching `s-*` commands.
3. **Work from Anywhere:**
   Run `s-claude <project>`, `s-codex <project>`, `s-agy <project>`, or `s-hermes <project>` from any machine to attach to the exact same live session.

## Repository Structure

| File | Purpose |
| :--- | :--- |
| [workflow.html](./workflow.html) | Interactive visual architecture diagram (deployed to GitHub Pages) |
| [SETUP-PROMPT.md](./SETUP-PROMPT.md) | Two-stage automated server + client setup prompt |
| [.github/workflows/pages.yml](./.github/workflows/pages.yml) | GitHub Actions CI workflow for GitHub Pages |
