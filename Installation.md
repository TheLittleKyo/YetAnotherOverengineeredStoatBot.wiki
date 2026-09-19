# Installation

## Requirements

- **Node.js v22.15.0 LTS or higher** (the bot uses Node's built-in SQLite)
- A **Stoat bot account**
- A Stoat server where the bot has: Manage Channels, Manage Permissions/Roles, Send Messages, Upload Files, Read Message History

### For music only

[`ffmpeg`](https://ffmpeg.org/download.html) on `PATH` (or set `FFMPEG_PATH`).

No Python or Deno needed: the bot downloads the official [yt-dlp](https://github.com/yt-dlp/yt-dlp) release into `bin/` on first start, verifies its SHA-256 against the release checksums, checks for a new release daily (and right away when YouTube starts rejecting it), and lets yt-dlp use the bot's own Node.js to solve YouTube's JavaScript challenges. It prefers the unpacked "onedir" build, which starts about a second faster per song than the single-file build; each version gets its own `bin/yt-dlp-<version>-…` folder, and old folders are deleted once nothing runs from them. Set `YTDLP_PATH` to use your own yt-dlp instead; it is then never updated. On platforms without an official build (BSD, 32-bit ARM musl) the bot uses `yt-dlp` from `PATH`.

### For notification providers only

`npm install` also downloads a Chrome build (~150-200 MB) via `puppeteer`. One provider (Pomf.TV) uses it to pass a Cloudflare JS challenge; if Chrome is missing or cannot launch, that provider is skipped and everything else runs normally. In a container or as root, set `PUPPETEER_NO_SANDBOX=1`.

### For dashboard share links only

`cloudflared`. Windows and Linux download it automatically; macOS needs `brew install cloudflared` (see [[Share Links]]).

---

## 1. Install dependencies

```bash
npm install
# or
bun install
```

> `bun.lock` is the committed lockfile, so `bun install` reproduces the exact dependency versions this project is tested against. `npm install` works too, but resolves fresh versions within the ranges in `package.json`.

## 2. Create your Stoat bot

1. Go to your Stoat settings → **My Bots** → create a new bot.
2. Copy the bot token.

## 3. Configure environment variables

Copy `.env.example` to `.env` and fill in your token — see [[Configuration]] for every variable:

```env
BOT_TOKEN=your_bot_token_here
# Optional: override the dashboard's default port (3030)
# DASHBOARD_PORT=3030
```

## 4. Invite the bot to your server

Give it: **Manage Channels, Manage Permissions, Manage Roles, Send Messages, Upload Files, Read Message History, React, Manage Messages.**

## 5. Start the bot

```bash
npm start
# or for development with auto-restart:
npm run dev
```

The bot prints a startup banner and comes online in your server once the token is valid.

### Windows: one-click launchers

The repo ships two `.bat` files you can double-click instead of using a terminal:

| Script | What it does |
|--------|--------------|
| **`Start.bat`** | Installs dependencies on first run (if `node_modules` is missing), then starts the bot. |
| **`UpdateAndStart.bat`** | Runs `git pull --ff-only`, reinstalls dependencies, then starts the bot — use this to update. |

Both prefer `bun` when it's on your `PATH` (because `bun.lock` is the committed lockfile) and fall back to `npm` otherwise. They pause on exit so you can read any error.

### Updating the bot

```bash
git pull
npm install    # or: bun install — picks up any new/changed dependencies
npm start
```

On Windows, `UpdateAndStart.bat` does all three for you.

## 6. Set up tickets & turn on features

Once online, configure tickets at runtime and flip on the [[Modules]] you want. See [[Configuration]] and [[Commands]].

---

## Developer scripts

| Command | What it does |
|---------|--------------|
| `npm start` | Run the bot (`tsx src/index.ts`) |
| `npm run dev` | Run with auto-restart on file changes (`tsx watch`) |
| `npm run typecheck` | Type-check the project without emitting (`tsc --noEmit`) |
| `npm test` | Run the test suite (`node --test` over `test/*.test.ts`) |
| `npm run clear:data` | Wipe and recreate the local `data/` directory (stop the bot first) |

---

## Clear all saved bot data

```bash
npm run clear:data
```

> **Stop the bot first** — it keeps `data/bot.db` open, and Windows will not delete an open file.

This deletes and recreates the whole local `data/` directory — including `data/backups/`, unlike the [[Reset Command]]. It does **not** touch `.env`, source files, dependencies, transcripts in `temp/`, or anything on Stoat itself. Both this script and `!reset` honour `YAOSB_DATA_DIR`, so an instance pointed at another data directory clears that one.
