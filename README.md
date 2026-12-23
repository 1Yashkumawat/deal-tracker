# deal-tracker

Lightweight Python automation that polls `t.me/s/deals` and posts Amazon deals to a Telegram channel using GitHub Actions—zero servers required.

## How It Works

- **Instant alerts:** Deals with **>= 40% discount** are posted immediately.
- **Batched digest:** Remaining deals are batched and posted after **20 minutes** to avoid channel spam.
- **Schedule:** Runs daily from **21:00–01:00 IST** via GitHub Actions.
- **Dry-run safety:** Supports manual workflow runs with `autopost` turned off so you can verify parsing with zero channel posts.

## Project Structure

- `poll_deals.py` — Fetches and filters incoming deal posts
- `deal_drop_post.py` — Formats and sends Telegram messages
- `run_slot.py` — Coordinates polling window and batching
- `.github/` — Scheduled GitHub Actions workflow

## Required GitHub Actions Secrets

Add these under **Settings > Secrets and variables > Actions** (never commit tokens to source files):

| Secret | Required | Purpose |
| :--- | :--- | :--- |
| `DEALWALA_BOT_TOKEN` | Yes | Telegram bot token from `@BotFather` |
| `AMAZON_TAG` | Yes | Affiliate tracking tag |
| `CHANNEL_ID` | Yes | Target Telegram channel ID |
| `STATUS_CHAT_ID` | No | Optional chat ID for run status notifications |

## Manual Dry-Run

1. Open **Actions > deal-tracker > Run workflow**.
2. Set `test_minutes > 0`.
3. Keep **`autopost` OFF** to test cleanly without posting to Telegram.

## Contributing & Security

- Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
- Report token/security concerns privately per [SECURITY.md](SECURITY.md).

## License

MIT License — see [LICENSE](LICENSE).
