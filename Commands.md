# Commands

Default prefix is `!` (change it in the dashboard — see [[Configuration]]).

**On this page:** [Tickets](#tickets) · [Welcome images](#welcome-images) · [Roles & reactions](#roles--reactions) · [Bot permissions](#bot-permissions-per-role) · [Stats channels](#stats-channels) · [Logs](#logs) · [Moderation cases](#moderation-cases) · [Automod](#automod) · [Polls & giveaways](#polls--giveaways) · [Tags, economy, birthdays, voice rooms](#tags-economy-birthdays-voice-rooms) · [Embeds, tools, backup](#embeds-moderation-tools-backup) · [Music](#music) · [Booru](#booru-image-search)

---

## Tickets

| Command | Description | Permission |
|---------|-------------|------------|
| `!ticket open [reason]` | Open a new ticket (10-min cooldown) | Anyone |
| `!ticket panel` | Send a reaction panel; reacting with 🎫 opens a ticket | Manage Server |
| `!ticket close` | Close the current ticket (must be in a ticket channel) | Creator or staff |
| `!ticket delete` | Generate transcript, delete DB record, delete channel | Creator or staff |
| `!ticket transcript` | Generate one HTML transcript in `temp/` | Anyone in the channel |
| `!ticket setup <open> <closed> <transcript> <role>` | Configure ticket IDs at runtime | Manage Server |
| `!ticket help` | Show ticket help | Anyone |

HTML transcripts are self-contained `.html` files with avatars, replies, attachments, embeds, system messages, date dividers, and markdown rendering (XSS-sanitized).

## Welcome images

| Command | Description | Permission |
|---------|-------------|------------|
| `!welcomer editor` / `!welcome editor` | Start the localhost Canva-style editor (port 3030 by default) | Manage Server |
| `!welcome set <channelId>` | Set welcome channel and enable welcomes | Manage Server |
| `!welcome message <text>` | Set welcome message (`{user}`, `{mention}`, `{server}`, `{count}` placeholders) | Manage Server |
| `!welcome image <on\|off>` | Toggle generated welcome image | Manage Server |
| `!welcome background <hex\|color\|imageUrl>` | Configure welcome image background | Manage Server |
| `!welcome textcolor <hex\|color>` / `!welcome accent <hex\|color>` | Configure colors | Manage Server |
| `!welcome layout <classic\|compact\|banner>` | Configure layout | Manage Server |
| `!welcome status` / `!welcome test [channelId]` | Inspect or test configuration | Anyone / Manage Server |

The editor supports multiple text/image layers, custom fonts, playlists, and 3 layouts (classic / compact / banner).

## Roles & reactions

| Command | Description | Permission |
|---------|-------------|------------|
| `!roles add <messageId> <emoji> <roleId> [emoji roleId ...]` | Add reaction-role mappings to a message in the current channel | Manage Roles |
| `!roles remove <messageId> [emoji ...]` | Remove mappings (all if no emoji given) | Manage Roles |
| `!roles list` | List saved reaction-role messages | Anyone |
| `!roles gradient <roleId> <col1> <col2> [col3] [--angle 90]` | Set a CSS linear-gradient role color | Manage Roles |
| `!roles editor` | Start the localhost role editor | Manage Server |
| `!joinrole add <roleId>` | Auto-assign a role to every new member | Manage Roles |
| `!joinrole remove <roleId>` | Stop auto-assigning a role | Manage Roles |
| `!joinrole list` | List configured join roles | Anyone |
| `!joinrole clear` | Remove all join roles | Manage Roles |

## Bot permissions (per role)

The permission column in every command table is the **default** rule. Each role — plus an `Everyone` rule that applies to all members — can override it per feature in the dashboard: **Roles → pick a role → Bot permissions**.

| Setting | Effect |
|---------|--------|
| `Inherit` | The default rule shown under the feature (the Stoat permission, the support role, or "anyone"). |
| `Allow` | Full access to that feature, including its management actions, without the Stoat permission. |
| `Deny` | The feature's commands are refused for members with that role. |

Rules resolve the way Stoat folds role overwrites: `Everyone` first, then the member's roles from the bottom of the role list to the top, and the highest role set to Allow or Deny wins (Deny wins between roles of equal rank). The server owner is never restricted, and a rule only applies to commands run in the server it was set in — a grant in one server never carries into another, so cross-server commands (`!sync`, `!backup`, `!reset`) are still checked against the target server's own rules.

Features cover tickets (use / staff / setup), moderation (cases, automod, `purge`, `perms`, antiraid, captcha), roles (reaction roles, join roles), community (leveling, welcome, stats, embeds, notify, free stuff, reminders, booru search, polls, giveaways, tags, economy, birthdays, voice rooms), automation (auto-responder, auto-react), music (use and DJ controls), and server operations (logs, sync, backup, reset, dashboard). Changes are written to `data/bot-permissions.json` and posted to the server log channel when logging is on.

## Stats channels

| Command | Description | Permission |
|---------|-------------|------------|
| `!stats add all <channelId> [label]` | Track all members in a channel | Manage Channels |
| `!stats add role <roleId> <channelId> [label]` | Track members for a specific role | Manage Channels |
| `!stats remove <channelId>` | Remove a stats channel config | Manage Channels |
| `!stats list` | List configured stats channels | Anyone |
| `!stats refresh` | Force refresh all stats channels | Anyone |

## Logs

| Command | Description | Permission |
|---------|-------------|------------|
| `!logs set <channelId>` | Set the log channel | Manage Server |
| `!logs disable` | Disable logging | Manage Server |
| `!logs status` | Show log status | Anyone |
| `!logs test` | Send a test log | Manage Server |
| `!logs debug` | Dump your member object shape (for diagnostics) | Manage Server |

Logs cover channel/member/role/message/server events.

## Moderation cases

| Command | Description | Permission |
|---------|-------------|------------|
| `!warn @user [reason]` | Record a warning; may trigger the escalation ladder | Manage Messages |
| `!mute @user [duration] [reason]` | Timeout a member (`!mute @user 2h spam`); falls back to a mute role when configured | Timeout Members |
| `!unmute @user [reason]` | Lift a mute early | Timeout Members |
| `!kick @user [reason]` | Kick a member | Kick Members |
| `!ban @user [duration] [reason]` | Ban; a duration makes it temporary and it is lifted automatically | Ban Members |
| `!unban <userId> [reason]` | Remove a ban | Ban Members |
| `!note @user <text>` | Staff-only note — the member is never told | Manage Messages |
| `!cases [@user]` / `!case <id>` | Case history, or one case in full | Manage Messages |
| `!case reason <id> <text>` / `!case delete <id>` | Edit or remove a record | Manage Messages (delete: Ban Members) |
| `!modstats` | Totals per action and the busiest moderators | Manage Messages |

Escalation rules ("3 warnings → 1h mute, 5 → ban"), the mute role, the case channel and DM notices are configured in the dashboard **Moderation** tab. Warnings older than the configured expiry stop counting toward escalation.

**Examples**
```
!warn @spammer stop advertising
!mute @user 2h spamming in general
!ban @raider 7d raiding
!ban @user permanent ban evasion
!cases @user            # full history for one member
!case 42                # one case in detail
```
Durations accept `10m`, `2h`, `2h30m`, `7d`, or `permanent` (see the shared parser).

## Automod

| Command | Description | Permission |
|---------|-------------|------------|
| `!automod on` / `off` / `status` / `list` | Turn filtering on and inspect it | Manage Server |
| `!automod add <type> [action] [duration]` | Add a rule | Manage Server |
| `!automod words <id> add\|remove <word…>` | Edit a word list (`*` is a wildcard) | Manage Server |
| `!automod set <id> threshold\|action\|window\|name <value>` | Tune a rule | Manage Server |
| `!automod remove <id>` / `!automod toggle <id>` | Delete or pause a rule | Manage Server |
| `!automod exempt role\|channel <id>` | Toggle a server-wide exemption | Manage Server |

**Rule types:** `words`, `invites`, `links`, `mentions`, `spam`, `duplicates`, `caps`, `emoji`, `newlines`, `zalgo`, `attachments`.
**Actions:** `delete` (remove the message only), `warn`, `mute`, `kick`, `ban` — the rest also delete the message and open a moderation case. Members holding Manage Messages, Manage Channel, Kick or Ban are exempt by default.

**Examples**
```
!automod on
!automod add invites delete            # delete any invite link
!automod add words mute 1h             # add a banned-word rule that mutes for 1h
!automod words 3 add scam *crypto*     # add words to rule #3 ( * = wildcard )
!automod set 3 threshold 5             # tune a rule's numeric threshold
!automod exempt channel <#staff-chat>  # never filter this channel
```

## Polls & giveaways

| Command | Description | Permission |
|---------|-------------|------------|
| `!poll "Question" "A" "B"` | Post a poll (up to 10 options); `--time 2h`, `--multi`, `--anon` | Manage Messages |
| `!poll list` / `!poll end <id>` / `!poll delete <id>` | Manage polls | Manage Messages |
| `!giveaway start 1h 2w <prize>` | Host a giveaway (`!gstart` is the same) | Manage Server |
| `!giveaway end <id>` / `reroll <id> [count]` / `list` / `info <id>` | Draw, redraw, inspect | Manage Server |

**Giveaway flags:** `--level N`, `--role <roleId>`, `--age N` (account age in days), `--bonus <roleId>:N` (extra entries), `--desc <text>`. Entry is a 🎉 reaction, and an ineligible member is told why immediately.

**Examples**
```
!poll "Best pet?" "Cat" "Dog" "Stoat" --time 1d --multi
!giveaway start 1h 1w Nitro                       # 1-hour draw, 1 winner
!giveaway start 2d 3w "Steam key" --level 5 --bonus <%booster>:2
!giveaway reroll 7 2                              # pick 2 new winners for giveaway #7
```
The first duration is how long entry stays open; the second (`1w`, `2w`, `3w`…) is the number of **w**inners.

> **Renamed:** `!giveaway` and `!giveaways` used to open the Free Stuff feed (free games and deals). They now run your own giveaways, which is what those words mean to a member. The feed keeps its unambiguous names: `!freestuff`, `!free`, `!freegames`, `!deals`.

## Tags, economy, birthdays, voice rooms

| Command | Description | Permission |
|---------|-------------|------------|
| `!tag create <name> <content>` | Make `!<name>` answer with that content | Manage Messages |
| `!tag list` / `search` / `info` / `raw` / `alias` / `restrict` / `channel` | Manage tags | Manage Messages (read-only for `list`) |
| `!balance` / `!daily` / `!work` / `!pay @user <amount>` | Earn and move currency | Anyone |
| `!shop` / `!buy <item>` / `!inventory` / `!rich` / `!gamble <amount>` | Spend it | Anyone |
| `!eco on\|off\|status` / `!eco add\|remove\|set @user <amount>` / `!eco reset @user\|all` | Economy admin | Manage Server |
| `!birthday set <date>` / `remove` / `show` / `next` / `list` | Birthday registry | Anyone |
| `!birthday channel\|role\|hour\|offset\|message\|year\|test` | Birthday setup | Manage Server |
| `!vc create` / `name` / `limit` / `lock` / `unlock` / `claim` / `close` / `list` | Temporary voice rooms (after `!vc on`) | Anyone |
| `!vc on\|off\|status` / `!vc hub <id>` / `!vc notice <id>` | Voice room setup | Manage Server |

Tags resolve only after every built-in command has been ruled out, so a tag can never shadow `!ban`. Economy coins are deliberately separate from leveling XP: buying a role should not cost you rank. Stoat has no API for moving members between voice channels, so joining the hub posts a link to the new room rather than dragging the member into it.

## Embeds, moderation tools, backup

| Command | Description | Permission |
|---------|-------------|------------|
| `!embed editor` | Start the localhost embed editor (live preview, saved library, direct send) | Manage Server |
| `!purge <count>` / `!masseliminate <count>` | Bulk delete messages in the current channel | Manage Messages |
| `!perms ...` / `!permissions ...` / `!massperms ...` | Bulk-edit channel permissions | Manage Permissions |
| `!backup create [name]` / `!backup list` / `!backup import <file> [--confirm]` | Server config snapshots — recreates channels, roles, permissions, bot data, and panel/ticket messages (via Masquerade) | Manage Server |
| `!backup preview <file> [targetServerId]` | Diff a backup against the live server: which names already exist, what would be created, which data files get overwritten. Changes nothing. | Manage Server |
| `!reset <serverId>` | Wipes the entire server. Requires terminal confirmation on the host machine. | Manage Server + terminal |
| `!help` / `!help all` | Show categorized help | Anyone |

See [[Backup and Restore]] and the [[Reset Command]] for the full details on those two.

## Music

The bot needs **Connect** and **Speak** in the voice channel. Playback commands work for anyone in the bot's voice channel, and for members with Manage Server or Move Members. Runs on stoatbot.js' built-in LiveKit voice.

| Command | Description | Permission |
|---------|-------------|------------|
| `!play <song\|link>` / `!p` | Join your voice channel and play or queue. Links: YouTube (videos, playlists, live), YouTube Music, SoundCloud, Spotify track/album/playlist, direct audio and radio stream URLs. Text search flags: `--sc` SoundCloud, `--ytm` YouTube Music (default YouTube) | In voice |
| `!playnext <song\|link>` / `!pn` | Same, but queued at the front | In voice |
| `!radio <stream link>` / `!fm` | Play an internet radio station. Streams: Icecast/SHOUTcast (`http`, `https`, `icy://`), HLS `.m3u8`, DASH `.mpd`, `rtsp://`, `rtmp://`, `mms://`; any codec ffmpeg decodes (MP3, AAC/AAC+, Opus, Vorbis, FLAC, NSV, WMA…). Playlist files: `.pls`, `.m3u`, `.asx`/`.wax`/`.wvx`, `.xspf`, `.ram`/`.rpm`, `.smil`, `.wpl`, `.b4s`, `.qtl`, `.strm`. The link's content decides what it is, so mislabeled playlists and extension-less links work too. Look up a station's stream links on [streamurl.link](https://streamurl.link/). Reads the station name, genre and bitrate, reconnects when the stream drops, and `!radio` with no link shows the song on air | In voice |
| `!search <query>` | Show 5 results; reply with a number to play one, `x` to cancel | In voice |
| `!join [channel]` / `!leave` | Join your (or the named) voice channel / disconnect and clear the queue | In voice |
| `!pause` / `!resume` / `!skip` / `!skipto <n>` / `!stop` | Playback controls (`stop` clears the queue but stays connected) | Bot's voice channel |
| `!queue [page]` / `!np` | Show the queue / now playing with progress | Anyone |
| `!remove <n>` / `!move <from> <to>` / `!shuffle` / `!clear` | Edit the queue | Bot's voice channel |
| `!loop [off\|track\|queue]` / `!volume <0-200>` | Repeat mode; volume (saved per server) | Bot's voice channel |
| `!lyrics [song]` | Lyrics for the current track or a search, from [LRCLIB](https://lrclib.net) | Anyone |
| `!player` | Reaction control panel: ⏯️ ⏭️ ⏹️ 🔁 🔀 🔉 🔊 (give the bot Manage Messages so it can reset pressed buttons) | Bot's voice channel |
| `!music announce on\|off` / `!music status` | Toggle "Now playing" messages / show yt-dlp version, ffmpeg, and whether the YouTube fast path is active | Manage Server / Anyone |

Spotify links need no API keys: track names come from Spotify's public embed page, and the audio is matched on YouTube Music when the track comes up.

**How playback speed works:** YouTube goes through [youtubei.js](https://github.com/LuanRT/YouTube.js) first: searches, playlists and link lookups answer in well under a second, and videos that YouTube serves as plain audio files start playing in about 0.2 s. Label music and YouTube Music tracks are only served over YouTube's SABR protocol, which youtubei.js cannot stream, so those (and live streams) fall through to yt-dlp within a few hundred milliseconds and take about 2–3 s. To hide that wait, the next song in the queue starts downloading 45 seconds before the current one ends, so songs change over with no gap, and the first song after `!play` downloads while the bot is still joining the voice channel. Live streams are never fetched ahead. If youtubei.js keeps failing for other reasons (usually a YouTube change), the bot switches to yt-dlp only for 15 minutes; `!music status` shows which mode is active. The bot leaves after `MUSIC_IDLE_TIMEOUT_SEC` (default 180) with nothing playing or nobody else in the channel.

## Booru image search

| Command | Description | Permission |
|---------|-------------|------------|
| `!booru <site> [tags…]` | Post a random image from that site matching the tags | Anyone |
| `!<site> [tags…]` | Shortcut, e.g. `!danbooru cat_ears solo`, `!e926 fox`, `!derpi twilight_sparkle` | Anyone |
| `… -n <1-5>` | Post several results at once | Anyone |
| `!booru sites` | Every site, its shortcuts, and whether it is usable here | Anyone |
| `!booru settings` | This server's adult-content setting, blacklist and disabled sites | Anyone |
| `!booru blacklist add\|remove <tags…>` / `!booru blacklist clear` | Tags whose posts are never shown in this server | Manage Server |
| `!booru enable\|disable <site>` | Turn a site on or off in this server | Manage Server |
| `!booru nsfw on\|off` | Allow adult results in channels marked NSFW (on by default) | Manage Server |

Tags use each site's own syntax: `-tag` excludes, underscores stand for spaces, and on the Philomena sites (Derpibooru, Manebooru, Twibooru, Furbooru) `twilight_sparkle` is sent as `twilight sparkle`. The bot re-uploads the image (or attaches the video) so it shows inline; files over `BOORU_MAX_UPLOAD_MB` (default 20, Stoat's limit) are linked instead.

| Site | Shortcuts | Notes |
|------|-----------|-------|
| Danbooru | `danbooru` `dan` `db` | Two tags per search anonymously; a Gold account raises it |
| Safebooru | `safebooru` `sb` | |
| Gelbooru | `gelbooru` `gel` `gb` | Needs an account (user ID + API key) |
| TBIB | `tbib` `bigbooru` | |
| yande.re | `yandere` `yande` | |
| Konachan | `konachan` `kona` | |
| e621 / e926 | `e621`, `e926` | e926 is always safe-only; account optional (one account covers both) |
| Derpibooru | `derpibooru` `derpi` | Account (API key) optional |
| Manebooru | `manebooru` `mane` | |
| Twibooru | `twibooru` `twi` | |
| Furbooru | `furbooru` `furbu` | |
| e6AI | `e6ai` | AI-generated furry art |
| AllTheFallen | `atfbooru` `atf` `allthefallen` | NSFW channels only; Danbooru-compatible API |
| Rule34 | `rule34` `r34` | NSFW channels only; needs an account (user ID + API key) |
| Rule34 Paheal | `paheal` `r34p` | NSFW channels only; no random sort on the site, so the bot picks a random page |
| Xbooru | `xbooru` | NSFW channels only |
| Hypnohub | `hypnohub` | NSFW channels only |

Site accounts are added in the dashboard **Booru** tab, never in `.env`. Saving a key makes one real API call first and refuses a key the site rejects (with a "Save anyway" for when the site is down). Keys are shared by every server, encrypted with AES-256-GCM into `data/secrets.json`, and never sent back to the browser; share-link guests cannot see or change them. The master key is `YAOSB_SECRET_KEY` when set, otherwise a random key generated in `data/secret.key`. The same tab holds each server's adult-content switch, site toggles and blacklist.

Adult results are limited to channels marked NSFW: outside NSFW channels (and in DMs), only general-rated posts are shown, and adult-only sites are refused. In NSFW channels every rating is allowed unless the server ran `!booru nsfw off`. The per-server blacklist applies on top.
