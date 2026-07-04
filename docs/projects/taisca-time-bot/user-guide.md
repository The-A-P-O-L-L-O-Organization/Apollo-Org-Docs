---
sidebar_position: 2
---

# User Guide

Complete guide to using TaiscaTime Bot

## Roles & Permissions

TaiscaTime Bot has a simple permission model:

- **Administrator** — Required for `/setrate`, `/settime`, `/pause`, `/resume` commands
- **Everyone** — Can use `/time` to view the current in-game calendar
- **Override** — A code-based system allows a single authorized user (the bot maintainer) to temporarily bypass the Administrator requirement

## Time System

### How Time Works

TaiscaTime Bot uses a timestamp-based calculation rather than a tick loop:

- A `baseRealTimestamp` records when the calendar was last set
- `baseInGameYears` stores the accumulated years at that point
- `rateYears` controls how many in-game years pass per real day (default: 4)
- On each `/time` query, the bot calculates the current date using elapsed real time since the base, accounting for pauses

This means the calendar progresses continuously. With the default rate of 4 years/day, one in-game year passes every 6 real hours.

### Calendar Display

The `/time` command shows:
- Current year, month, day, and week
- A visual progress bar through the current year
- Estimated time until the next year change
- Whether time is currently running or paused

### Year Announcements

At each midnight (real-world), the bot calculates the current in-game year. If a year transition occurred, it announces the new year in the configured announcement channel with a styled embed.

## Commands

### /time (Everyone)

View the current in-game date and time.

Displays a rich embed with the current Gregorian date, progress bar, next year change ETA, and pause status.

### /setrate (Administrator)

Change how many in-game years pass per real day.

**Options:**
- `years` (number, required) — New rate (e.g., `1` = 1 year per day, `8` = 8 years per day)

Recalculates the base state to maintain continuity. Resets any active pause.

### /settime (Administrator)

Jump the in-game calendar to a specific year.

**Options:**
- `years` (number, required) — Target year number

Shifts the calendar forward or backward. Resets any active pause.

### /pause (Administrator)

Freeze time progression. Records the current timestamp so resuming will correctly continue from where it stopped.

### /resume (Administrator)

Resume time progression. The accumulated paused duration is tracked, so time math remains accurate even across multiple pause cycles.

### /maintenance (Authorized User Only)

Override system for the bot maintainer.

**Options:**
- `mode` (required) — `on` or `off`
- `code` (optional) — Override validation code

**Usage:**
1. `/maintenance mode:on` — Generates a 12-character code in `XXXX-XXXX-XXXX` format, printed to console/Docker logs
2. `/maintenance mode:on code:XXXX-XXXX-XXXX` — Validates the code and activates override
3. `/maintenance mode:off` — Deactivates override

## Tips

- Use `/time` to check the current in-game date at any time
- The default 4 years/day rate gives roughly 1 in-game year every 6 real hours
- Pausing and resuming multiple times correctly accumulates all paused durations
- When restarting after being offline, the bot catches up missed midnights automatically
