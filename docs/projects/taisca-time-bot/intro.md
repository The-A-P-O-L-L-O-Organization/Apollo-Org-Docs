---
sidebar_position: 1
---

# Getting Started

Your guide to setting up and understanding TaiscaTime Bot

TaiscaTime Bot is a Discord bot designed for Nation Roleplay (NRP) communities that tracks a continuously progressing in-game Gregorian calendar. Unlike traditional tick-based time systems, it uses a timestamp-based calculation that is always accurate with zero drift, no tick loop required.

## What is TaiscaTime Bot

TaiscaTime Bot provides an in-game calendar system for NRP servers. Instead of tracking time with a game loop or cron-based ticking, the bot computes the current in-game date on-demand using elapsed real-time math.

**Core calculation:** The bot stores a `baseRealTimestamp` (real-world clock), `baseInGameYears` (accumulated in-game years at that timestamp), and `rateYears` (how many in-game years pass per real day). On any query, it computes the current date by calculating elapsed real time since the base, accounting for any pauses.

This means the calendar can be queried at any time and is always accurate, with zero CPU usage between queries. On startup, the bot catches up any missed midnights while it was offline, advancing the calendar proportionally.

## Key Features

- **Timestamp-Based Calculation** - No tick loop needed; always accurate on demand
- **Gregorian Calendar** - Full Gregorian calendar with leap years, months, days, and weeks
- **Configurable Rate** - Default 4 years per real day, adjustable with `/setrate`
- **Pause/Resume** - Freeze and resume calendar progression, correctly accumulating paused durations
- **Midnight Announcements** - Automatic year-transition announcements in a configured channel
- **Startup Catch-Up** - Catches up missed midnights after being offline
- **Visual Progress Bar** - Year progress displayed with a ▓░ bar and ETA to next year
- **Override System** - Code-based temporary permission elevation for the authorized maintainer
- **Interlink Integration** - HTTP server for remote override management from Apollo ecosystem bots

## Requirements

| Requirement | Version | Purpose |
|------------|---------|---------|
| Node.js | 22+ | Runtime environment |
| Discord Bot Token | Any | Bot authentication |
| Docker | Latest | Container deployment (optional but recommended) |

## Quick Start

### Using Docker (Recommended)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/The-A-P-O-L-L-O-Organization/TaiscaTimeBot.git
   cd TaiscaTimeBot
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env
   # Edit .env with your Discord token and client ID
   ```

3. **Build and start:**
   ```bash
   docker compose up -d
   ```

4. **View logs:**
   ```bash
   docker compose logs -f
   ```

### Manual Setup

1. **Install dependencies:**
   ```bash
   pnpm install
   ```

2. **Configure environment:**
   ```bash
   cp .env.example .env
   ```

3. **Build:**
   ```bash
   pnpm build
   ```

4. **Start the bot:**
   ```bash
   pnpm start
   ```

## Configuration

| Variable | Required | Description |
|----------|----------|-------------|
| `DISCORD_TOKEN` | Yes | Your Discord bot token |
| `CLIENT_ID` | Yes | Discord application client ID |
| `INTERLINK_PORT` | No | Interlink server port (default: 3458) |
| `INTERLINK_API_KEY` | No | Shared secret for cross-bot authentication |

## Persistence

TaiscaTime Bot uses a JSON file at `data/state.json` for persistence. This file stores the base timestamp, accumulated years, rate, pause state, and last announced year. No database is required.

## Next Steps

- **[User Guide](./user-guide.md)** - Learn how to use the bot
- **[Command Reference](./command-reference.md)** - See all available commands
- **[Developer Guide](./developer-guide.md)** - Extend and customize the bot
- **[Troubleshooting](./troubleshooting.md)** - Solutions to common problems
