# Reset Command (nuclear)

`!reset <serverId>` deletes every channel, every role (except the default `@everyone`), every category, and clears the local bot data files (`data/*.json`). Saved backups in `data/backups/` are kept.

> ⚠️ **This is irreversible.** There is no undo. Take a [[Backup and Restore|backup]] first.

## Two-gate confirmation

1. **Chat gate**: The caller must have **Manage Server** permission in the target server.
2. **Terminal gate**: The host terminal operator must type `yes` within 60 seconds.

> The terminal gate is the critical safety measure — even if a chat user with Manage Server goes rogue, the reset cannot proceed without physical access to the machine running the bot.

## What happens when you run `!reset <serverId>`

1. Bot verifies the caller has Manage Server permission
2. Bot resolves the server and counts channels/roles/categories
3. Bot sends a chat message with the counts and says "waiting for terminal confirmation"
4. Bot prints a prominent red banner to the host terminal:
   ```
   ⚠️  SERVER RESET REQUESTED  ⚠️
   ════════════════════════════════════════════════════════════════════
     Server:       <name>
     Server ID:    <id>
     Requested by: <username>
     Will delete:
       • N channel(s)
       • N role(s) (default @everyone preserved)
       • N categor(ies)
       • All local bot data files
   ════════════════════════════════════════════════════════════════════
     Type yes and press Enter to confirm.
     Type anything else (or wait 60s) to cancel.
   ════════════════════════════════════════════════════════════════════
   ```
5. The operator types `yes` (or `confirm` / `y`) and presses Enter, or waits 60 seconds / types anything else to cancel
6. If confirmed, the bot deletes:
   - All channels (one by one, 300ms pacing between deletes)
   - All roles except `@everyone` (roles above the bot's role in the hierarchy will fail with 403 — those are logged as errors but don't stop the wipe)
   - Server categories (cleared via `server.edit({ categories: [] })`)
   - All local bot data files (`data/*.json` — tickets, reaction-roles, welcome config, stats, logs, embeds, counter, cooldowns) and every row in `data/bot.db` (leveling, economy, activity, analytics, audit log, moderation cases, sync ledger). Subdirectories are left alone, so `data/backups/` survives the wipe
7. Bot sends a chat summary: `🧨 Server Wipe Complete` with deletion counts and any errors

## What is NOT deleted

- The server itself (it still exists, just empty)
- Saved backups (`data/backups/`) and downloaded binaries (`data/bin/`)
- The default `@everyone` role (Stoat doesn't allow this)
- The bot's membership in the server
- Messages in channels (deleting the channel deletes its messages implicitly)
- Anything on Stoat's side that isn't channels/roles/categories (server icon, banner, description — these are preserved)
- `.env` and source files

## Safety notes

- Only one pending reset at a time — if a reset is awaiting terminal confirmation, a second `!reset` will be rejected until the first completes or times out
- The 60-second timeout ensures the terminal doesn't hang forever if nobody is watching
- All deletions are logged to the console with `[reset]` prefix
- Role deletion failures (403 when bot's role is below the target role) are expected and logged as errors but don't abort the wipe — drag the bot role to the top of the hierarchy before resetting if you want every role deleted
