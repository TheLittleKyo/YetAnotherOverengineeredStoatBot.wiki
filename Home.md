# 🦦 YetAnotherOverengineeredStoatBot Wiki

Welcome! This is the full documentation for **YetAnotherOverengineeredStoatBot** — an all-in-one moderation and ticket bot for [Stoat](https://stoat.chat) servers, built on [`stoatbot.js`](https://www.npmjs.com/package/stoatbot.js) and TypeScript.

For the short overview, see the [project README](https://github.com/TheLittleKyo/YetAnotherOverengineeredStoatBot#readme).

## New here?

Start with these, in order:

1. **[[Installation]]** — requirements, install, first run
2. **[[Configuration]]** — environment variables, ticket setup, prefix
3. **[[Modules]]** — turn features on and off
4. **[[Commands]]** — the full command reference

## Full page list

| Page | What's inside |
|------|---------------|
| [[Installation]] | Requirements, dependencies, creating the bot, starting it, clearing data |
| [[Configuration]] | `.env` variables and their dashboard equivalents, runtime ticket setup |
| [[Modules]] | The bot-wide feature switches |
| [[Commands]] | Every command, flag, and permission — tickets, moderation, music, booru, and more |
| [[Data Storage]] | SQLite + JSON layout of the `data/` directory |
| [[Security]] | Permission gates, XSS hardening, encrypted credentials, local-only dashboard |
| [[Share Links]] | Remote dashboard access over a Cloudflare quick tunnel |
| [[Backup and Restore]] | Full server snapshot/restore, Masquerade replay, performance notes |
| [[Reset Command]] | The nuclear server-wipe command and its two-gate confirmation |
| [[Customization]] | Prefix, branding, transcript/editor styles, adding commands |
| [[Troubleshooting]] | Common problems and fixes |
| [[FAQ]] | Quick answers to common questions |
| [[Project Structure]] | The source tree, file by file |

---

## What it does, in one screen

- 🎫 **Tickets** — reaction panels, per-ticket roles, self-contained HTML transcripts
- 🛡️ **Moderation** — numbered cases (warn/mute/kick/ban/note), temp punishments, escalation ladder, automod
- 👋 **Onboarding** — Canva-style welcome images, reaction roles, join roles, role editor
- 🎉 **Community** — polls, giveaways, tags, economy + shop, birthdays, temporary voice rooms
- 🎵 **Music** — YouTube / YouTube Music / SoundCloud / Spotify / radio, queue, loop, lyrics, control panel
- 🖼️ **Booru search** — random posts by tag, NSFW-gated per channel
- 📊 **Ops** — stats channels, event logging, analytics, embed builder, backup/restore, health panel
- 💾 **Reliable** — crash-safe storage (atomic JSON + SQLite), graceful shutdown

Most of it is configured from a **local Canva-style dashboard**, and every non-core feature is a **module you switch on when you want it** — see [[Modules]].
