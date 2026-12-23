# Contributing to deal-tracker

1. Fork the repository and create a short feature branch.
2. Never commit Telegram bot tokens, affiliate IDs, or private chat IDs—use GitHub Actions Secrets or local env vars only.
3. Verify syntax locally with `python3 -m py_compile poll_deals.py deal_drop_post.py run_slot.py`.
4. Test parser/filter changes with `autopost` disabled before opening a PR.
