# botsu architecture

Technical overview for contributors and forks. For setup and testing see [testing.md](testing.md);
for what's planned see [roadmap.md](roadmap.md).

## Goals that shape the design

- **One bot, several chat platforms.** Discord and Fluxer today, maybe Stoat later. Features are
  written once and work everywhere.
- **Platform churn stays contained.** Platform libraries are young (fluxer-rust is 0.x); when one
  breaks, the fix should touch one crate.
- **Lean.** One process, no Java, no external database server. SQLite in a single file.

## Crates

```
crates/
├── botsu-core      platform-neutral: adapter traits, commands, alerts, storage
├── botsu-discord   Discord adapter (serenity)       — only crate that imports serenity
├── botsu-fluxer    Fluxer adapter (fluxer-rust)     — only crate that imports fluxer-rust
└── botsu           binary: env config, logging, wiring, one task per platform
```

`botsu-core` must never depend on a platform library. General-purpose crates (HTTP, SQLite, XML)
are fine there, which is why features like alerts live in the core.

## How a command flows

```
 Discord gateway ──► botsu-discord ─┐                         ┌─► ChatAdapter::send_message
                    (translate to   │   Bot::handle_message    │   (back through the same adapter)
 Fluxer gateway  ──► botsu-fluxer  ─┴─► IncomingMessage ──► prefix parse ──► Command::run
                                                                  │
                                                                  └─► Store (SQLite), HTTP (YouTube/Twitch)
```

1. An adapter receives a platform event and translates it into a core `IncomingMessage`
   (platform, guild/server ID, channel ID, author, content). All IDs are strings.
2. `Bot::handle_message` ignores bots, checks the prefix (`BOTSU_PREFIX`, default `$`), looks up
   the command and runs it with a `CommandContext`.
3. The command replies through `ctx.chat`, the same platform's `ChatAdapter`.

Errors: `Error::Usage` and `Error::Unsupported` are shown to the user as-is; anything else is
logged and the user sees a generic message.

### Background work (alerts)

Pollers don't have an incoming message to reply to. Each adapter calls `bot.register_chat(..)`
once connected, and pollers look up `bot.chat(platform)` to post.

## Adapter interface

`ChatAdapter` (in `botsu-core/src/adapter.rs`) is everything the core may ask of a platform:

| Method | Required | Used by |
|---|---|---|
| `platform()`, `capabilities()` | yes | everything |
| `send_message(channel, text)` | yes | replies, alerts |
| `delete_message`, `bulk_delete` | no | cleanup (phase 4) |
| `find_channel(guild, name)` | no | `import` with channel names |
| `channel_guild`, `guild_owner` | no | channel-in-this-server check, permissions |
| `member_roles`, `roles`, `add_role`, `remove_role` | no | permissions, `addrole`/`removerole`, `set` |
| `recent_messages(channel, before, limit)` | no | `cleanup` |
| `bot_user_id`, `user_name` | no | moderation (hierarchy check, names in the mod-log) |
| `kick`, `ban`, `unban`, `bans`, `timeout` | no | moderation (phase 5); reasons go to the audit log |
| `send_embed(channel, text, embed)` | no | alerts (embed with a large image; plain text if refused) |
| `send_file(channel, text, name, bytes)`, `text_channels(guild)` | no | settings export/import (`transfer.rs`); `IncomingMessage.attachments` carries the uploaded file |
| `send_dm_file`, `read_structure(guild)` | no | `admin structure export` (Discord reads roles, channels, role overrides, name/icon/banner) |
| `set_guild_look`, `set_everyone_permissions`, `create_role`, `create_channel` | no | `admin structure confirm` (Fluxer builds it; 429 replies are waited out in `FluxerChat::call`) |
| `send_dm(user, text)`, `guild_name` | no | moderation DMs (`set moddm on`). Fluxer opens the DM with `POST /users/@me/channels` |

Optional methods have default bodies that return `Error::Unsupported`, so a platform that can't
do something answers "not supported on X" instead of failing oddly. Add methods as features need
them.

### Voice

`VoiceAdapter` (`botsu-core/src/voice.rs`): `user_channel`, `voice_members`, `join`, `play`,
`stop`, `leave`. `play` takes a file path or URL; **ffmpeg** decodes it in both implementations.

