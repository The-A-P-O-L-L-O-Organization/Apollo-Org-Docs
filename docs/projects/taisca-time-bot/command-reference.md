---
sidebar_position: 4
---

# Command Reference

Complete reference for all TaiscaTime Bot commands. 6 slash commands total.

## /time

Show the current in-game date and time.

**Usage:**
```
/time
```

**Required Permission:** Everyone

**Description:** Displays a rich embed with the current in-game Gregorian date including year, month, day, week, a visual progress bar through the current year, estimated time until the next year change, and whether time is running or paused.

**Example:**
```
/time
→ Year: 2048 | Month: March | Day: 14 | Week: 11
  [████████░░░░░░░░░░░░] 42% through year
  Next year change: ~5 days, 2 hours
  Status: Running
```

## /setrate

Change the calendar progression rate.

**Usage:**
```
/setrate years:<number>
```

**Options:**
- `years` (number, required) — In-game years per real day

**Required Permission:** Administrator (or override)

**Description:** Sets how many in-game years pass per real day. Recalculates the base state to maintain calendar continuity. Resets any active pause.

**Example:**
```
/setrate years:8
→ Rate updated to 8 years per day
```

**Notes:**
- Default rate is 4 years per day
- Higher rates make the calendar advance faster
- Changing rate recalculates the base timestamp

## /settime

Jump the in-game calendar to a specific year.

**Usage:**
```
/settime years:<number>
```

**Options:**
- `years` (number, required) — Target in-game year

**Required Permission:** Administrator (or override)

**Description:** Manually sets the in-game calendar to the specified year number. This shifts the base state forward or backward. Resets any active pause.

**Example:**
```
/settime years:3000
→ Time set to year 3000
```

## /pause

Pause time progression.

**Usage:**
```
/pause
```

**Required Permission:** Administrator (or override)

**Description:** Freezes the in-game calendar. Records the current timestamp so resuming will correctly account for the paused duration. While paused, `/time` shows the same date on every query.

**Example:**
```
/pause
→ Time progression paused
```

## /resume

Resume time progression.

**Usage:**
```
/resume
```

**Required Permission:** Administrator (or override)

**Description:** Unfreezes the in-game calendar. The duration spent paused is accumulated in `totalPausedMs`, so time math remains accurate even across multiple pause/resume cycles.

**Example:**
```
/resume
→ Time progression resumed (was paused for 2 days, 4 hours)
```

## /maintenance

Override system for the authorized maintainer.

**Usage:**
```
/maintenance mode:<on|off> [code:<string>]
```

**Options:**
- `mode` (choice, required) — `on` or `off`
- `code` (string, optional) — Override validation code

**Required Permission:** Authorized user only (hardcoded user ID)

**Description:** Code-based temporary permission elevation system.

**Workflow:**
1. Run `/maintenance mode:on` — generates a 12-character code (`XXXX-XXXX-XXXX`) logged to console/Docker output
2. Check the bot's console or Docker logs for the generated code
3. Run `/maintenance mode:on code:XXXX-XXXX-XXXX` — validates the code and activates override
4. Run `/maintenance mode:off` — deactivates override

**Notes:**
- Generated codes expire after 5 minutes
- Override bypasses Administrator permission checks
- Can also be activated remotely via the interlink API
