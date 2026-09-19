# Project Structure

```
stoat-ticket-bot/
├── src/
│   ├── index.ts                # Entry point, event handlers, graceful shutdown
│   ├── config.ts               # .env + runtime config.json (atomic writes)
│   ├── branding.ts             # Dashboard-editable bot name + logo (data/branding.json)
│   ├── db.ts                   # SQLite storage (data/bot.db): schema, migrations, JSON import
│   ├── modules.ts              # Bot-wide module switches (data/modules.json)
│   ├── modules-editor.ts       # Dashboard Modules tab
│   ├── svg-render.ts           # Off-main-thread SVG → PNG for welcome cards and captchas
│   ├── database.ts             # Ticket storage (atomic writes, auto-heal)
│   ├── permissions.ts          # Permission bitfield + requirePermission() guard
│   ├── transcript.ts           # HTML transcript generator (XSS-sanitized)
│   ├── welcome.ts              # Welcome rendering + scheduling
│   ├── welcome-editor.ts       # Local Canva-style welcome editor HTTP server
│   ├── role-editor.ts          # Local role editor HTTP server
│   ├── embed-editor.ts         # Local embed editor HTTP server
│   ├── reaction-roles.ts       # Reaction-role mappings storage
│   ├── join-roles.ts           # Join-role auto-assignment
│   ├── log-system.ts           # Moderation log dispatcher
│   ├── stats.ts                # Stats channel refresh
│   ├── category-utils.ts       # Channel category move strategy
│   ├── backup.ts               # Server config backup/restore
│   ├── backup-preview.ts       # Read-only diff of a backup against the live server
│   ├── moderation.ts           # Case system: warn/mute/kick/ban, escalation, expiry scheduler
│   ├── automod.ts              # Message filters; punishments handed to moderation.ts
│   ├── polls.ts                # Reaction-counted votes with auto-close
│   ├── hosted-giveaways.ts     # Server-run draws (distinct from the free-stuff feed)
│   ├── tags.ts                 # Server-defined custom commands
│   ├── economy.ts              # Currency, shop, transfers, gambling
│   ├── birthdays.ts            # Birthday registry + timezone-aware announcements
│   ├── tempvoice.ts            # Join-to-create voice rooms and their sweeper
│   ├── analytics.ts            # Churn, per-channel/hour counters, voice time, command usage
│   ├── audit.ts                # Who changed the bot's own configuration
│   ├── health.ts               # In-memory runtime counters for the ops panel
│   ├── duration.ts             # Shared "10m" / "2h30m" / "permanent" parsing
│   ├── clear-data.ts           # `npm run clear:data` script
│   ├── booru/                  # Booru search: sites, engines, accounts, settings
│   ├── booru-editor.ts         # Dashboard Booru tab (server settings + encrypted site accounts)
│   ├── secret-store.ts         # AES-256-GCM store for dashboard-entered credentials
│   ├── commands/               # Chat command handlers
│   │   ├── index.ts            # Command router
│   │   ├── ticket-open.ts      # Ticket creation (cooldown-race-safe)
│   │   ├── ticket-close.ts
│   │   ├── ticket-delete.ts
│   │   ├── ticket-transcript.ts
│   │   ├── ticket-panel.ts
│   │   ├── ticket-setup.ts
│   │   ├── welcome.ts
│   │   ├── roles.ts
│   │   ├── joinrole.ts
│   │   ├── stats.ts
│   │   ├── logs.ts
│   │   ├── embed.ts
│   │   ├── purge.ts
│   │   ├── permissions.ts
│   │   ├── backup.ts
│   │   ├── moderation.ts       # warn / mute / kick / ban / cases
│   │   ├── automod.ts
│   │   ├── poll.ts
│   │   ├── giveaway.ts
│   │   ├── tag.ts
│   │   ├── economy.ts
│   │   ├── birthday.ts
│   │   ├── tempvoice.ts
│   │   └── help.ts
│   └── editors/                # Browser UI assets served by local editors
│       ├── shared/             # tokens.css + Select / SaveBar / dialog primitives
│       ├── embed/              # app.ts (React) + style.css — one folder per dashboard tab
│       ├── moderation/         # cases, escalation ladder, mute settings
│       ├── automod/            # filter rules and exemptions
│       ├── engagement/         # polls + giveaways
│       ├── community/          # tags, birthdays, voice rooms
│       ├── economy/            # currency, shop, balances
│       ├── analytics/          # churn, hours, channels, command usage
│       ├── role/
│       └── welcome/
├── assets/
│   └── logo.svg                # Default bot logo (until one is uploaded)
├── data/                       # Persistent data (auto-created)
├── temp/                       # Transcripts and uploads (auto-created)
├── .env.example
├── package.json
└── README.md
```

See [[Customization]] → "Adding new commands" for how to extend it.