| | Discord (`DiscordVoice`) | Fluxer (`FluxerVoice`) |
|---|---|---|
| Transport | songbird 0.6 (Discord voice, DAVE via `davey`) | LiveKit room via fluxer-rust |
| Audio path | ffmpeg → 48 kHz stereo f32 PCM → songbird `RawAdapter` (needs symphonia's `pcm` feature) | fluxer-rust `play_music` (ffmpeg → s16 PCM → LiveKit) |
| Who is in voice | GUILD_CREATE snapshot + VOICE_STATE_UPDATE (no serenity cache) | GUILD_SYNC / PASSIVE_UPDATES snapshots + VOICE_STATE_UPDATE |

Each platform runs in its own task (`keep_running` in `crates/botsu/src/main.rs`): if it fails,
for example a self-hosted Fluxer that's down, it's started again after 30 s, doubling to 10 min,
while the other platforms keep running. Nothing makes the process exit except a shutdown signal.

`main` creates the voice adapters before the platforms connect, hands them to `Music` and passes
each to its platform's `run`, which fills in the connection and voice states. The Docker image
carries a static ffmpeg binary (`mwader/static-ffmpeg`) because Debian's package adds ~650 MB of
desktop libraries.

### Music

`music.rs`: a `Guild` per (platform, server) with a queue, the current track, the text channel
for "now playing" and a player task. `music play` looks the query up with yt-dlp
(`--flat-playlist -J`: title, length, page URL; `ytsearch1:` for words) and queues it. The player
starts `yt-dlp -f bestaudio/best -o -` when the track starts and pipes it into the adapter's
ffmpeg (`AudioInput::Pipe`): yt-dlp does the fetching, since YouTube often refuses bare stream URLs
handed to ffmpeg. It then polls `is_playing` every second (after a 5 s grace) until it ends
or a skip (`Notify`, new per player task) arrives. `music pause|resume` (or `play` with no
arguments while paused) calls the adapter's
`set_paused` and marks the `Guild` paused: the player doesn't end a paused track, and gives a
resumed one the 5 s grace again. `is_playing` is false while paused, so the idle timer still
leaves after 10 minutes. `music volume <0-150>` saves the server's volume in `guild_settings`
(`music_volume`; unset = 100) and calls the adapter's `set_volume`, which also applies to later
tracks; the core hands the saved value to the adapter whenever it joins. Discord: songbird's track
volume. Fluxer: the vendored player scales each 20 ms frame (clamped, so above 100 can clip).
Queues aren't stored; a restart empties them.

`ytdlp.rs`: botsu downloads the standalone yt-dlp into `<data dir>/bin` (no Python needed),
updates it with `-U` daily and on `music update`; `BOTSU_YTDLP` uses another copy. YouTube needs a
JavaScript runtime since yt-dlp 2025.11: the image copies Deno from `denoland/deno:bin-*` and
points `XDG_CACHE_HOME`/`DENO_DIR` at `/data/cache` (the bot user has no writable home).

## Data model

One SQLite file: `<BOTSU_DATA_DIR>/botsu.db` (`data/botsu.db` locally, `/data/botsu.db` in Docker).
Code: `botsu-core/src/storage.rs`.

### Migrations

`MIGRATIONS` is an append-only list of SQL scripts. The database's `PRAGMA user_version` records
how many have run; on startup the rest are applied in order, each in a transaction. **Never edit a
migration that has shipped**: add a new one. The database runs in WAL mode.

### `subscriptions`

One row per (source → destination channel). The same source can post to many channels, on any
platform.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER PK | |
| `kind` | TEXT | `youtube`, `twitch` or `freegames` |
| `source_id` | TEXT | YouTube channel ID (`UC…`), Twitch user ID (numeric, stable across renames), or the store (`epic`, `steam`, `gog`) |
| `source_name` | TEXT | Display name when subscribed (for lists) |
| `source_key` | TEXT | Twitch login (for URLs, removal); for YouTube the `@handle` if one was given, else the channel ID |
| `platform` | TEXT | `discord` or `fluxer`: which adapter posts it |
| `guild_id` | TEXT NULL | Server the subscription belongs to (NULL in DMs); scopes `list`/`remove` |
| `channel_id` | TEXT | Destination channel on that platform |
| `created_by` | TEXT | User ID that added it |
| `created_at` | INTEGER | Unix seconds |
| `include_shorts` | INTEGER (0/1) | YouTube: also post Shorts. Default 0 (migration 2) |
| `message` | TEXT NULL | Custom alert text with `{name}`, `{title}`, `{url}`, `{game}`, `{event}`; NULL = default text. Without `{url}` the link is added on its own line (migration 5) |
| `mention` | TEXT NULL | Role ID, `user:<ID>`, `everyone` or `here`, put in front of each alert (migration 5) |

Unique on `(kind, source_id, platform, channel_id)`.

`platform` keeps services apart: a Discord subscription is only ever posted through the Discord
adapter, and `list`/`remove` only see the platform they're typed on. Subscriptions aren't tied to
a bot application ID, so swapping the bot account (for example at cutover) keeps them working.
They're also not tied to a Fluxer instance: pointing the bot at a different instance with the same
database would leave Fluxer subscriptions pointing at channels that don't exist there.

### `seen_items`

Everything already handled, so nothing is posted twice, also across restarts. Shared by all
subscriptions of a source.

| Column | Type | Meaning |
|---|---|---|
| `kind` | TEXT | `youtube`, `twitch` or `freegames` |
| `source_id` | TEXT | As in `subscriptions` |
| `item_id` | TEXT | YouTube video ID, Twitch stream ID or GamerPower giveaway ID; `__baseline__` marks "subscribed" |
| `seen_at` | INTEGER | Unix seconds |

Primary key `(kind, source_id, item_id)`. Rows older than a year are pruned.

### `source_state`

Per-source state that isn't an item.

| Column | Type | Meaning |
|---|---|---|
| `kind` | TEXT | Currently only `twitch` |
| `source_id` | TEXT | Twitch user ID |
| `last_live_at` | INTEGER NULL | Last poll that saw the stream live |

Primary key `(kind, source_id)`.

### `pending_items` (migration 2)

YouTube items seen in a feed but not posted yet: scheduled streams and premieres waiting to start,
or items that couldn't be classified because the Data API was unavailable. Checked every poll.

| Column | Type | Meaning |
|---|---|---|
| `kind` | TEXT | `youtube` |
| `source_id` | TEXT | YouTube channel ID |
| `source_name` | TEXT | Channel name for the alert text |
| `item_id` | TEXT | Video ID |
| `title`, `url` | TEXT | For the alert text |
| `added_at` | INTEGER | Unix seconds; dropped after 14 days if it never goes live |

Primary key `(kind, item_id)`.

## Alerts

Code: `botsu-core/src/alerts/`. Both services use their official interfaces only; no web pages
are scraped.

| | YouTube | Twitch |
|---|---|---|
| New items | Official RSS feed `feeds/videos.xml?channel_id=…` (no key, no quota) | Helix `GET /streams` with an app access token |
| Classification | Data API v3 `videos.list` (`snippet.liveBroadcastContent`): `live` / `upcoming` / `none`. 1 quota unit per 50 items, only for new or waiting items | n/a: `/streams` only returns live streams |
| Interval | `YOUTUBE_POLL_SECONDS` (300, min 60), ±10% jitter | `TWITCH_POLL_SECONDS` (120, min 30), ±10% jitter |
| Item | video ID | stream ID (new for every broadcast) |
| Input | `UC…` ID or channel link; `@handle` and `/user/` links via Data API `channels.list` | login or twitch.tv link (resolved to the user ID) |

**Free games** (`alerts/freegames.rs`, command `freegames`): the GamerPower API
(`gamerpower.com/api/giveaways?platform=<store>&type=game`, free, no key), one request per
followed store every 30 minutes (fixed, ±10% jitter). Item: the giveaway ID. A store's first poll
(or `freegames add` for a store nobody follows yet) marks what's running as seen, so subscribing
never posts a backlog. The embed has the store as author, "Free Game: <name>", Price and Free
until fields and the game art; there's no text above it unless a mention or custom text is set.
GamerPower's Steam list includes key giveaways from other shops (Fanatical and similar).

Each source is fetched once per cycle no matter how many channels subscribe to it. The feed is
used for detection because polling every channel through the Data API would exceed the free
10,000 units/day; the API is only asked about the few items that are new.

**What gets posted for a new YouTube item:**

| Item | With `YOUTUBE_API_KEY` | Without |
|---|---|---|
| Short (feed link `/shorts/<id>`) | "posted a new Short", only to subscriptions with Shorts on | same |
| Regular upload | "posted a new video" | same |
| Live stream | "is live on YouTube" | "posted a new video" |
| Scheduled stream / premiere | waits in `pending_items`; "is live" when it starts | "posted a new video" when it appears |
| Stream that started and ended between polls | "was live on YouTube" | n/a |

**Rules that prevent spam:**

- **On subscribe or import of a new source:** everything currently in the feed (or the live
  stream) is marked seen, so only new uploads or streams are posted. If any channel (on any
  platform) already follows the source, nothing is marked: the poller owns its record, and an
  item it hasn't announced yet goes to every channel, the new one included. (Marking it would
  have swallowed it for the existing channels.)
