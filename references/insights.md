# k-tg — durable insights

> Update when a **reusable** Telegram / `tg` pattern appears (tokens, BotFather, capture workflow, infra-bot triage).

## Capture bots

- **Default bot (unspecified send):** when KπX says *send/envoi/forward to the bot* without naming one → **`@<default-bot>`** (display **Default**, alias `general`). It replaces the retired `@<default-bot>` and `@<labs-bot>`.
- **Display names (Telegram):** canonical set since 2026-12-19 — **Default, Android, Medias, PVE, PVE Debian, Fluid, Ubuntu, OpenCode, Hermes Ubuntu**. All use `k_*_bot` handles; `<operator>_*` is only a fallback if a `k_*` handle is already taken.
- **Vault:** store API tokens as **`TELEGRAM_DEFAULT_TOKEN`**, **`TELEGRAM_ANDROID_TOKEN`**, **`TELEGRAM_MEDIAS_TOKEN`**, **`TELEGRAM_PVE_TOKEN`**, **`TELEGRAM_PVE_DEBIAN_TOKEN`**, **`TELEGRAM_FLUID_TOKEN`** (legacy `TELEGRAM_DOCKERHOST_TOKEN` still read by Docker Host scripts, now mapped to the Default bot).
- **First DM:** use `@username` with `tg user send` (numeric bot id may not resolve until entity cache warms).
- **Token display:** BotFather messages may be **truncated** in `tg user read` output — use BotFather **`/token`** or the Telegram client to copy the **full** secret into Vaultwarden.

## Infra bots

- **`tg send` (SENSY / bot→user pushes) in Agent shells:** run `set -a; source "$HOME/.agents/skills/k-ubuntu/scripts/backup_restore/.env"; set +a; tg send --bot ubuntu --plain "…"` so **tokens** `CHAT_ID` come from the Phoenix backup notifier config.
- **`tg bots`** only lists bots with **`TELEGRAM_*_TOKEN`** present in the **current** environment; ensure tokens are loaded (via `.kshrc` or env source) so all aliases appear.
- Homelab MCP bridge bots **`@<tick-bot>`**, **`@<whats-bot>`**, **`@<linkedin-bot>`**, **`@<mail-bot>`** were retired on 2026-12-19; their notification role is now covered by **`@<default-bot>`** (see **`## Bot inventory`** in `SKILL.md`).
- **OpenClaw Telegram** (2026-05-27): dedicated bot **`@<retired-bot>`** (id **<id>**). Gateway token = **`TELEGRAM_BOT_TOKEN`** in `$HOME/.config/openclaw/gateway.env`. Use **`dmPolicy: allowlist`** + **`allowFrom: [<id>]`** — no pairing. Place the bot in the Telegram **folder** **<labs-folder>** (filter id **11**) and **pin** the DM (not a new Telegram group). **`@<ubuntu-bot>`** = infra-only (`bot.py`).
- **Openclaw Ubuntu** was retired — remove **`TELEGRAM_OPENCLAW_UBUNTU_TOKEN`** from any secret shell if it is still exported.

## Media

- **`tg user read`** surfaces media as `[Type]` placeholders — for PDF/photo **ingestion**, use **`tg-proxy do chat-download '{"chat":"@<default-bot>","message_ids":[<id>],"out":"/tmp/tg-downloads"}'`** (works without bot token in env). Bot API path: **`tg-proxy do updates '{"bot":"@<default-bot>"}'`** when the Default bot token is loaded.

## Lebara eSIM (2026-05-25)

- Android generic **« Checking SIM information… » → An error occurred. Please try again. »** during QR scan is often **network/provisioning** (SM-DP+ `<sm-dp+-host>`), not a bad PDF — **disable VPN** first if status bar shows VPN key.
- Lebara PDF ships **LPA string** (`LPA:1$<SM-DP+>$<activation>`) — prefer **manual entry** (*Enter code instead*) over re-scanning QR after repeated failures (codes may be partially consumed).
- Two orders = two distinct activation codes; do not mix profiles. Check **Settings → SIM manager** for a ghost/pending Lebara eSIM before re-adding.

## What’s up — implementation gate

- End the Telegram slice with **concrete** options and **pistes**; **never** apply fixes, file moves, TickTick/mail writes, or mutating infra actions **without** KπX **explicit** approval after the briefing.
