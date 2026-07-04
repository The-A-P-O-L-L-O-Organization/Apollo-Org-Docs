---
sidebar_position: 4
---

# Command Reference

Complete reference for all Nikolai-Bot commands organized by category. 46 top-level slash commands across 13 categories.

## Nation Commands

### /nation

Core nation management.

**Subcommands:**
- `create <name> <population> <capital>` — Create a new nation (GM only)
- `view [nation]` — View nation details
- `edit <nation> <field> <value>` — Edit nation properties (GM only)
- `delete <nation>` — Delete a nation (GM only)
- `assign <nation> <user>` — Assign nation ownership (GM only)
- `list` — List all nations
- `stats <nation>` — View comprehensive nation statistics

### /spirits

Manage national spirits (traits with mechanical effects).

**Subcommands:**
- `view [nation]` — View active spirits
- `add <nation> <spirit>` — Add a spirit (GM only)
- `remove <nation> <spirit>` — Remove a spirit (GM only)
- `list` — List available spirit templates
- `spirit create/edit/delete` — Manage custom spirit templates (GM only)
- `assign <spirit> [nation]` — Assign a spirit to your nation

## Economy Commands

### /economy

View and manage nation economy.

**Subcommands:** `view`, `set`, `add`, `remove`, `income`

### /transfer

Transfer currency between two nations.

### /loan

Manage loans.

**Subcommands:** `create`, `pay`, `list`, `forgive`

### /transactions

View transaction history for a nation.

### /trade

Manage bilateral trade routes.

**Subcommands:** `propose`, `accept`, `decline`, `view`, `list`, `suspend`, `resume`, `cancel`

### /sanction

Impose and manage economic sanctions.

**Subcommands:** `impose`, `view`, `lift`, `list`

### /blackmarket

Black market transactions.

**Subcommands:** `list`, `buy`, `view`, `discover`, `listings`

### /exchange

Currency exchange rates and conversions.

**Subcommands:** `rate`, `convert`, `fluctuate`

### /crisis (economy)

Manage economic crises.

**Subcommands:** `start`, `apply`, `resolve`, `view`, `list`

## Military Commands

### /military

View and manage military forces.

**Subcommands:** `view`, `set`, `add`, `remove`

### /battle

Full combat simulation engine.

**Subcommands:** `create`, `forces`, `modifiers`, `commander`, `simulate`, `resolve`, `view`, `list`

### /doctrine

Manage military doctrine templates with combat bonuses.

**Subcommands:** `template create/delete/list/view`, `modifiers set`, `abilities add`, `assign`, `view`

### /occupation

Manage territory occupation.

**Subcommands:** `create`, `garrison`, `resistance`, `policy`, `extraction`, `event`, `end`, `view`, `list`

### /armstreaty

Nuclear and arms control treaties.

**Subcommands:** `create`, `terms`, `ban`, `invite`, `sign`, `ratify`, `violation`, `activate`, `collapse`, `view`, `list`

### /mercenary

Mercenary company management.

**Subcommands:** `company create/delete/list/view`, `forces set`, `ratings set`, `pricing set`, `commander`, `specialization`, `hire`, `release`, `contracts`

## Units Commands

### /unit

Unit type definitions and management.

**Subcommands:** `list`, `info`, `create`, `delete`

## Resources Commands

### /resources

Resource management.

**Subcommands:** `list`, `view`, `add`, `remove`, `set`, `income`

## Diplomacy Commands

### /war

War management.

**Subcommands:** `declare`, `join`, `end`, `view`, `list`

### /treaty

Treaty management.

**Subcommands:** `create`, `add`, `remove`, `dissolve`, `view`, `list`

### /espionage

Intelligence operations.

**Subcommands:** `launch`, `view`, `abort`, `resolve`

### /alliance

Alliance management with voting.

**Subcommands:** `create`, `invite`, `join`, `leave`, `kick`, `view`, `list`, `proposal create`, `vote`

### /council

World Council/UN system.

**Subcommands:** `setup`, `join`, `propose`, `vote`, `veto`, `view`, `resolutions`

### /government

Government type management.

**Subcommands:** `template create/delete/list/view`, `modifiers set`, `assign`, `view`

### /coup

Coup attempt management.

**Subcommands:** `plan`, `factors`, `resources`, `execute`, `resolve`, `view`, `list`

## Social Commands

### /press

Press releases.

**Subcommands:** `release`, `view`, `read`, `delete`, `list`

### /reputation

Bilateral reputation tracking (-100 to +100).

**Subcommands:** `view`, `between`, `set`, `modify`

### /crisis (social)

Global crisis events.

**Subcommands:** `create`, `view`, `respond`, `resolve`, `list`

## Gameplay Commands

### /infrastructure

Infrastructure projects.

**Subcommands:** `build`, `view`, `list`, `status`, `upgrade`, `damage`, `repair`

### /project

Mega-projects and wonders.

**Subcommands:** `start`, `view`, `list`, `progress`, `complete`, `template create/delete/list/view`, `set requirements`, `set costs`

### /fogofwar

Intelligence visibility system (5 levels).

**Subcommands:** `set`, `view`, `list`

## Research Commands

### /research

Technology management.

**Subcommands:** `start`, `cancel`, `status`, `list`, `view`, `grant`, `revoke`, `tech create/edit/delete`

## Time Commands

### /turn

Turn system management.

**Subcommands:** `info`, `process`, `preview`, `schedule`

### /year

In-game year management.

**Subcommands:** `view`, `set`, `advance`

## Quality of Life Commands

### /bulk

Batch operations across multiple nations.

**Subcommands:** `currency`, `resource`, `stability`, `military`, `spirit`

### /profile

Detailed multi-section nation profile (economy, military, resources, diplomacy, infrastructure, projects).

### /reminder

Turn reminder system.

**Subcommands:** `set`, `remove`, `view`, `toggle`, `next`

## Admin Commands

### /audit

Comprehensive audit log viewing and search.

**Subcommands:** `nation`, `recent`, `search`

### /backup

Export all game data to JSON file.

### /settings

Game settings configuration.

**Subcommands:** `view`, `turn-channel`, `year-per-turn`, `auto-year`, `event-chance`

### /maintenance

Override/maintenance mode for authorized users.

**Options:** `mode`, `code`

### /savestate

Save/restore game state snapshots.

**Subcommands:** `save`, `list`, `restore`, `delete`

## Info Commands

### /about

Bot information with live game statistics.

### /help

Category-based command help.

### /history

Historical timeline with filters.

**Options:** `category`, `nation`, `limit`

### /leaderboard

Leaderboards by GDP, population, military power, army size, navy, airforce, stability.
