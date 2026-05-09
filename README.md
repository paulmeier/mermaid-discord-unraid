# mermaid-discord-unraid

<p align="center">
  <img src="icons/mermaid-discord-bot.png" alt="Mermaid Discord Bot" width="200" />
</p>

[![Lint](https://github.com/paulmeier/mermaid-discord-unraid/actions/workflows/lint.yml/badge.svg)](https://github.com/paulmeier/mermaid-discord-unraid/actions/workflows/lint.yml)
[![CI](https://github.com/paulmeier/mermaid-discord-unraid/actions/workflows/ci.yml/badge.svg)](https://github.com/paulmeier/mermaid-discord-unraid/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/paulmeier/mermaid-discord-unraid)](https://github.com/paulmeier/mermaid-discord-unraid/releases)

Unraid Community Applications template for [mermaid-discord-bot](https://github.com/paulmeier/mermaid-discord-bot) — a Discord bot that automatically detects and renders Mermaid diagram code blocks in chat messages, replying with a rendered PNG image.

## Template

- **Docker image**: `paulmeier/mermaid-discord-bot:latest`
- **Project**: https://github.com/paulmeier/mermaid-discord-bot
- **Docker Hub**: https://hub.docker.com/r/paulmeier/mermaid-discord-bot

## Installation

### Via Community Applications (recommended)

Search for **Mermaid Discord Bot** in the Unraid Apps tab.

To add this repository as a template source manually:

1. In Unraid, open the **Apps** tab and go to **Settings**.
2. Under **Template Repositories**, add:
   ```
   https://github.com/paulmeier/mermaid-discord-unraid
   ```
3. Click **Check for Updates**, then search for **Mermaid Discord Bot**.

### Manual installation

1. In Unraid, go to **Docker** → **Add Container**.
2. Click **Load template from URL** and paste:
   ```
   https://raw.githubusercontent.com/paulmeier/mermaid-discord-unraid/main/templates/mermaid-discord-bot.xml
   ```
3. Click **Load**, fill in any required fields, and click **Apply**.

## Configuration

### Required

| Variable | Description |
|----------|-------------|
| `DISCORD_TOKEN` | Your Discord bot token. Create a bot at [discord.com/developers](https://discord.com/developers/applications) and enable the **Message Content Intent**. |

### Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `MERMAID_THEME` | `default` | Diagram theme: `default`, `dark`, `forest`, `neutral`, `base` |
| `MERMAID_BACKGROUND` | `white` | Background colour — any CSS colour value or `transparent` |
| `RENDER_COOLDOWN_MS` | `10000` | Per-user rate limit in milliseconds |
| `MAX_DIAGRAMS_PER_MESSAGE` | `3` | Maximum diagrams rendered per message |
| `RENDER_TIMEOUT_MS` | `60000` | Abort timeout per render in milliseconds |

Rendering is fully local — Chromium and mermaid-cli run inside the container with no external API calls.

## Support

Open an issue: https://github.com/paulmeier/mermaid-discord-unraid/issues
