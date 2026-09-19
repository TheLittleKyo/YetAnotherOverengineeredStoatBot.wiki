# FAQ

Short answers to common questions. For depth, follow the links.

### Do I need to configure anything besides `BOT_TOKEN`?

No. A first run only needs `BOT_TOKEN` in `.env`. Everything else — branding, prefix, tickets, roles, logs, booru keys — is set from the dashboard and stored in `data/`. See [[Configuration]].

### Where is my data stored? Is it safe if the bot crashes?

In the `data/` directory: fast-changing stores (XP, economy, cases, analytics, audit) live in a SQLite database (`bot.db`), and settings live in JSON files written atomically (tmp file + rename). A crash mid-write never corrupts a file. See [[Data Storage]].

### Why aren't my commands doing anything?

- The feature may be a **module that's switched off** — open `!dashboard` → **Modules** and turn it on. See [[Modules]].
- You may lack the required permission — every command lists one. See [[Commands]] and [[Security]].
- Double-check the prefix (default `!`, changeable in the dashboard).

### How do I change the `!` prefix?

Dashboard → **Server setup → Commands**. Up to 8 characters, applied instantly. See [[Customization]].

### The dashboard won't open from another computer.

That's by design — it binds to `127.0.0.1` and has no login. To reach it remotely, mint a token-authenticated [[Share Links|share link]]. Never bind it to `0.0.0.0`.

### Music won't play.

Make sure `ffmpeg` is installed and on `PATH` (or set `FFMPEG_PATH`), then run `!music status` to see what the bot detects. You do **not** need Python or Deno — yt-dlp is downloaded and updated automatically. See [[Installation]] and [[Troubleshooting]].

### Does Spotify / booru need API keys?

- **Spotify**: no keys needed.
- **Booru**: most sites work anonymously; a few (Gelbooru, Rule34) need an account. Add keys in the dashboard **Booru** tab — never in `.env`. Keys are encrypted at rest. See [[Commands]] → Booru.

### How do I move my server to a new one?

Use `!backup create`, then `!backup import <file> --confirm` in the target server. It recreates channels, roles, permissions, bot data, and even replays messages under their original author via Masquerade. Run `!backup preview` first to see what will change. See [[Backup and Restore]].

### How do I update the bot?

```bash
git pull && npm install && npm start
```

On Windows, double-click `UpdateAndStart.bat`. See [[Installation]].

### How do I completely start over?

Stop the bot, then `npm run clear:data` (wipes the local `data/` directory, backups included). To wipe a **server** instead, see the [[Reset Command]] — it's irreversible and requires terminal confirmation.

### Is this affiliated with Stoat?

No. It's an independent, community project built on the official [stoat.js](https://www.npmjs.com/package/stoat.js) SDK and the [stoatbot.js](https://www.npmjs.com/package/stoatbot.js) framework.
