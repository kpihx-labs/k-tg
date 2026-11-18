---
name: k-tg
description: tg-proxy — Telegram admin proxy CLI. Replaces old `tg` binary. Bot/user management, BotFather, raw access.
license: private
metadata:
  author: KπX
  scope: tool-memory
allowed-tools: "Bash(*), Read(*), Glob(*), *"
---

# KπX — Telegram (`tg-proxy`)


> **Project:** `$HOME/<workspace>/Proxies/tg-proxy/` · **Repos:** GitHub + GitLab (tg-proxy)
> **Related:** `k-tmux` (HITL shared gate) · `k-clis` (CLI registry)

## Identity

`tg-proxy` is a single Python CLI with two namespaces:
```bash
tg-proxy admin setup|status         # Always JSON
tg-proxy do <action> [payload|file] # Flat RPC, --format json|table, --output-file
```
Config: `~/.config/tg-proxy/.env` (`TG_API_ID` + `TG_API_HASH` only). Tokens stored in same file as `{USERNAME}_TOKEN`. Autosave: `/tmp/tg-proxy-autosave/{action}_{timestamp}.json`.

### Install
```bash
cd $HOME/<workspace>/Proxies/tg-proxy && uv tool install --editable .
```

---

## 23 `do` Commands (HITL status)

| Action | HITL | Backend | Action | HITL | Backend |
|--------|:----:|---------|--------|:----:|---------|
| `bot-list` | ❌ | MTProto | `chat-delete` | ❌ | Telethon |
| `bot-info` | ❌ | MTProto | `chat-delete-messages` | ❌ | Telethon |
| `bot-token` | ✅ | BF | `chat-move` | ❌ | Telethon |
| `bot-create` | ✅ | BF | `folder-list` | ❌ | Telethon |
| `bot-delete` | ✅ | BF | `folder-set` | ❌ | Telethon |
| `bot-send` | ✅ | BotAPI | `folder-delete` | ✅ | Telethon |
| `bot-send-file` | ✅ | BotAPI | `updates` | ❌ | BotAPI |
| `bot-photo` | ❌ | Telethon | `webhook-get` | ❌ | BotAPI |
| `chat-list` | ❌ | Telethon | `webhook-set` | ❌ | BotAPI |
| `chat-read` | ❌ | Telethon | `webhook-del` | ❌ | BotAPI |
| `chat-send` | ✅ | Telethon | **`raw`** | ✅ | Generic |
| `chat-send-file` | ✅ | Telethon | `admin setup` | ✅ | Telethon |
| `chat-download` | ❌ | Telethon | `admin status` | ❌ | Telethon |

### `chat-download` CLI signature
`chat-download` takes `message_ids` as a list of integers and `out` as the target directory (not `message_id` singular, nor `dest`). Example:
```bash
tg-proxy do chat-download '{"chat":"@<default-bot>","message_ids":[14362,14363],"out":"/tmp/tg_captures"}'
```

