# Modules

Open `!dashboard` → **Modules**. Every feature beyond the core (tickets, embeds, roles, purge, permissions, backups, dashboard) is a **module with a bot-wide on/off switch**, and a fresh install starts with all of them **off**.

A switched-off module costs nothing:

- its event handlers and timers do not run,
- its commands reply that it is off,
- and it is hidden from `!help`.

Music, the heaviest one, is not even loaded until it is switched on or used.

## Upgrading behaviour

Upgrading from a version without modules changes nothing: on first start, each module whose saved data shows it was set up is switched on, and the rest stay off. Restoring a backup does the same for modules you have not switched by hand.

The switches are stored in `data/modules.json` (bot-wide; **not** included in backups).

---

See [[Commands]] for what each feature does, and the [[Bot permissions|Commands]] section for narrowing or widening access per role.
