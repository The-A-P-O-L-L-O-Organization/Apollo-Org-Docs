---
sidebar_position: 1
---

# Getting Started

Your guide to setting up and understanding Nikolai-Bot

Nikolai-Bot is a comprehensive Discord bot for managing Nation Roleplay (NRP) games. It provides game masters and players with tools to create nations, manage economies, build military forces, engage in diplomacy, and conduct advanced nation-building gameplay on Discord.

## What is Nikolai-Bot

Nikolai-Bot transforms your Discord server into a fully-featured Nation Roleplay management platform. Whether you're running a small roleplay with friends or orchestrating a complex geopolitical simulation, Nikolai-Bot handles the complexity of nation management—from economic calculations to military combat to diplomatic relations.

The bot is designed around a turn-based system where game masters process turns every 12 hours (configurable), advancing the game world and triggering automatic events. Players manage their nations through Discord slash commands, with full permission controls ensuring Game Masters maintain game balance and integrity.

The bot features 46 slash commands across 13 categories, covering nation management, economy, military, diplomacy, research, units, resources, infrastructure, social interactions, and quality of life features. It uses discord.js v14 with Mongoose/MongoDB for persistence, and includes an interlink HTTP server for cross-bot communication within the Apollo ecosystem.

## Key Features

### Core Systems

- **Nation Management** - Create nations with detailed statistics, populations, capitals, and governance via nation templates (Great Power, Regional Power, Minor Nation)
- **Economy Systems** - Multiple currencies, GDP tracking, budgets, loans, transactions, trade routes, sanctions, black market, currency exchange, and economic crises
- **Military Forces** - Army, Airforce, and Navy units with production, battle simulation, military doctrines, and combat modifiers
- **Diplomacy** - Wars, treaties, alliances, espionage, coups, government types, and world council/UN system
- **Research & Technology** - Technology trees, research progress tracking, tech creation, and advancement mechanics
- **National Spirits** - Traits and ideologies with mechanical bonuses and penalties
- **Random Events** - Configurable events that trigger each turn to create dynamic gameplay
- **Turn Processing** - Automatic turn advancement via node-cron with income, production, research, loan interest, and random event execution

### Social & Roleplay

- **Press Releases** - Publish official nation announcements to other players
- **Reputation System** - Bilateral reputation tracking (-100 to +100) between nations
- **Crisis Events** - Global crisis events with nation responses and resolution
- **Historical Timeline** - Searchable, filterable game history with categories

### Advanced Gameplay

- **Infrastructure** - Build and upgrade national infrastructure for economic benefits
- **Wonders & Projects** - Construct mega-projects with multi-stage construction providing lasting bonuses
- **Fog of War** - 5-level intelligence visibility system controlling what nations see of each other

### Diplomatic & Political

- **Espionage** - 8 types of intelligence operations (reconnaissance, infiltration, sabotage, assassination, theft, counterintelligence, propaganda, cyber)
- **Alliances** - Formal alliances with voting system, membership roles, and mutual defense terms
- **World Council** - UN-style international body with security council, veto power, and resolutions
- **Government Types** - 15 government categories with unique mechanical modifiers
- **Coups** - Full coup attempt mechanics with support factors, resources, and success/failure outcomes

### Military Expansion

- **Battle Simulator** - Realistic combat calculations with terrain types, battle types, commander bonuses, and dice rolls
- **Military Doctrines** - Different strategies that modify combat effectiveness
- **Occupations** - Control and administer conquered territories with garrison, resistance, and exploitation mechanics
- **Arms Treaties** - Nuclear/arms control treaties (non-proliferation, test bans, disarmament)
- **Mercenaries** - Hire foreign military companies with force composition, quality ratings, and contract management

### Quality of Life

- **Turn Reminders** - DM or channel alerts for upcoming turn processing
- **Nation Profiles** - View complete multi-section statistics of any nation
- **Bulk Operations** - Batch currency/resource/military operations across multiple nations
- **Audit Logs** - Comprehensive audit trail of every modification

## Requirements

Before getting started with Nikolai-Bot, ensure you have the following:

| Requirement | Version | Purpose |
|-----------|---------|---------|
| Node.js | 24+ | Runtime environment |
| MongoDB | 6+ | Data persistence |
| Discord Bot Token | Any | Bot authentication |
| Docker | Latest | Container deployment (optional but recommended) |
| Docker Compose | Latest | Multi-container orchestration (optional but recommended) |

## Quick Start

### Using Docker (Recommended)

Docker ensures all dependencies are properly configured and avoids system-specific issues.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/The-A-P-O-L-L-O-Organization/Nikolai-Bot.git
   cd Nikolai-Bot
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env
   # Edit .env with your Discord token and MongoDB connection string
   ```

3. **Start the bot:**
   ```bash
   docker compose up -d
   ```

4. **Verify it's running:**
   ```bash
   docker compose logs -f
   ```

### Manual Setup

If you prefer to run locally without Docker:

1. **Install dependencies:**
   ```bash
   pnpm install
   ```

2. **Configure environment:**
   ```bash
   cp .env.example .env
   ```

3. **Ensure MongoDB is running locally**

4. **Deploy commands:**
   ```bash
   node src/deploy-commands.js
   ```

5. **Start the bot:**
   ```bash
   pnpm start
   ```

## Configuration

Essential environment variables for Nikolai-Bot:

| Variable | Required | Description |
|----------|----------|-------------|
| `DISCORD_TOKEN` | Yes | Your Discord bot token from Developer Portal |
| `CLIENT_ID` | Yes | Discord application client ID |
| `GUILD_ID` | Yes | Discord server ID where bot operates |
| `MONGODB_URI` | Yes | Connection string to MongoDB database |
| `GM_ROLE_NAME` | No | Role name for Game Masters (default: GM) |
| `TURN_INTERVAL_HOURS` | No | Turn processing interval in hours (default: 12) |
| `STARTING_YEAR` | No | Starting in-game year (default: 1960) |
| `TURN_CHANNEL` | No | Channel name for turn announcements |
| `INTERLINK_PORT` | No | Interlink HTTP server port (default: 3457) |
| `INTERLINK_API_KEY` | No | Shared secret for cross-bot authentication |

## Next Steps

Now that you have Nikolai-Bot running, explore the following resources:

- **[User Guide](./user-guide.md)** - Learn how to play and manage your nation
- **[Command Reference](./command-reference.md)** - See all available commands and options
- **[Developer Guide](./developer-guide.md)** - Extend and customize the bot
- **[Troubleshooting](./troubleshooting.md)** - Solutions to common problems
