# Backup & Restore

The `!backup` command exports the full server structure to `data/backups/<timestamp>-<name>.json` and can restore it into a (typically empty) target server.

## What gets backed up

- **Channels** — name, type, description, NSFW flag, voice settings, default permissions, role permission overrides
- **Roles** — name, colour, hoist, rank, permissions
- **Categories** — title and channel ordering
- **Server settings** — name, description, system messages, default permissions
- **Bot data** — the `data/*.json` feature files: tickets, reaction-roles, welcome config, stats channels, join roles, log config, custom embeds, welcome images, counter, cooldowns, bot permissions, moderation cases, automod rules, tags, economy, birthdays and temporary-voice settings. Channel and role ids inside them are remapped to the target server on restore.
- **Transcripts** — all `temp/transcript-*.html` files
- **Panel messages** — every reaction-role panel message's content + embeds + reactions + emoji→role mappings (captured by fetching the live message from the source server)
- **Ticket messages** — the initial bot embed for each open ticket channel
- **All channel messages** — every message in every text channel (up to 5000 per channel), captured with original author name + avatar URL + content + embeds + attachments + replies + reactions + timestamps, for full Masquerade replay

## Restore order

1. Create channels (with structure only, no permissions yet)
2. Create roles
3. Apply permissions (server default, role permissions, channel default, channel role overrides)
4. Restore bot data files (with IDs remapped to the new server)
5. **Recreate panel messages and ticket messages using Masquerade** — each captured message is re-sent in its new channel with `masquerade: { name: BOT_NAME, avatar: botAvatarUrl }` so it appears under the bot's name and avatar, original reactions are re-attached, and the stored message IDs in `reaction-roles.json` are updated to the new message IDs so reaction handlers still work
6. **Replay every channel message with per-message Masquerade** — each message is re-sent with `masquerade: { name: originalAuthorName, avatar: originalAuthorAvatarUrl }`, copying the original author's name AND profile picture. Reply chains are preserved (re-targeted to new message IDs), reactions are re-attached, and attachments are re-linked to the source CDN URLs. System messages are recreated as italicized text notes.
7. Refresh stats channels

## 403 Forbidden on permission restore

If you see `Could not restore channel role permissions for "<role>": ... 403 Forbidden`, the bot's role in the target server is either missing the **Manage Permissions** permission, or its role is below the target role in the role hierarchy.

**Fix:** in the target server's **Server Settings → Roles**, drag the bot's role above every role it needs to manage, ensure it has Manage Permissions + Manage Roles + Manage Server, then re-run `!backup import <file> --confirm`. The bot will retry via three methods (SDK method → SDK REST wrapper → direct fetch with bot token) before giving up, so a 403 usually means a real hierarchy issue, not an API quirk.

## Masquerade permission

Message recreation uses Stoat's Masquerade feature (permission bit `1 << 28`). Grant the bot the **Masquerade** permission in the target server so recreated messages display as the original author's name and avatar instead of the bot's default account name. Without it, messages are still recreated but appear under the bot's raw username with no avatar. The bot does **not** set the masquerade `colour` field, so `ManageRole` is not required for Masquerade.

## Performance expectations

- **Backup time**: scales with message count. 100 messages takes ~1s; 1000 messages ~10s; 5000 messages (the per-channel cap) ~20s. The bot logs progress to the console with `[backup]` prefix.
- **Restore time**: roughly 350ms per message (intentional pacing to avoid Stoat's rate limits). 1000 messages ≈ 6 minutes; 5000 messages ≈ 30 minutes. The bot logs each channel's progress.
- **Per-channel cap**: 5000 messages per channel. Raise `MESSAGE_FETCH_MAX_PER_CHANNEL` in `src/backup.ts` if you need more.
- **Attachments**: image attachments (png/jpg/jpeg/gif/webp/bmp/svg/avif) are downloaded from the source CDN and re-uploaded as native `NodeFile` attachments so they render inline in the new server (25MB cap per file, 15s download timeout). Non-image attachments (videos, documents, audio) are re-linked to the source CDN URLs appended to message content, since Stoat's CDN URLs are public and persistent.
- **Rate limit handling**: on 429 during backup, the bot backs off 2s and retries the batch once. During restore, it paces sends at 350ms to avoid hitting limits in the first place.

## Backward compatibility

Old backup files created before full message capture was added still import fine — the `channelMessages`, `panelMessages`, and `ticketMessages` fields are all optional and default to empty. You'll just see `Channel messages recreated: 0` in the import summary for old backups.

---

See also: [[Reset Command]] · [[Data Storage]]