- **Markdown:** names, titles and games are escaped (`escape_md`), so `Streamer_` or `*NEW*`
  can't turn the rest of a message italic or bold. Links are left as they are.
- **YouTube:** videos published more than 7 days ago are never posted, even if unseen (for example
  a video made public long after upload).
- **Twitch:** a new stream starting within 15 minutes of the previous one last being seen live
  counts as a reconnect and isn't announced again.
- **Embeds** (`set embeds on`, the default): the alert is botsu's own embed (title linked, channel
  as author, YouTube thumbnail `maxresdefault` via a HEAD check else `hqdefault`, or the Twitch live
  frame at 1280x720 with `?t=<now>` so apps don't show a cached frame). The text above it is
  "**name** event" or the custom text with `{url}` as `<url>`, never a bare link, so the app adds
  no second preview. A refused embed falls back to the plain text with the link.
- **Delivery failures** (missing permissions, deleted channel) are logged and not retried, so one
  bad channel doesn't block others or cause repeats.

**Import** (`alerts/import.rs`) parses free-form pasted lists: `UC…` IDs anywhere, Twitch names in
`a, b and c` lists, `youtube:`/`twitch:` section headings, and channel headings (`(1234…)` IDs,
`#name` or a bare non-Twitch word such as `news-feed`) that decide the destination channel.

