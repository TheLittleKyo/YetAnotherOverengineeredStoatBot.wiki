# Share Links (remote dashboard access)

The dashboard is loopback-only (see [[Security]]), so the operator mints a **share link** to let someone else open it from another machine. From the dashboard's share menu:

- A Cloudflare **quick tunnel** starts (`cloudflared tunnel --url`), publishing the dashboard at a random `https://<sub>.trycloudflare.com` address. No Cloudflare account, no inbound port opened — cloudflared dials out.
- `cloudflared` is found on `PATH`, or downloaded once into `data/bin/`. That auto-download covers **Windows and Linux only**; on macOS install it yourself (`brew install cloudflared`) or minting a link fails.
- Each link carries a 32-byte random token, a scope of **read** or **read-edit**, a TTL between 1 minute and 7 days (1 hour by default), and — unless you turn it off — a **single-use** bind to the first guest's browser session.
- Guests are confined to the server the link was minted for and can never reach the cross-server `sync`, `ops` and `debug` sections. Read-scope guests get 403 on any write.
- The tunnel shuts down on its own once every link has expired (checked every 2 minutes), and links can be revoked from the dashboard at any time.

> ⚠️ Anyone holding a live link has exactly the access that link grants, so **treat the URL like a password**: send it over a private channel and revoke it when done.
