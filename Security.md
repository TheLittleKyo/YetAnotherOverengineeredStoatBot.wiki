# Security

- **Permission gates** — every mutating command (`!ticket setup`, `!logs set/disable/test/debug`, `!joinrole add/remove/clear`, `!roles add/remove`, `!stats add/remove`, the welcome editor commands) requires the corresponding Stoat permission (Manage Server / Manage Roles / Manage Channels). Read-only commands (`list`, `status`) are open. Dashboard [[bot permissions|Commands]] can widen or narrow those gates per role, and are always evaluated against the server the command acts on.

- **Transcript XSS hardening** — user-supplied HTML in ticket messages is escaped before markdown parsing. Only the bot's own mention/emoji/spoiler/underline tags survive; `<script>`, `<img onerror=...>`, `<iframe>`, etc. are rendered as inert text. Code blocks and inline code are protected from transformation.

- **Atomic JSON writes** — `writeJsonFile` writes to `${path}.tmp` then renames, with a direct-write fallback if rename fails (cross-volume, Windows). The SQLite stores commit through a write-ahead log, so a crash loses at most the last few writes and never corrupts the file.

- **Encrypted credentials** — API keys entered in the dashboard are sealed with AES-256-GCM (name-bound, tamper-checked) before touching disk, are write-only from the browser, and are hidden from share-link guests. With the default generated key file, this protects `secrets.json` if it leaks on its own; anyone who can read the whole `data/` directory can still decrypt, so set `YAOSB_SECRET_KEY` to keep the key elsewhere.

- **Local-only dashboard** — the dashboard and every editor it hosts bind to `127.0.0.1` and have no login. Requests must carry a loopback `Host` header (DNS-rebinding guard) and mutating requests must be same-origin (CSRF guard).

  > ⚠️ Do **not** bind it to `0.0.0.0` or put it behind a plain reverse proxy. To reach it from another machine, use a [[Share Links|Share Links]], which is token-authenticated.

- **Graceful shutdown** — SIGINT/SIGTERM close the editor HTTP servers, log out from Stoat, and force-exit after 6 seconds if anything hangs.

---

Related: [[Share Links]] · [[Data Storage]]
