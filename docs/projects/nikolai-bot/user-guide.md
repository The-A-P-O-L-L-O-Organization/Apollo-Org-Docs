---
sidebar_position: 2
---

# User Guide

Complete guide to using Nikolai-Bot for Nation Roleplay games

## Roles & Permissions

### Game Master

Game Masters have full control over the bot and game world. GM commands include nation create/edit/delete, economy management, military adjustments, turn processing, war resolution, and game settings configuration.

GMs are identified by having the role specified in `GM_ROLE_NAME` (default: "GM"). The override system provides a code-based temporary elevation that bypasses this role check.

### Nation Leaders

Nation Leaders control their assigned nation. They can manage their economy, command military forces, conduct diplomacy, set research, and publish press releases.

### Nation Members

Nation Members can view nation statistics and some public information. They cannot execute commands that modify the nation state.

### Everyone

All Discord users can view nation profiles, rankings, and read press releases.

## Game Concepts

### Nations & Statistics

Each nation tracks: population, capital, GDP, budget, stability, nukes, military forces (army/airforce/navy with sub-fields), currencies, resources, national spirits, research, loans, and production queues.

### Turns & Turn Processing

The game advances on a configurable schedule (default 12 hours). Turn processing via node-cron includes income generation, production advancement, research progress, loan interest accrual, spirit effects, and random event triggering.

### Economy

Multi-currency system with GDP, budgets, income maps, loans with interest, trade routes, sanctions, black market, currency exchange rates, and economic crises.

### Military

Three branches (army, airforce, navy) with production queues, battle simulation with terrain/modifiers/dice rolls, military doctrines, mercenary companies, occupations, and arms control treaties.

### Diplomacy

Wars with sides and outcomes, alliances with voting, treaties (alliance/non-aggression/trade/defensive/military access/vassalage), espionage with 8 operation types, world council with resolutions and veto power, coups with support factors.

### Research

Technology tree with categories (military/economy/infrastructure/science/social/special), prerequisites, costs, and effects. Custom tech creation available to GMs.

### National Spirits

Traits providing mechanical bonuses/penalties across 9 effect types including income, production speed, research speed, stability, military, diplomacy, resource income, maintenance, and population growth.

## Command Categories

Commands are organized into 13 categories. See the Command Reference for complete details.

- **Nation** - Create, view, edit, delete, assign nations; manage spirits
- **Economy** - View/set/adjust economy, transfers, loans, transactions, trade, sanctions, black market, exchange, crises
- **Military** - View/set military, battle simulator, doctrines, occupation, arms treaties, mercenaries
- **Units** - List/view/create unit type definitions
- **Resources** - List/view/adjust resources and income
- **Diplomacy** - War, treaties, alliances, espionage, council, government, coups
- **Social** - Press releases, reputation, global crises
- **Gameplay** - Infrastructure, projects/wonders, fog of war
- **Research** - Research management and technology CRUD
- **Time** - Turn info/processing/preview/schedule, year management
- **QoL** - Bulk operations, nation profiles, turn reminders
- **Admin** - Audit logs, backup, settings, maintenance/override, savestates
- **Info** - About, help, history timeline, leaderboards

## Best Practices

### For Game Masters

- Schedule consistent turns; players benefit from predictable timing
- Use the backup command regularly to export game data
- Leverage the audit log to investigate disputes
- Test new features in a development environment first

### For Nation Leaders

- Diversify your economy through trade routes and multiple income sources
- Plan military spending to ensure your budget covers upkeep
- Invest in infrastructure for long-term production bonuses
- Monitor stability to avoid coup risks
- Document agreements using press releases for accountability
