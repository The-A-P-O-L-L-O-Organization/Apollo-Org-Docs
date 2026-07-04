---
sidebar_position: 5
---

# Troubleshooting

Solutions for common issues with Nikolai-Bot

## Setup Issues

### Database Connection Errors

**Symptoms:**
- Bot starts but cannot execute commands
- `MongoNetworkError` or `ECONNREFUSED` in logs

**Solution:**
1. Verify MongoDB is running: `docker compose ps` (should show `nikolai-mongodb` as healthy)
2. Check `MONGODB_URI` in `.env` matches your MongoDB instance
3. Verify network connectivity between bot and MongoDB containers
4. Check MongoDB logs: `docker compose logs mongodb`

### Discord Token Invalid

**Symptoms:**
- Bot won't start, exits immediately
- "Invalid token provided" error

**Solution:**
1. Verify `DISCORD_TOKEN` in `.env` is correct (no quotes, no spaces)
2. Get a fresh token from Discord Developer Portal
3. Ensure bot has `applications.commands` scope

### Bot Won't Start

**Solution:**
1. Check Node.js version: `node --version` (requires 24+)
2. Verify all required env vars are set
3. Reinstall dependencies: `pnpm install`
4. Check logs for detailed error messages

## Game Management Issues

### Turn Processing Not Happening

**Solution:**
1. Verify bot is running and hasn't crashed
2. Check `/turn info` for current schedule
3. Manually trigger: `/turn process` (GM only)
4. Check node-cron is running in logs

### Nations Not Creating

**Solution:**
1. Verify user doesn't already lead a nation
2. Ensure nation name is unique
3. Check database connection
4. Verify user has proper GM role for nation creation

### Permission Denied Errors

**Solution:**
1. Verify user has the GM role specified in `GM_ROLE_NAME`
2. Check nation ownership with `/nation view`
3. Fix leadership if needed via `/nation assign` (GM only)
4. Use override system if needed: `/maintenance mode:on`

## Data Issues

### Data Loss or Corruption

**Solution:**
1. Restore from backup: use `/savestate restore` if savestate exists
2. Check MongoDB data: `docker exec nikolai-mongodb mongosh`
3. Rebuild from audit logs if available
4. Set up automated backups going forward

## Performance Issues

### Bot Slow or Unresponsive

**Solution:**
1. Check resource usage: `docker stats`
2. Index MongoDB queries for frequently accessed fields
3. Reduce turn interval if turn processing is too heavy
4. Restart the bot: `docker compose restart`

## Getting Help

When reporting issues, include:
- Discord username and nation name
- Exact steps to reproduce
- Error messages from logs
- Bot version/commit hash

Report issues at: https://github.com/The-A-P-O-L-L-O-Organization/Nikolai-Bot/issues
