# Configuration

## Environment variables

Copy `.env.example` to `.env` and fill in:

```env
BOT_TOKEN=your_bot_token_here
# Optional: override the dashboard's default port (3030)
# DASHBOARD_PORT=3030
```

That is all a first run needs. **Anything the dashboard can set is not in `.env.example`**, because the dashboard stores it in `data/` and **that copy wins**:

| Setting | Where to set it |
|---------|-----------------|
| Bot display name & logo | **Server setup → Branding** |
| Command prefix | **Server setup → Commands** |
| Ticket categories, transcript channel, support role | **Server setup → Tickets** (or `!ticket setup`) |
| Which server the dashboard controls | Sidebar server switcher |
| Join roles, stats channels, server logs, booru keys | Their own dashboard tabs |

The environment is still read as the **fallback** for these, so set them in `.env` if you'd rather keep config in one file:

- `BOT_NAME`
- `PREFIX`
- `SERVER_ID`
- `OPEN_TICKETS_CATEGORY_ID`
- `CLOSED_TICKETS_CATEGORY_ID`
- `TRANSCRIPT_CHANNEL_ID`
- `SUPPORT_ROLE_ID`

## Other environment variables

| Variable | Purpose |
|----------|---------|
| `DASHBOARD_PORT` | Dashboard/editor port (default `3030`; auto-finds the next free port if taken) |
| `FFMPEG_PATH` | Path to `ffmpeg` if not on `PATH` (music) |
| `YTDLP_PATH` | Use your own yt-dlp; it is then never auto-updated (music) |
| `MUSIC_IDLE_TIMEOUT_SEC` | Seconds before the bot leaves an idle voice channel (default `180`) |
| `BOORU_MAX_UPLOAD_MB` | Max file size the bot re-uploads before linking instead (default `20`) |
| `YAOSB_SECRET_KEY` | Master key for encrypted credentials; otherwise a random key is generated in `data/secret.key` |
| `YAOSB_DATA_DIR` | Point the instance at a different data directory |
| `PUPPETEER_NO_SANDBOX` | Set to `1` in a container or as root (notification providers) |

## Finding channel, role, and server IDs

Almost every setup step wants an ID. To copy one in Stoat:

1. Enable developer/advanced options in your Stoat client settings (so **Copy ID** appears in right-click menus).
2. Right-click a **channel**, **role**, **server**, or **user** → **Copy ID**.

Wherever a command takes an ID, you can usually paste it **raw** (`01AB…`) or **tagged**:

- Channel — `<#channelId>`
- Role — `<%roleId>`
- User — `<@userId>`

## Configure the ticket system at runtime (recommended)

Once the bot is online, an admin with **Manage Server** runs:

```
!ticket setup <openCategoryId> <closedCategoryId> <transcriptChannelId> <supportRoleId>
```

- `openCategoryId` / `closedCategoryId` — categories where open and closed ticket channels are placed
- `transcriptChannelId` — where generated HTML transcripts are posted
- `supportRoleId` — the staff role added to every ticket

IDs can be raw or tagged. The values are stored in `data/config.json` and override anything in `.env`. Prefer to keep config in one file instead? Set `OPEN_TICKETS_CATEGORY_ID`, `CLOSED_TICKETS_CATEGORY_ID`, `TRANSCRIPT_CHANNEL_ID` and `SUPPORT_ROLE_ID` in `.env` — they're used as the fallback when the dashboard/`config.json` hasn't set them.

## Changing the command prefix

Dashboard → **Server setup → Commands**. Up to 8 characters, no spaces. Saving applies it to the running bot at once. Clearing the field falls back to `PREFIX` in the environment, then to `!`. See [[Customization]] for more.

---

Next: turn features on and off in [[Modules]].
