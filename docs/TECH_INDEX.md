# Technical Index — RockyTelegramBot01

## Runtime & Deployment Pins
- **Runtime:** Node.js `>= 18.0.0`, TypeScript `^5.5.2`, Telegraf `^4.16.3`, Express `^4.19.2`.
- **Port & Public Edge:** `${PORT:-3000}` (`https://spotify.deertraps.online/callback` via Cloudflare Tunnel, WAF-protected `/callback` path without Access OTP redirect).
- **Build & Start:** `npm run build` (`tsc`), `npm start` (`node dist/index.js`).

## Required Environment Variables
- `TELEGRAM_BOT_TOKEN` (from `@BotFather`)
- `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `SPOTIFY_REDIRECT_URI` (from Spotify Developer Dashboard)
- `USER_1_ID`, `USER_1_NAME`, `USER_2_ID`, `USER_2_NAME`, `SPOTIFY_PLAYLIST_ID`, `PORT`

## Failure Modes & Recovery
- If Spotify tokens fail to refresh, re-run `/login` in Telegram and check `./data` bind mount permissions.
- Note: Pass `--ignore-scripts` in production Docker builds if `husky` prepare scripts run during `npm install`.
