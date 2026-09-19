# Data Storage

All persistent state lives in the `data/` directory.

## SQLite (`bot.db`)

Holds the stores that change on every message or keep growing: leveling XP, economy balances, activity and analytics counters, the bot audit log, moderation cases, and the channel-sync ledger.

Each change is a single-row write committed straight away (WAL journal), so nothing waits in memory for a save, no save rewrites a whole file, and leaderboards come from an index. It uses Node's built-in `node:sqlite` (Node 22.13 or later), so there is nothing extra to install.

> `bot.db-wal` and `bot.db-shm` next to it are part of the database: **copy or delete all three together, with the bot stopped.**

### Migrating from a JSON version

Each old file (`leveling.json`, `economy.json`, `activity.json`, `analytics.json`, `audit.json`, `moderation.json`, `channel-sync-messages.json`) is imported the first time its feature runs, then renamed to `<file>.migrated.bak` and never read again. Backups still carry economy and moderation as `economy.json` and `moderation.json`, in the same format as before, so older backups restore normally.

## JSON files

Settings and everything else, written atomically (tmp file + rename) so a crash mid-write never corrupts a file:

| File | Contents |
|------|----------|
| `tickets.json` | All ticket records |
| `counter.json` | Auto-incrementing ticket ID counter (type-coerced on read) |
| `ticket-cooldowns.json` | Per-user last-creation timestamps |
| `config.json` | Runtime config: ticket IDs set via `!ticket setup`, and the command prefix set in the dashboard |
| `welcome.json` | Per-server welcome settings and saved image designs |
| `welcome-images.json` | Saved welcome image designs (library) |
| `custom-embeds.json` | Saved custom embeds |
| `join-roles.json` | Auto-assigned role IDs per server |
| `reaction-roles.json` | Message → emoji → role mappings |
| `stats-channels.json` | Tracked stats channels |
| `log-config.json` | Log channel and enabled state |
| `bot-permissions.json` | Per-role Allow/Deny rules for the bot's own features, per server |
| `branding.json` | The bot's display name and uploaded logo, set in the dashboard |
| `modules.json` | Which modules are on, and which switches were set by hand (bot-wide; not backed up) |
| `booru.json` | Per-server booru settings (adult results on/off, tag blacklist, disabled sites) |
| `automod.json` | Per-server automod settings and filter rules (with hit counts) |
| `polls.json` | Polls, their options and who voted for what |
| `hosted-giveaways.json` | Server-run giveaways, entrants and winners |
| `tags.json` | Server-defined custom commands |
| `birthdays.json` | Saved birthdays plus announcement settings and the last announced day |
| `tempvoice.json` | Join-to-create settings and the rooms currently open |
| `secrets.json` | Dashboard credentials (booru API keys), AES-256-GCM encrypted; not backed up |
| `secret.key` | Generated master key for `secrets.json` (absent when `YAOSB_SECRET_KEY` is set). Keep it private; deleting it makes saved keys unreadable |

## Example ticket record

```json
{
  "0001": {
    "creatorId": "user_id",
    "creatorUsername": "Username",
    "reason": "Need help with...",
    "channelId": "channel_id",
    "status": "closed",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "closedAt": "2024-01-02T00:00:00.000Z",
    "closedBy": "staff_user_id",
    "closedByUsername": "StaffName"
  }
}
```

---

Related: [[Security]] · [[Backup and Restore]]
