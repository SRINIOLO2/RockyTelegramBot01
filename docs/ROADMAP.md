# Roadmap — RockyTelegramBot01

## Current Baseline (`v1.2.0`)
- Private Telegram + Spotify now-playing share, `/vibes`, inline queries, and `/callback` OAuth persistence.

## Next & Future Ideas `📋 PLANNED`
- **Compose Hygiene Alignment:** Remove hardcoded `dns:` entries and add explicit `user: "568:568"` + `/mnt/FastPool/Apps/RockyTelegramBot/data` mount in `compose.yaml` (matching `SputnikXCore` CI rules) in a dedicated deployment PR.
- **Unit Test Harness:** Add basic mock unit tests for `ALLOWED_USERS` middleware and OAuth `state` verification.
