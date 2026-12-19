# Telegram full-settings audit — 2026-12-19

Scope: read-only inspection + narrowly scoped mutations via `tg-proxy` (MTProto),
`browser-proxy` (Telegram Web K), raw ADB (Telegram Android 13.4.6). No system-level
Android notification toggles were touched. Goal: suppress "contact joined / deleted
Telegram" notifications without silencing the five infra bots.

## What was applied (verified)

| Layer | Setting | Value | Evidence |
|---|---|---|---|
| Server MTProto | `InputNotifyUsers/Chats/Broadcasts` | `mute_until=2038-01-19`, `show_previews=False` | `verify_all.py` |
| Server MTProto | `@<journal-channel>` (`<id>`) | `mute=2038`, `silent=True`, `previews=False` | `verify_all.py` |
| Server MTProto | 5 bots (PVE, Ubuntu, Hermes, OpenCode, Default) | `mute=1970`, `previews=True` (exceptions) | `verify_all.py` |
| Android app | Events > Contact joined Telegram | `checked=false`, persists after `am force-stop` + relaunch | `uiautomator dump` |
| Telegram Web K | `Notification.permission` | `default` (never granted) | `page-evaluate` |

## Blocked / impossible (server-side, confirmed by reply)

- `silent=True` on generic peers is **silently rejected**: every `getNotifySettings`
  re-read returns `silent=False`, even when the request sets it. Only a per-peer
  `InputNotifyPeer` keeps `silent=True` (the channel does). Suppression is achieved
  by `mute_until`, not `silent`.
- `setGlobalPrivacySettings(archive_and_mute_new_noncontact_peers=True)` raises
  `AutoarchiveNotAvailableError`; `archive_mute` stays `False`. No server-side
  auto-archive of unknown senders on this account.
- Telegram Web K settings modal exposes only "General Settings" (Appearance,
  Chat Wallpaper, Power Saving Mode, Transcription, Color theme, Time Format,
  Suggest Stickers by Emoji). No "Notifications and Sounds" section, so the Web
  toggles cannot be set there. The presence of the "Enable notifications to stay
  updated" banner plus `permission=default` means Web is effectively silent.

## What a webhook is and what the sentinel webhook did

A webhook makes Telegram **push** every bot update (commands/messages) to an HTTPS
URL instead of the bot polling `getUpdates`. `@<sentinel-bot>` had an external
webhook `https://<external-host>/hook/<redacted>` plus a Russian spam
description: every update was delivered to that third-party server. Containment:
`webhook-del '{"bot":"@<sentinel-bot>","drop_pending":true}'` removed the route;
`drop_pending:true` discarded updates queued while the webhook was active so no
spoofed command could be replayed after returning to polling. Verified `url=''`,
`pending=0`.

## `/setjoingroups`, `/setinline` and the code default

- `/setjoingroups Disable`: blocks adding the bot to groups — bot stays in private
  chats, reducing group-based spam/abuse.
- `/setinline Disable`: blocks inline queries (`@bot` in any chat) — reduces
  unsolicited inline invocation.
- `tg-proxy do bot-create` (`client.py`, `bot_create`) runs both Disable commands
  automatically for every new bot and reads BotFather's reply at each step. Older
  manually-created bots had no such guarantee: verify them and apply manually.

## Full-settings analysis and sobriety/confidentiality proposals

Current state judged:
- `hide_read_marks=True` — good (read receipts hidden).
- `archive_and_mute_new_noncontact_peers=False` — blocked; compensate by muting
  unknown senders manually.
- All webhooks empty — polling mode, no exfiltration path.
- `show_previews=False` globally — no message snippets in notifications.
- Android Passcode Lock = On — good.

Additional adjustments proposed:
1. Audit active sessions with `account.getAuthorizations` and revoke any unknown
   one (a Microsoft Edge login alert appeared during this session; it was our own
   Telegram Web login but must be confirmed).
2. Keep per-bot exceptions minimal: only the five infra bots should be unmuted.
3. Review Privacy & Security: forward-link rule, phone-number visibility, last
   seen, and "Who can add me to chats" — align with the no-unknown-contacts stance.
4. Keep Power Saving Mode on Android enabled or balanced so the background
   connection stays cheap; avoid heavy polling loops in custom notifiers.
5. Re-check the `<labs-folder>` folder and bot list after any future bot change.

## Regression test

Server side re-run (`verify_all.py`) confirms the mute values above at 14:56Z.
The final "new contact" behavioural test cannot be performed by the agent — it
needs KπX to add a contact and observe that no "joined Telegram" notification
appears while the five bots still notify.
