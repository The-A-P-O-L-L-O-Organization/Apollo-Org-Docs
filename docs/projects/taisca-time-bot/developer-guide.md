---
sidebar_position: 3
---

# Developer Guide

Guide for developers contributing to TaiscaTime Bot

## Architecture Overview

TaiscaTime Bot is a TypeScript application using discord.js v14. It uses a timestamp-based calculation for calendar tracking rather than a tick loop, making it efficient and drift-free.

### Project Structure

```
TaiscaTimeBot/
├── src/
│   ├── index.ts                  # Main entry point (bot setup + command handlers)
│   ├── calendar.ts               # Gregorian calendar math (leap years, months, days)
│   ├── timekeeper.ts             # Core time calculation and formatting
│   ├── storage.ts                # JSON file persistence (BotState)
│   ├── override.ts               # Code-based override system
│   ├── interlink/
│   │   └── server.ts             # HTTP interlink server
│   └── scripts/
│       └── register-commands.ts  # Standalone command registration script
├── data/                         # Runtime data (gitignored)
│   └── state.json                # Persistent state file
├── dist/                         # Compiled JavaScript output
├── package.json
├── tsconfig.json
├── Dockerfile
└── docker-compose.yml
```

### Core Calculation

The time system stores:
- `baseRealTimestamp` — Real-world wall clock time when base was recorded
- `baseInGameYears` — Total accumulated in-game years at that timestamp
- `rateYears` — In-game years per real day (default: 4)
- `paused` / `pausedAtMs` / `totalPausedMs` — Pause state tracking

On `/time`, it computes: `elapsedMs = (now - baseRealTimestamp - totalPausedMs)`, then `yearsSinceBase = elapsedMs / msPerYear` where `msPerYear = (86400000 / rateYears)`.

### Calendar Math (`src/calendar.ts`)

Implements full Gregorian calendar calculations:
- Leap year detection (divisible by 400, or divisible by 4 but not 100)
- Month names and day-of-year tracking
- Week number calculation
- Year progress (percentage through the current year)

### Midnight Tick

Uses `setTimeout` to recalculate at each real-world midnight. On startup, catches up any missed midnights while the bot was offline, announcing only the final year to avoid spam.

## Development Setup

### Prerequisites

- Node.js 22+
- pnpm (via corepack)

### Setup

```bash
git clone https://github.com/The-A-P-O-L-L-O-Organization/TaiscaTimeBot.git
cd TaiscaTimeBot
pnpm install
cp .env.example .env
```

Edit `.env` with your Discord token and client ID, then:

```bash
pnpm build
pnpm start
```

### Build

```bash
pnpm build    # Compiles TypeScript to dist/
pnpm start    # Runs compiled JavaScript
```

## Persistence

State is stored in `data/state.json`. The BotState interface:

```typescript
interface BotState {
  baseRealTimestamp: number
  baseInGameYears: number
  rateYears: number
  paused: boolean
  pausedAtMs: number
  totalPausedMs: number
  lastAnnouncedYear: number
}
```

No database is required. For containerized deployments, mount the data directory as a volume.

## Interlink System

The interlink HTTP server (enabled when `INTERLINK_API_KEY` is set) accepts JSON envelope requests for cross-bot communication:

- `ping` — Returns pong with uptime
- `command` / `override` — Remotely activates/deactivates override for a user ID

Port is configurable via `INTERLINK_PORT` (default: 3458). The server joins the `apollo-interlink` Docker network.

## Override System

The override system (`src/override.ts`) allows the authorized user (hardcoded ID `1068324046422413373`) to bypass Administrator permission checks:

1. `/maintenance mode:on` generates a 12-char code (`XXXX-XXXX-XXXX`), expires in 5 minutes
2. `/maintenance mode:on code:XXXX-XXXX-XXXX` validates and activates
3. `forceOverride(userId)` bypasses code generation (used by interlink)

## Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | 22 | Runtime |
| TypeScript | Latest | Language |
| discord.js | ^14.16.0 | Discord API |
| pnpm | Latest | Package manager |
| JSON file | — | Persistence |
| Docker | Latest | Containerization |

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes and test locally
4. Submit a pull request

Report issues at: https://github.com/The-A-P-O-L-L-O-Organization/TaiscaTimeBot/issues
