# Customization

## Changing the command prefix

Dashboard → **Server setup → Commands**. Up to 8 characters, no spaces; the field shows the command it produces as you type. Saving applies it to the running bot at once — the command router reads it per message — and rebuilds the dashboard pages that print example commands. Clearing the field falls back to `PREFIX` in the environment, then to `!`:

```env
PREFIX=?
```

## Changing the name and logo

Open the dashboard, go to **Server setup → Branding**, and edit the display name or upload a logo (PNG, JPEG, GIF, WebP or SVG, up to 512KB). Both apply to the running bot at once — no restart. The name is what `config.botName` returns, so it covers the dashboard, page titles, transcripts, masqueraded messages and command replies; the logo is the sidebar mark and every page's favicon (the bot's Stoat avatar is set in Stoat, not here). The name saves with the page's **Save changes** bar; a picked logo uploads right away, and **Default** goes back to `assets/logo.svg`.

Branding is bot-wide rather than per server, so it is owner-only: a share-link guest never sees the card, and the API rejects the change even if the request is hand-crafted.

## Modifying transcript styles

Edit the CSS in `src/transcript.ts` in the `getStyles()` function.

## Modifying editor styles

Each editor has its own `src/editors/<name>/style.css`. All three share the same design tokens (`:root` variables at the top of each file) so you can change the palette once and propagate. The token set:

- `--bg`, `--panel`, `--panel-2`, `--input-bg` — surface tiers
- `--border`, `--border-strong`, `--border-focus` — borders
- `--text`, `--text-muted`, `--text-dim` — text tiers
- `--accent`, `--accent-hover`, `--accent-fg`, `--accent-soft` — primary accent
- `--danger`, `--ok` — semantic colors
- `--radius`, `--radius-lg`, `--font`, `--font-mono` — shape + type

## Adding new commands

1. Create a new file in `src/commands/`
2. Export an async function that takes `(message, args, client)`
3. Register it in `src/commands/index.ts`
4. If the command mutates server state, gate it with `requirePermission`:

```ts
import { requirePermission } from '../permissions.js';

export async function myCommand(message, args, client) {
  if (!(await requirePermission(message, client, ['ManageServer'], 'Manage Server'))) return;
  // ... command body
}
```

See [[Project Structure]] for where everything lives.
