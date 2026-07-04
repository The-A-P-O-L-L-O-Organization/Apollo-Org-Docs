---
sidebar_position: 5
---

# Troubleshooting

Solutions for common issues with TaiscaTime Bot

## Setup Issues

### Bot Not Connecting to Discord

**Solution:**
1. Verify `DISCORD_TOKEN` is correct in `.env`
2. Check `CLIENT_ID` matches your Discord application
3. Ensure the bot has been invited to your server with `applications.commands` scope
4. Check logs: `docker compose logs -f`

### Commands Not Appearing

**Solution:**
1. Wait up to 1 hour for global commands to register, or use a guild-specific deployment
2. Restart Discord client
3. Verify the bot has `applications.commands` scope in its invite URL

## Time System Issues

### Time Shows Wrong Date

**Solution:**
1. Check if time is paused with `/time` (look for "Paused" status)
2. Verify the rate is correct with `/setrate` (default is 4 years/day)
3. Use `/settime` to correct the year if needed
4. Check `data/state.json` for incorrect base values (stop bot first)

### Year Not Advancing

**Solution:**
1. Verify time is not paused with `/pause` — if paused, use `/resume`
2. Check the rate is not set to 0 (would prevent all progression)
3. Restart the bot to ensure the midnight tick is scheduled

### Announcements Not Appearing

**Solution:**
1. Verify the announcement channel ID is correctly hardcoded in `src/index.ts`
2. Check the bot can send messages in that channel
3. Restart the bot after making channel configuration changes

## Override System Issues

### Can't Find Override Code

**Solution:**
1. Run `/maintenance mode:on` and check Docker logs: `docker compose logs -f`
2. The code is printed to stdout only, not sent via Discord
3. Codes expire after 5 minutes — generate a fresh one if expired

### Override Not Activating

**Solution:**
1. Verify you are the authorized user (hardcoded user ID must match)
2. Ensure the code hasn't expired (5-minute expiry)
3. Enter the code in the correct format: `XXXX-XXXX-XXXX`
4. Check for typos — the code is case-sensitive

## Persistence Issues

### Time Resets After Restart

**Solution:**
1. Check that `data/state.json` exists and is writable
2. Verify the Docker volume mount is correct: `./data:/app/data`
3. Ensure the file was properly saved before shutdown
4. The bot writes state frequently, but unexpected hard crashes may lose the latest state

## Getting Help

Report issues at: https://github.com/The-A-P-O-L-L-O-Organization/TaiscaTimeBot/issues
