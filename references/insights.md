# k-tg — durable insights

> Update when a **reusable** Telegram / `tg` pattern appears (tokens, BotFather, capture workflow, infra-bot triage).

## Capture bots

- **Default bot (unspecified send):** when KπX says *send/envoi/forward to the bot* without naming one → **`@<default-bot>`** (display **Default**, alias `general`). It replaces the retired `@<default-bot>` and `@<labs-bot>`.
- **Display names (Telegram):** canonical set since 2026-12-19 — **Default, Android, Medias, PVE, PVE Debian, Fluid, Ubuntu, OpenCode, Hermes Ubuntu**. All use `k_*_bot` handles; `<operator>_*` is only a fallback if a `k_*` handle is already taken.
- **Vault:** store API tokens as **`TELEGRAM_DEFAULT_TOKEN`**, **`TELEGRAM_ANDROID_TOKEN`**, **`TELEGRAM_MEDIAS_TOKEN`**, **`TELEGRAM_PVE_TOKEN`**, **`TELEGRAM_PVE_DEBIAN_TOKEN`**, **`TELEGRAM_FLUID_TOKEN`** (legacy `TELEGRAM_DOCKERHOST_TOKEN` was read by the retired CT 100 Docker Host scripts and mapped to the Default bot; now only a compatibility fallback in `libs/notif/notifier.sh`).
- **First DM:** use `@username` with `tg user send` (numeric bot id may not resolve until entity cache warms).
- **Token display:** BotFather messages may be **truncated** in `tg user read` output — use BotFather **`/token`** or the Telegram client to copy the **full** secret into Vaultwarden.

## Infra bots

- **`tg send` (SENSY / bot→user pushes) in Agent shells:** run `set -a; source "$HOME/.agents/skills/k-ubuntu/scripts/backup_restore/.env"; set +a; tg send --bot ubuntu --plain "…"` so **tokens** `CHAT_ID` come from the Phoenix backup notifier config.
- **`tg bots`** only lists bots with **`TELEGRAM_*_TOKEN`** present in the **current** environment; ensure tokens are loaded (via `.kshrc` or env source) so all aliases appear.
- Homelab MCP bridge bots **`@<tick-bot>`**, **`@<whats-bot>`**, **`@<linkedin-bot>`**, **`@<mail-bot>`** were retired on 2026-12-19; their notification role is now covered by **`@<default-bot>`** (see **`## Bot inventory`** in `SKILL.md`).
- **OpenClaw Telegram** (2026-05-27): dedicated bot **`@<retired-bot>`** (id **<id>**). Gateway token = **`TELEGRAM_BOT_TOKEN`** in `$HOME/.config/openclaw/gateway.env`. Use **`dmPolicy: allowlist`** + **`allowFrom: [<id>]`** — no pairing. Place the bot in the Telegram **folder** **<labs-folder>** (filter id **11**) and **pin** the DM (not a new Telegram group). **`@<ubuntu-bot>`** = infra-only (`bot.py`).
- **Openclaw Ubuntu** was retired — remove **`TELEGRAM_OPENCLAW_UBUNTU_TOKEN`** from any secret shell if it is still exported.

## Webhooks, privacy & hardening (2026-12-19)

- **Webhook**: Telegram pushes every update (commands/messages sent to the bot) to an HTTPS endpoint instead of the bot polling `getUpdates` (long polling). `webhook-get` shows `url`, `pending`, `max_connections`, `last_error`; empty url = polling mode. A non-empty external url means a third party receives the bot's updates — check it on every audit. The compromised `@<sentinel-bot>` had `https://<external-host>/hook/<redacted>` plus a Russian spam description; it was contained with `webhook-del '{"bot":"@<sentinel-bot>","drop_pending":true}'` BEFORE deletion.
- **`drop_pending:true`**: discards updates queued while the webhook was active, so no stale/spoofed command is replayed after switching back to polling. Without it, pending updates would still be delivered on the next `getUpdates`.
- **`/setjoingroups Disable`**: forbids adding the bot to groups (bot stays in private chats only) — blocks group-based spam and abuse. **`/setinline Disable`**: forbids inline queries (`@bot` in any chat) — blocks unsolicited inline invocation. Both are BotFather conversation commands via `raw` protocol `bf`.
- **Code default**: `tg-proxy do bot-create` (`client.py` `bot_create`) automatically runs `/setjoingroups Disable` AND `/setinline Disable` for every newly created bot, reading BotFather's reply at each step. Older, manually created bots had no such guarantee — verify with `chat-read` on BotFather and apply both manually if absent.
- **Hardening new bot creation**: one `bot-create` per BotFather session; read BotFather's reply after EACH step; then verify `bot-info` (name/photo/description), `webhook-get` (empty url), group-join + inline disabled, token key present in the runtime credentials file, folder membership, and a visible `hi` message. Never batch several `bot-create` calls — BotFather enforces a creation quota (seen: `too many attempts. Please try again in 54144 seconds` ≈ 15 h after 3 bots). `/token`, `/deletebot` and `/setuserpic` are NOT subject to that creation quota.

