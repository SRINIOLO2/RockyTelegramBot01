# AGENTS.md — RockyTelegramBot01

`RockyTelegramBot01` is a Node.js (`>= 18`) + TypeScript (`^5.5.2`) Telegraf & Express bot integrating Telegram chats with Spotify playback and OAuth callbacks.

## Architectural Invariants
1. **Strict Allowlist Middleware:** Only `USER_1_ID` and `USER_2_ID` (from env) may interact with bot commands/inline queries (`src/index.ts`); `share_show_<senderId>` callbacks verify an allowlisted sender.
2. **Fail-Fast Token Check:** Process exits immediately if `TELEGRAM_BOT_TOKEN` is unset.
3. **OAuth State Binding & Atomic Token DB:** Bind Telegram `userId` to Spotify OAuth `state` on `/callback` and persist tokens atomically in `data/tokens.json` (mounted persistently via DockHand).
4. **Never Commit Secrets:** Keep `.env` and `data/tokens.json` untracked.

## Where to Look
- `docs/TECH_INDEX.md` — Env vars, ports (`3000`), scripts (`npm run build`), and failure modes.
- `docs/ROADMAP.md` — Planned `compose.yaml` hygiene (`dns:` removal, `user: "568:568"`) and enhancements.

## Verification Gate
```bash
npm run build
```