## Permissions

Levels (`permissions.rs`), each including the ones below:

| Level | Who |
|---|---|
| bot owner | user IDs in `BOTSU_OWNERS` (any platform) |
| server owner | `ChatAdapter::guild_owner` |
| admin | a role in `guild_roles` with level `admin`, or any role with Administrator (bit 3; `@everyone` counts, its ID is the server ID on Discord) |
| mod | a role in `guild_roles` with level `mod` |
| everyone | |

Each `Command` declares `level()` (default everyone). `Bot::handle_message` works the caller's
level out (server owner, member roles, server roles: a few API calls) only when a command needs
more than everyone, refuses with "You need to be …", and passes the level in
`CommandContext::level`. `help` lists only what the caller may run. Lookup failures count as
everyone.

| Command | Level |
|---|---|
| `ping`, `help`, `tube`/`twitch` `add`/`list`/`remove` | everyone |
| `freegames` (all subcommands) | mod (`mention everyone`/`here`: admin) |
| `mod cleanup` | mod |
| `mod warn`, `kick`, `ban`, `tempban`, `unban`, `timeout`, `untimeout`, `case`, `cases`, `reason`, `unwarn`, `bans` | mod (`reason` on someone else's case: admin) |
| `mod warnings` | everyone for themselves; mod for others |
| `admin addrole`, `removerole`, `announce` | admin (roles with Administrator: server owner) |
| `set` | server owner |
| `tube`/`twitch import`, `tube shorts` | admin of that server |
| `music test`, `where`, `update` | bot owner (host diagnostics; the refusal shows the user's ID for `BOTSU_OWNERS`) |
| everything | bot owner (`BOTSU_OWNERS`): above the server owner on every server botsu is in, by user choice |

**Groups** (`command::Group`): `mod` (alias `moderation`) holds cleanup and the moderation
commands, `admin` holds addrole/removerole/announce, `music` the voice commands. Each subcommand
keeps its own level; the group's level is the lowest of them, `needs_level()` makes the bot look
the caller's level up anyway, and the group checks the subcommand's level itself. `!mod` alone
lists what the caller may use. Inside a subcommand `ctx.prefix` is `"!mod "`, so usage hints read
right; `ctx.bot_prefix` is the plain prefix.

Refusals of owner-only commands include the author's ID, so setting up `BOTSU_OWNERS` doesn't need
developer mode. **Channel arguments** go through `CommandContext::ensure_channel_here`
(`ChatAdapter::channel_guild`), so a channel ID from another server the bot is in is refused.

### `guild_roles` (migration 3)

| Column | Type | Meaning |
|---|---|---|
| `platform` | TEXT | `discord` or `fluxer` |
| `guild_id` | TEXT | Server |
| `level` | TEXT | `admin` or `mod` |
| `role_id` | TEXT | Role granting that level |

Primary key on all four columns.

## Moderation

`moderation.rs`. Every action (`warn`, `kick`, `ban`, `tempban`, `unban`, `timeout`,
`untimeout`) becomes a case, numbered per platform and server, and is posted to the mod-log
channel when one is set (`set modlog #channel`, stored in `guild_settings`). Mod-log posts use
names, not mentions, so they don't ping anyone.

**Hierarchy** (`ModTools::check_target`): nobody acts on themselves, the bot or the server owner.
Below the server owner, the target must be below the moderator in botsu's levels (a mod can't
kick an admin or another mod) and in role rank (highest role `position`). Banning a non-member by
ID skips the rank checks. The platform still enforces the bot's own rank and permissions; refusals
are shown as "I need …, and my highest role must be above theirs".

**Temp-bans** are permanent platform bans plus a `scheduled_unbans` row. A task
(`spawn_unban_scheduler`) checks every 30 s, starting at boot, so bans that came due while the
bot was down are lifted right away. If lifting fails it checks the ban list (unbanned by hand:
drop the row) and otherwise retries for 30 minutes, then reports to the mod-log. A permanent ban
or an unban cancels the schedule. Timeouts expire on the platform (max 28 days, Discord's limit).

**Autorole** (`set autorole`, `guild_settings.autorole`): adapters pass member joins to
`Bot::member_joined`, which gives the role to everyone but bots. A role with Administrator is
refused. A role with moderator permissions (Kick, Ban, Manage Channels/Server/Messages/Roles/
Webhooks, Timeout Members) gets a warning naming them, and is only set with
`set autorole <role> confirm`. Mention Everyone doesn't warn: Discord turns it on for new roles by
default. A failure (missing Manage Roles, role above the bot's) is
only logged.

**Mutes** give the server's mute role (`set muterole`; its channel permissions are up to the
server). With a duration, a `scheduled_unmutes` row is lifted by the same 30 s task; if removing
the role fails and the member no longer has it (or left), the row is dropped, otherwise retried
like temp-bans. A new mute replaces the schedule; `unmute` cancels it and also clears a timeout.
Without a mute role, `mute` is a timeout (duration required, max 28 days).

**DMs** (`set moddm on`): before warn, kick, ban, temp-ban, timeout and mute the member gets "You
were … in **server** [for …]. Reason: …". Sent before the action because after a kick or ban the
bot may share no server with them; a DM that fails only adds "(I couldn't DM them.)" to the reply.

### `mod_cases` (migration 4)

| Column | Type | Meaning |
|---|---|---|
| `platform`, `guild_id` | TEXT | Server |
| `number` | INTEGER | Case number, per platform and server (`MAX + 1`) |
| `action` | TEXT | `warn`, `kick`, `ban`, `tempban`, `unban`, `timeout`, `untimeout`, `mute`, `unmute` |
| `target_id`, `moderator_id` | TEXT | Users; moderator `''` = botsu (temp-ban or mute ended) |
| `reason` | TEXT? | Changed with `reason <n>` |
| `created_at` | INTEGER | Unix seconds |
| `expires_at` | INTEGER? | Temp-ban or timeout end |
| `revoked_at` | INTEGER? | Warning removed with `unwarn` (the case stays) |

Primary key `(platform, guild_id, number)`; index on `(platform, guild_id, target_id)`.

### `scheduled_unbans` (migration 4)

`(platform, guild_id, user_id)` primary key, `unban_at`, `case_number` (the tempban case),
`attempts` (failed lifts so far).

### `scheduled_unmutes` (migration 6)

Like `scheduled_unbans`, plus `role_id` (the mute role given, removed when `unmute_at` is due).

### `custom_commands` (migration 7)

`(platform, guild_id, name)` primary key, `response`, `created_by` (last create/edit),
`updated_at`. `custom.rs`: `cc create|edit|delete` (mods), `list`, `show`. `Bot::handle_message`
falls back to the server's custom command when no built-in matches; built-in names and aliases
are reserved (`Bot::reserved_names`, so `enable_custom_commands` runs after every other
registration). Placeholders: `{author}`, `{author.name}`, `{channel}`, `{0}`–`{9}`. Exported and
imported with the server's settings (`transfer.rs`, without `created_by`).

### `guild_settings` (migration 4)

Key/value per `(platform, guild_id, key)`. Keys: `modlog_channel`, `music_volume`, `mute_role`,
`mod_dm` (`on` or absent), `alert_embeds` (`off` or absent), `prefix` (`setprefix`; replaces the
default prefix in that server, read per message in `Bot::prefix_for`; `setprefix` also answers to
the default so a forgotten prefix can be reset).

## Configuration

Documented in [`.env.example`](../.env.example) and the [README](../README.md#configuration).
Code: `crates/botsu/src/config.rs`. Each setting is looked up in the environment first, then in
the settings file `<BOTSU_DATA_DIR>/botsu.env` (Docker `--env-file` rules: `KEY=value`, `#`
comments, no quotes). Locally the environment comes from `.env` (`scripts/run.ps1`, VS Code launch
configs).

**First start without a token:** the bot writes `botsu.env` from the embedded `.env.example`
(mode 660), logs where it is, and re-reads it every 30 seconds until `DISCORD_TOKEN` or
`FLUXER_TOKEN` is set, then starts. Settings that are present but invalid stop the bot with an
error instead.

**Container start:** `docker/entrypoint.sh` runs as root only to create `/data` and give it (and
files in it) to `PUID:PGID` (default 99:100), then `exec setpriv` drops to that user. Started
with `--user`, it skips that and runs the bot directly.

## Extending

**A new command:** implement `Command` (`name`, `help`, `run`) in the core and register it in
`crates/botsu/src/main.rs` with `bot.register(..)`. Give it its dependencies (store, HTTP client)
through its constructor.

**A new platform:**

1. New crate `botsu-<platform>`; the only one importing that platform's library.
2. Implement `ChatAdapter`; translate incoming messages into `IncomingMessage` and call
   `bot.handle_message`.
3. Call `bot.register_chat(..)` once connected, and `bot.register_invite(platform, url)` with the
   platform's invite link (the `invite` command lists every registered link).
4. Add a `Platform` variant and its storage name (`platform_str` / `parse_platform` in
   `storage.rs`), config in `crates/botsu/src/config.rs`, and a task in `main.rs`.

**A new table or column:** append a migration to `MIGRATIONS`.

## Platform library notes

- **fluxer-rust 0.2.1** (pinned with `=`): no slash commands, so commands are prefix-based
  everywhere. botsu discovers the API URL itself from `<instance>/.well-known/fluxer`
  (`endpoints.api_public` + `/v1`), because the library's own lookup uses the wrong path. It pulls
  in LiveKit/libwebrtc unconditionally; their versions are pinned in `Cargo.lock` to the ones
  fluxer-rust was tested with, and Windows builds need `+crt-static` (`.cargo/config.toml`).
- **serenity 0.12**: gateway + REST only, no cache. Needs the privileged Message Content intent
  for prefix commands. It also asks for the privileged Server Members intent (member joins, for
  autorole); if Discord refuses it, botsu reconnects without it and logs a warning.

## Server structure copy (`structure.rs`)

`admin structure export` (admins) DMs a JSON file with the server's roles (highest first; no
@everyone, no bot/integration/booster roles), @everyone's permissions, categories and channels
(text, announcement, voice; stage becomes voice, forum becomes text, noted as `converted_from`) in
creation order, each channel's per-role overrides, and the server's name, icon and banner (PNG
URLs). Member overrides and anything about members are left out. `admin structure import` + the
file (server owner) DMs a preview; `confirm` builds it: name/icon/banner, @everyone's permissions,
roles top-down (each new role lands at the bottom, so the order comes out right), then channels in
file order with overrides mapped to the new role IDs (@everyone → the new server's ID).
Permission bits are masked to the ones Fluxer defines (`FLUXER_PERMISSIONS`). Fluxer creates about
10 roles or channels a minute; `FluxerChat::call` waits out 429 replies (`retry_after`).

## Several Fluxer instances

Each Fluxer instance is its own `Platform`: `Fluxer` (the first `FLUXER_URL` entry, or the official
instance when `FLUXER_TOKEN` is given alone, as before), `FluxerMore(2..=9)` (further `FLUXER_URL`
entries) and `FluxerOfficial` (`FLUXER_OFFICIAL_TOKEN`). Every instance gets its own adapter, voice
adapter, task (`keep_running`) and invite link. `Platform::key()` is what the database and export
files store (`fluxer`, `fluxer2`…, `fluxer-official`); it's fixed per instance, so existing data
stays with the first instance and adding an instance never moves anyone's data.

