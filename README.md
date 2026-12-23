# OpsTether — Linux Server Management over MCP

<img src="assets/opstether-icon.png" alt="OpsTether icon" width="96" height="96">

Connect ChatGPT to your Linux servers through the **Model Context Protocol (MCP)** and OAuth. Inspect system health, work in persistent terminals, manage systemd services and Docker containers, and operate on files through the OpsTether hosted service.

[Website](https://opstether.m2g.pro/) · [Dashboard](https://opstether.m2g.pro/dashboard) · [Getting started](docs/GETTING_STARTED.md) · [Service docs](https://opstether.m2g.pro/docs) · [Telegram support](https://t.me/OpsTetherBot?start=support)

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/shuhlab/opstether)
[![M8ven Score](https://m8ven.ai/badge/mcp/shuhlab-opstether-18xxo5?v=4e97e20bd711cd1e4d06564a63f94536)](https://m8ven.ai/mcp/shuhlab-opstether-18xxo5?s=readme)

This repository is the public documentation showcase for a **proprietary hosted service**. Backend and agent/client source code are not distributed here. See [Proprietary notice](PROPRIETARY_NOTICE.md).

**Status:** public beta, accessed through the website and a direct MCP connection. OpsTether is not listed in the OpenAI Directory. Custom MCP availability depends on your client account, plan and workspace permissions.

![OpsTether public website](assets/opstether-website.jpg)

## What OpsTether provides

- Persistent terminal sessions that retain the working directory, environment and interactive process state between tool calls.
- Shell execution, system resource inspection and process management.
- systemd service status, logs and administrative actions.
- Docker inspection and container operations.
- File and directory operations, HTTP health checks, usage reporting and audit metadata.
- An outbound agent connection, so OpsTether does not require an inbound SSH port.

OAuth connects your AI client to your OpsTether account. Server access is scoped to the authenticated organization. Use the same account in the dashboard and your AI client to access your paired servers.

## Free companion skill for AI agents

A free [OpsTether Linux Operations skill](skills/opstether-linux-operations/SKILL.md) describes safe server selection, health checks and approval before changes. It is a **text-only companion**, not a replacement for the separately hosted OpsTether MCP server. Users must configure OAuth and pair their own authorized Linux server. The Agensi marketplace ZIP includes additional setup and operational-playbook files.

## Claude Code / Claude companion skill

Claude Code plugin catalog: `claude plugin marketplace add ShuhLab/OpsTether`, then `claude plugin install opstether@shuhlab-ops`. Plugin manifest and marketplace validation both pass in Claude Code.


OpsTether now publishes a **free Agent Skill for Claude Code** with safe Linux diagnostics, server selection, systemd, Docker and persistent terminal workflows.

- [Get the free ZIP](https://opstether.m2g.pro/downloads/opstether-linux-ops-latest.zip) or [view SKILL.md](skills/opstether-linux-ops/SKILL.md).
- [Claude Code and Claude connection guide](docs/CLAUDE.md).
- The skill runs instructions in the AI client; it **does not host the MCP server or grant an OpsTether account**. The user must connect the separate OpsTether service with OAuth.
- **Status:** free skill and Claude Code plugin published; Claude-specific public OAuth client registered and server-side PKCE/token flow tested (2026-11-16). Interactive login through Claude apps is **not yet independently verified**. Do not treat this as guaranteed connector support on every Claude plan or client.
- **Agensi status (verified 23 Dec 2026):** the free [OpsTether Linux Operations skill is publicly listed](https://www.agensi.io/skills/opstether-linux-operations). Installing the skill is separate from connecting the hosted MCP service via OAuth.

### Install the free skill with Skills CLI

`skills.sh` / Vercel's open skills installer discovers the public `opstether-linux-ops` skill. The install path has been verified in a clean Claude Code project:

```sh
npx skills add ShuhLab/OpsTether --skill opstether-linux-ops --agent claude-code --yes
```

Installing a skill does **not** connect the hosted MCP server. Sign into OpsTether separately through OAuth as explained in the [Claude setup guide](docs/CLAUDE.md). The installer can also discover the independent `opstether-linux-operations` entry; select `--skill opstether-linux-ops` for this package.

**Agensi:** [Submission details and checklist](docs/AGENSI_LISTING.md). The free [listing is live on Agensi](https://www.agensi.io/skills/opstether-linux-operations). Subsequent versions remain subject to marketplace review.

### Updates without reinstalling

**OpsTether auto-update is available:** the canonical skill is automatically versioned and packaged in GitHub Actions, and the [latest standalone ZIP](https://opstether.m2g.pro/downloads/opstether-linux-ops-latest.zip) and [Agensi-format ZIP](https://opstether.m2g.pro/downloads/opstether-linux-ops-agensi-latest.zip) are refreshed from GitHub every 15 minutes with checksum validation. [Current release manifest](https://opstether.m2g.pro/downloads/opstether-skill-latest.json).

Claude Code users install `opstether@shuhlab-ops` once, then enable auto-update for **shuhlab-ops** in `/plugin → Marketplaces`. Agensi users automatically receive the newest approved live skill, while we submit each creator update to the same listing for review. The hosted MCP server is updated independently. **[Update setup, limitations and rollback](docs/AUTO_UPDATE.md).**

## Connect ChatGPT

1. Open the [dashboard](https://opstether.m2g.pro/dashboard) and sign in or create an account.
2. Select **Connect server**, review the generated installation command, and run it on a Linux server you are authorized to administer.
3. Where custom MCP is available in ChatGPT, open **Plugins → + → Add custom MCP server**. Use `https://opstether.m2g.pro/mcp`, choose OAuth and enter client ID `opstether-chatgpt`. Leave the client secret empty. Complete sign-in with the same OpsTether account.
4. Ask the client to list your connected servers, then request the operation you need.

Read the [Getting started guide](docs/GETTING_STARTED.md) for the exact scopes, callback and connection checks. Other OAuth clients require a compatible client registration; automatic registration is disabled.

## Example requests

Start by identifying the intended server, then ask for a bounded operation:

| Task | Example request |
| --- | --- |
| Server inventory | “List my connected servers and show which are online.” |
| System health | “Show CPU, memory, disk usage and uptime on this server.” |
| Service diagnosis | “Show the nginx service status and its last 50 journal lines.” |
| Containers | “List Docker containers, then inspect the container I select.” |
| Persistent shell | “Open a terminal in my project directory and run `pwd`. Keep the session open.” |
| HTTP check | “Check `https://example.com` from this server and report the status and latency.” |

Service and container operations require the corresponding software to be present on the selected server. Access and usage limits follow the current account entitlement shown in the dashboard.

## Administrative access

The Linux installation flow requires explicit acceptance of **root access**. A connected AI can then run programs, modify or delete files, change system and network configuration, and stop services with the privileges of the agent. Review the installation command and authorize only the actions you intend to perform. Use OpsTether only on infrastructure you own or are authorized to administer.

See [Security](SECURITY.md) for reporting guidance and the access model.

## Service and support

| Resource | Link |
| --- | --- |
| Hosted service | [opstether.m2g.pro](https://opstether.m2g.pro/) |
| Dashboard | [Open dashboard](https://opstether.m2g.pro/dashboard) |
| Service documentation | [Docs](https://opstether.m2g.pro/docs) |
| Support | [Support instructions](https://opstether.m2g.pro/support) |
| Privacy | [Privacy policy](https://opstether.m2g.pro/privacy) |
| Terms | [Service terms](https://opstether.m2g.pro/terms) |
| Security | [Service security information](https://opstether.m2g.pro/security) |

For help, open [@OpsTetherBot](https://t.me/OpsTetherBot?start=support), use `/support`, and send the question you want to share with the service operator. Replies are delivered through the bot. Keep passwords, access tokens, private keys and installation credentials out of support messages.

## Languages

The public website opens in English. Its home page, connection guide, support, privacy, terms and security pages are also available in Russian, Spanish, Portuguese, German, French, Simplified Chinese, Arabic, Hindi and Turkish. Use the language menu to keep the page you are reading; Arabic uses a right-to-left layout.

The Telegram bot offers the same ten languages through `/language`. The account dashboard is currently in English, and the connection guide preserves the actual English interface labels used during setup.