### HITL rule (CRITICAL)
`raw` + all ✅ above MUST run in a **tmux ops pane** (any idle pane — `tmux display-message -p -t <pane> '#{pane_current_command}'` first, never send into a busy one). Pattern (updated 2026-08-27 — the old "poll with sleep"/"capture-pane" guidance below was STALE and directly contradicts `k-tmux`'s armed-notify discipline, fixed here):
1. `tmux send-keys -t <session>:<win>.<pane> "TMUX_TIMEOUT=<secs> TMUX_LINES=<n> tg-proxy do <action> '<payload>'" Enter` — armed automatically by `tmux-notify.js`.
2. **NEVER `sleep`/poll manually, NEVER `capture-pane` yourself** — wait for the automatic `<tmux-notify>` (or continue other parallel work; you'll be notified either way). Set `TMUX_TIMEOUT` generously (e.g. 300s) for HITL approval prompts — the approval click itself takes real human time.
3. **Use `raw` ONLY if no dedicated `do` command exists.**

### `bot-info` extras
Returns `about` + `description` (since v4.0.0) via `GetBotInfoRequest(lang_code="")`. If descriptions seem empty: check lang_code mismatch (BotAPI sets fallback, not "en").

### 🔴 New bot setup checklist (GRAVÉ — KπX directive 2026-08-27, never skip)

Creating a bot via `bot-create` is NOT a finished setup. Every new bot MUST also get:

1. **Folder placement** — add it to the **`<labs-folder>`** Telegram folder (`folder-set` is an UPSERT/**replace**, not additive — always pass the FULL current chat list from `folder-list` PLUS the new bot, never just the new bot alone, or the rest get silently dropped).
2. **An icon (profile photo)** — every bot MUST have one, never left blank. No dedicated `do` action exists for uploading a photo (`bot-photo` only **downloads** an existing one) — the flow goes through BotFather's `/setuserpic` conversation, 3 steps:
   - `raw '{"method":"/setuserpic","protocol":"bf"}'` (✅ HITL, tmux) → BotFather asks "Choose a bot to change photo."
   - `chat-send` (❌ no HITL) to BotFather (ID `<id>`) with the bot's `@username` as plain text — continues the SAME BotFather conversation (state tracked server-side by BotFather, not by the API call).
   - `chat-send-file` (❌ no HITL) to BotFather with the photo file path — sets it.
   - Verify via `chat-read` on BotFather (no success is ever assumed silently).
   - To REUSE another bot's icon: `bot-photo '{"bots":["@<source-bot>"]}'` downloads it to `/tmp/tg-bot-photos/<username>.jpg` first, then feed that path into `chat-send-file` above.
3. **Missing on an older bot?** Same 2 steps apply retroactively — this checklist is not create-time-only.

---

## Bot Inventory (14 bots, all in `<labs-folder>` folder)

> **2026-10-03 — `@<hermes-bot>` (ID <id>) CRÉÉ.** Display "Hermes Ubuntu", consumer = the Hermes Agent gateway (`TELEGRAM_BOT_TOKEN` in `~/.hermes/.env`, provider NVIDIA NIM via `k-hermes`). Created with `tg-proxy do bot-create '{"bots":[{"name":"Hermes Ubuntu","username":"<hermes-bot>"}]}'` — group-join and inline mode auto-disabled by the flow. Token pulled with `bot-token` → `K_HERMES_UBUNTU_BOT_TOKEN` in `~/.config/tg-proxy/.env`. Icon = `@<opencode-bot>`'s, set through the 3-step `/setuserpic` (raw bf → `chat-send` @handle → `chat-send-file`), verified `Success! Profile photo updated.` (msg 15861), `bot-info` confirms `photo: true`.
>
> 🔴 **`bot-create` payload shape is a trap.** It takes `{"bots":[{"name":"X","username":"x"}]}`, NOT a flat `{"display_name":..,"username":..}`. The wrong shape returns `status: "ok"` with `data: []` — a **false success** that creates nothing. Same class of trap on `chat-send` / `chat-send-file`, which take `to` + `message` (+ `files`), not `chat` + `message`. Always `--help` the action before the first call.
>
> 🔴 **`folder-set` UPSERT traps (both hit on 2026-10-03).** (1) Display names are ambiguous: `"KπX"` resolved to **KπX's own personal account** ("<operator>") and silently *replaced* `@<default-bot>` in the folder. (2) Bare numeric IDs are **silently dropped** (`chat_count` came back lower than sent, no error) despite `--help` advertising "@usernames or IDs". **Always pass full `@handles`, then verify with `folder-list`** — the action's own `chat_count` does not tell you *which* entries resolved.
>
> ⚠️ The bot token is echoed in BotFather's `/token` reply, so it lands in the agent-visible output **and** in `/tmp/tg-proxy-autosave/chat-read_*.json` on disk. Retrieve it, hand it to KπX, and do not echo it further.

> **2026-10-03 — `@<retired-bot>` (ID <id>) SUPPRIMÉ.** OpenClaw totalement purgé de la machine ; le bot Telegram survivait côté serveur (`bot-list` le confirmait encore, `bot_can_edit: true`). Suppression exécutée via `tg-proxy do bot-delete '{"bots":["@<retired-bot>"]}'` (HITL, BotFather) et **vérifiée**: BotFather a répondu `Done! The bot is gone.` (msg 15825) après la double confirmation `Yes, I am totally sure.`, et le `bot-list` de contrôle ne retourne plus que les 13 bots restants. Opération irréversible, le token ne peut être récupéré. Le `KP_OPENCLAW_BOT_TOKEN` correspondant dans `~/.config/tg-proxy/.env` (et sa copie `.env~`) devient un secret mort : KπX peut le retirer (secrets zero-touch pour les agents). Son ID fantôme `<id>` a été retiré du dossier `<labs-folder>` le 2026-10-03 (UPSERT par @handles).

Ask `tg-proxy do bot-list` for live data. Quick reference:

| @username | Display | ID | Ver | Webhook |
|-----------|---------|----|:---:|:-------:|
| @<docker-host-bot> | Dockerhost | <id> | 1 | ❌ |
| @<n8n-bot> | N8N | <id> | 1 | ❌ |
| @<opencode-bot> | OpenCode | <id> | 1 | ❌ |
| @<hermes-bot> | Hermes Ubuntu | <id> | 1 | ❌ |
| @<ubuntu-bot> | Ubuntu | <id> | 53 | ❌ |
| @<flow-bot> | Flow | <id> | 1 | ❌ |
| @<default-bot> | KπX | <id> | 1 | ❌ |
| @<labs-bot> | <labs-folder> | <id> | 1 | ❌ |
| ~~@<retired-bot>~~ | ~~OpenClaw~~ **SUPPRIMÉ 2026-10-03** (bot-delete BotFather) | <id> | 159 | ❌ |
| @<phone-bot> | S25 | <id> | 1 | ❌ |
| @<linkedin-bot> | LinkedIn | <id> | 1 | ❌ |
| @<mail-bot> | Mail | <id> | 1 | ❌ |
| @<sentinel-bot> | PVE | <id> | 6 | ❌ |
| @<tick-bot> | Ticktick | <id> | 1 | ❌ |
| @<whats-bot> | Whatsapp | <id> | 1 | ❌ |

13 of 14 have about+description set (2026-07-26) — `@<opencode-bot>` created 2026-08-27 via `tg-proxy do bot-create` (verified clean via `chat-read` on BotFather, group-join+inline disabled by the automated flow), about/description not yet set (optional polish, skipped to stay token-efficient — former consumer: `opencode-notify` plugin — ARCHIVED 2026-11-18, no longer wired; see `k-opencode/SKILL.md`). All tokens in `~/.config/tg-proxy/.env` (this one under `K_OPENCODE_BOT_TOKEN`) — the `.agents` kernel's own copy for the notification plugin lives separately in `~/.agents/.env` as `TELEGRAM_OPENCODE_TOKEN` (KπX adds it manually, secrets zero-touch). All webhooks empty (polling mode). Default capture bot: `@<default-bot>` (ID <id>).

### Channels & BotFather
BotFather ID: **<id>**. Channels: public news and interest channels (names omitted).

---

## Security — Config Directory Permissions

The `~/.config/tg-proxy/` directory and its files contain API credentials + session data:

| Path | Required Permission |
|------|-------------------|
| `~/.config/tg-proxy/` | `700` (drwx------) |
| `~/.config/tg-proxy/.env` | `600` (-rw-------) |
| `~/.config/tg-proxy/user.session` | `600` (-rw-------) |

Set after `tg-proxy admin setup`:
```bash
chmod 700 ~/.config/tg-proxy
chmod 600 ~/.config/tg-proxy/.env ~/.config/tg-proxy/user.session
```

## Secrets (always in `~/.config/tg-proxy/.env`)

`TG_API_ID=<id>` · `TG_API_HASH=...` · 12 × `{USERNAME}_TOKEN` actifs (convention: uppercase @username + `_TOKEN`) — le 13e, `KP_OPENCLAW_BOT_TOKEN`, est un secret mort depuis la suppression du bot du 2026-10-03, à retirer par KπX.

---

## Operational Memory

| File | Role |
|------|------|
| `references/telegram-processed-state.md` | Last triaged message IDs per chat |
| `references/log.md` | Operation log |
| `references/insights.md` | Durable patterns |