## Notification suppression (2026-12-19, live-verified)

- **Two layers:** server-side `account.getNotifySettings` / `getGlobalPrivacySettings` (MTProto) and client-side app toggles. Server mute alone does not equal the app toggle "Contact joined Telegram".
- **Applied server-side:** `InputNotifyUsers`, `InputNotifyChats`, `InputNotifyBroadcasts` → `mute_until = 2038-01-19` (Telegram TL `int` is signed 32-bit; 2100 overflows and is clamped), `show_previews = False`. `silent = True` is **silently rejected on generic peers** (verified twice — reads always return `silent=False`); the channel-specific peer does keep `silent=True`. Muting is achieved through `mute_until`, not `silent`.
- **Blocked:** `setGlobalPrivacySettings(archive_and_mute_new_noncontact_peers=True)` raises `AutoarchiveNotAvailableError` on this account — no server-side auto-archive of unknown senders; compensate by muting manually.
- **Exceptions win:** per-peer `InputNotifyPeer` settings override the global mute. Five bots (`<pve-bot>`, `<ubuntu-bot>`, `<hermes-bot>`, `<opencode-bot>`, `<default-bot>`) are explicitly unmuted (`mute_until=1970`, previews on), and Telegram Android 13.4.6 confirms in-app: Settings > Notifications and Sounds > Private Chats = `Off, 5 exceptions`, with exactly those five listed as `Unmuted`.
- **Android app (13.4.6):** the Notifications and Sounds screen exposes Private Chats / Groups / Channels / Stories / Reactions / Calls, plus Sound / Vibrate / Popup / Priority under "More Options". No literal "Contact joined Telegram" toggle in this version — the equivalent is `Private Chats = Off` with per-chat exceptions. Never use ADB to toggle OS-level "Allow notifications": it would silence the five bots too. Use verified UI bounds from `uiautomator dump` before every tap; wrong coordinates landed on Forwarded Messages and a chat.
- **Telegram Web K:** no Notifications and Sounds section in the settings modal; `Notification.permission` stays `default` (browser notifications never granted) — effectively silent. Do not click the "Enable notifications to stay updated" banner.
- **Journal channel:** `@<journal-channel>` (`<id>`) muted via per-peer `InputNotifyPeer` (`mute=2038`, `silent=True`, previews off); the two "panne en cours" posts were left untouched.
- Verification command: `/tmp/opencode/tg_audit/verify_all.py` (run with `with-env` + the uv-tool Python); it loads config via `tg_proxy.config.load_env()` because `with-env` does not export the variables into the child environment.

## Media

- **`tg user read`** surfaces media as `[Type]` placeholders — for PDF/photo **ingestion**, use **`tg-proxy do chat-download '{"chat":"@<default-bot>","message_ids":[<id>],"out":"/tmp/tg-downloads"}'`** (works without bot token in env). Bot API path: **`tg-proxy do updates '{"bot":"@<default-bot>"}'`** when the Default bot token is loaded.

## Lebara eSIM (2026-05-25)

- Android generic **« Checking SIM information… » → An error occurred. Please try again. »** during QR scan is often **network/provisioning** (SM-DP+ `<sm-dp+-host>`), not a bad PDF — **disable VPN** first if status bar shows VPN key.
- Lebara PDF ships **LPA string** (`LPA:1$<SM-DP+>$<activation>`) — prefer **manual entry** (*Enter code instead*) over re-scanning QR after repeated failures (codes may be partially consumed).
- Two orders = two distinct activation codes; do not mix profiles. Check **Settings → SIM manager** for a ghost/pending Lebara eSIM before re-adding.

## What’s up — implementation gate

- End the Telegram slice with **concrete** options and **pistes**; **never** apply fixes, file moves, TickTick/mail writes, or mutating infra actions **without** KπX **explicit** approval after the briefing.
