# ELO Clan War Discord Bot System

<p align="left">
  <a href="https://github.com/antofallea/ELO-Clan-War-Discord-BOT-System/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/antofallea/ELO-Clan-War-Discord-BOT-System/ci.yml?style=for-the-badge&label=CI&logo=githubactions" alt="CI" />
  </a>
  <img src="https://img.shields.io/badge/Node.js-20+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Discord.js-v14-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord.js v14" />
  <img src="https://img.shields.io/badge/SQLite-Persistent-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <a href="https://github.com/antofallea/ELO-Clan-War-Discord-BOT-System/releases">
    <img src="https://img.shields.io/github/v/release/antofallea/ELO-Clan-War-Discord-BOT-System?style=for-the-badge&color=0ea5e9" alt="Release" />
  </a>
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License" />
</p>

A competitive **Discord matchmaking, Clan War & ELO rating bot** built with **Node.js**, **Discord.js v14**, and **SQLite** (`better-sqlite3` / `quick.db`). Designed for competitive gaming communities running ranked seasons, automated voice/text queues, captain team picking, image-verified score reporting, and moderation workflows.

---

## Key Features

- **Competitive ELO & Seasons**: Configurable starting ELO, K-factor, rank tiers, win/loss streak bonuses, and seasonal resets (`=season start <name>`).
- **Automated Matchmaking Queues & Voice Channels**: Configurable player queues (`=queue config 5 2`), dynamic voice queue lobbies (`=queuevoice create 10`), and interactive captain team picking via Discord buttons.
- **Clan War Management**: Create/manage clans, send/accept/refuse clan war challenges via interactive buttons, and track clan standings.
- **Image-Verified Score Reporting**: Submit match results with screenshot proof and staff approval workflows (`events/buttons/score.js`).
- **Registration, Access Control & Moderation**: Modal-based player registration, role-gated server access (`=access setup`), queue bans, reports, and ScreenShare staff moderation tools.
- **Automated Test Suite**: Syntax validation across all command/event handlers plus unit tests (`test/queues.test.js`) validated in GitHub Actions CI.

---

## Quick Start

### 1. Clone & install
```bash
git clone https://github.com/antofallea/ELO-Clan-War-Discord-BOT-System.git
cd ELO-Clan-War-Discord-BOT-System
npm install
```

### 2. Configure your Discord server IDs & token
```bash
cp config.example.js config.js
# Fill in your guild, role, and channel IDs inside config.js
```

Set your bot token via environment variable:
```bash
# Linux / macOS
export DISCORD_TOKEN="your-bot-token"
npm start
```
```powershell
# Windows PowerShell
$env:DISCORD_TOKEN = "your-bot-token"
npm start
```

> **Security note**: Never commit `config.js`, `.env`, or `json.sqlite` — they are intentionally excluded in `.gitignore`.

### 3. Bootstrap in Discord (Staff)
```text
=access setup
=season start Season-1
=queue config 5 2
=queuevoice create 10
```

---

## Testing

```bash
npm test
```

## License

Released under the [MIT License](LICENSE).
