# Troubleshooting

## Bot not responding

- Check that the bot token is correct
- Ensure the bot has been invited to the server
- Verify the bot has necessary permissions
- Check console output for error messages

## Tickets not being created

- Run `!ticket setup` to set category IDs, transcript channel, and support role
- Verify the bot has "Manage Channels" permission
- Look at console output for error messages

## Transcripts not sending

- Verify the transcript channel ID is correct
- Ensure the bot has "Upload Files" permission in that channel
- Check the `temp/` directory is writable

## Permission errors

- Ensure the bot's role is high enough in the hierarchy
- Verify all role IDs in configuration are correct
- See also: [[Backup and Restore]] → "403 Forbidden on permission restore"

## Editor / dashboard not opening

- The editors bind to `127.0.0.1` — open them on the same machine running the bot
- Default port: `3030` (override with `DASHBOARD_PORT`)
- If the port is taken, the editor auto-finds the next free port
- To reach the dashboard from another machine, use a [[Share Links|share link]] — never bind to `0.0.0.0`

## Music not playing

- Ensure `ffmpeg` is installed and on `PATH` (or set `FFMPEG_PATH`)
- Run `!music status` to see the yt-dlp version, ffmpeg detection, and which fetch mode is active
- The bot needs **Connect** and **Speak** in the voice channel
- Some tracks (label music, YouTube Music, live streams) are slower to start because they route through yt-dlp instead of the fast path — this is normal, see [[Commands]] → Music

## A command "does nothing" / says it's off

- The feature is a **module** that's switched off — open `!dashboard` → **Modules** and enable it. See [[Modules]]
- You may not have the required permission for that command — see [[Commands]] and [[Security]]
- Confirm the prefix (default `!`, changeable in the dashboard)

## Booru returns nothing

- The site may need an account key (Gelbooru, Rule34) — add it in the dashboard **Booru** tab
- Your tags may only match filtered posts; the bot says how many were hidden
- Adult results only appear in channels marked NSFW — see [[Commands]] → Booru

## Backup import failed

- See [[Backup and Restore]] → "403 Forbidden on permission restore" and "Masquerade permission"

## Still stuck?

Check the [[FAQ]], or open an issue on the [repository](https://github.com/TheLittleKyo/YetAnotherOverengineeredStoatBot/issues).
