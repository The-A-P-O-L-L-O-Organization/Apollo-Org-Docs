---
sidebar_position: 3
---

# Developer Guide

Guide for developers contributing to Nikolai-Bot

## Architecture Overview

Nikolai-Bot is built using discord.js v14 for bot functionality and Mongoose/MongoDB for data persistence. The system uses ES modules and organizes functionality into command handlers, event handlers, systems, and utility modules.

### Project Structure

```
Nikolai-Bot/
├── src/
│   ├── index.js                 # Bot entry point
│   ├── config.js                # Central configuration (env vars, colors, defaults)
│   ├── deploy-commands.js       # Command deployment script
│   ├── commands/                # 46 command files across 13 categories
│   │   ├── admin/               # Audit, backup, maintenance, savestate, settings
│   │   ├── diplomacy/           # Alliance, council, coup, espionage, gov, treaty, war
│   │   ├── economy/             # Economy, blackmarket, crisis, exchange, loan, sanction, trade, transactions, transfer
│   │   ├── gameplay/            # Fog of war, infrastructure, project
│   │   ├── info/                # About, help, history, leaderboard
│   │   ├── military/            # Arms treaty, battle, doctrine, mercenary, military, occupation
│   │   ├── nation/              # Nation, spirits
│   │   ├── qol/                 # Bulk, profile, reminder
│   │   ├── research/            # Research
│   │   ├── resources/           # Resources
│   │   ├── social/              # Crisis, press, reputation
│   │   ├── time/                # Turn, year
│   │   └── units/               # Unit
│   ├── database/
│   │   └── models/              # 33 Mongoose models
│   ├── events/                  # Discord.js event handlers
│   ├── handlers/                # Command and event loading
│   ├── interlink/
│   │   └── server.js            # HTTP interlink server
│   ├── presets/                 # Default event and spirit presets, nation templates
│   ├── systems/                 # Business logic
│   │   ├── battleModifiers.js   # Combat calculation engine
│   │   ├── crisisRecovery.js    # Economic crisis cascading
│   │   ├── diplomacyModifiers.js
│   │   ├── eventSystem.js       # Random event triggering
│   │   ├── infrastructureEffects.js
│   │   ├── populationEffects.js
│   │   ├── spiritSystem.js
│   │   ├── turnProcessor.js     # Cron-based turn scheduler
│   │   └── wonderEffects.js
│   └── utils/                   # Embeds, formatters, logger, override, permissions
├── backups/                     # Game data backup storage
└── docs/                        # Design documentation
```

### Command Structure

Commands are exported as objects with `data` (SlashCommandBuilder) and `execute` functions. The command handler auto-discovers and registers commands from the `src/commands/` directory tree.

## Development Setup

### Prerequisites

- Node.js 24+
- MongoDB 6+
- pnpm 9+

### Setup

```bash
git clone https://github.com/The-A-P-O-L-L-O-Organization/Nikolai-Bot.git
cd Nikolai-Bot
pnpm install
cp .env.example .env
```

Edit `.env` with your Discord token and MongoDB URI, then:

```bash
node src/deploy-commands.js
pnpm start
```

### Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| Node.js | 24+ | Runtime |
| discord.js | ^14.14.1 | Discord API |
| Mongoose | ^8.2.0 | MongoDB ODM |
| MongoDB | 6+ | Database |
| node-cron | ^3.0.3 | Turn scheduling |
| pnpm | 9+ | Package manager |

## Database Schema

Nikolai-Bot uses 33 Mongoose models including:

- **Nation** - Core nation data with embedded spirits, production queue, loans, currencies, income map, resources
- **GameState** - Guild game state (year, turn, settings)
- **War** - War with aggressors, defenders, status, outcome
- **Treaty** - Treaty with type, members, terms, status
- **Alliance** - Alliance with voting, member roles, leadership
- **Technology** - Technology with category, prerequisites, costs, effects
- **Transaction** - Financial transactions with audit trail
- **AuditLog** - Comprehensive modification history
- **Resource** - Resource/currency definitions
- **Unit** - Unit type definitions
- **Battle** - Full battle records with forces, modifiers, results
- Plus 23 more (doctrines, occupations, mercenaries, infrastructure, projects, fog of war, etc.)

## Interlink System

The interlink HTTP server enables cross-bot communication within the Apollo ecosystem. It runs on a configurable port (default 3457) and accepts JSON envelope requests authenticated via Bearer token.

### Supported Commands

- `ping` — Returns a pong with status/uptime
- `command` / `override` — Activates or deactivates the override system for a user ID

### Override System

A code-based temporary permission elevation system. The authorized user (hardcoded ID `1068324046422413373`) generates a code via `/maintenance mode:on`, then validates it. Codes expire after 5 minutes. The interlink system can bypass code generation for remote activation.

## Testing

Tests exist for battle modifiers and crisis recovery systems:
```bash
pnpm test
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes and test locally
4. Run linter and tests
5. Submit a pull request
