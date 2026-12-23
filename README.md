# 📰 Telegram Daily News Bot

![Internship](https://img.shields.io/badge/IBM_PBEL-GenAI_Internship-054ADA?style=flat-square)
![Status](https://img.shields.io/badge/Automation-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Deployment](https://img.shields.io/badge/Web_Server-Not_Deployed-lightgrey?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)

Automated multi-user Telegram news bot built during the **IBM PBEL Generative AI Internship**, powered by public RSS feeds, Google Sheets, and GitHub Actions.

## Features
- Fetches fresh headlines from trusted RSS feeds (Hindustan Times, NDTV, BBC, Reuters, TechCrunch, ESPN, and more) — no third-party news API required.
- Stores subscriber Chat IDs in a Google Sheet via a lightweight Flask webhook (`webhook_app.py`).
- Sends a formatted daily digest every day at **8:00 AM IST** (`30 2 * * *` UTC) via GitHub Actions (`.github/workflows/daily-news.yml`).
- Supports manual runs with `workflow_dispatch`.

## Files
- `daily_news_bot.py` — Fetches RSS headlines and sends digests to all subscribers.
- `webhook_app.py` — Flask webhook listener that registers `/start` users into Google Sheets.
- `.github/workflows/daily-news.yml` — Scheduled daily runner.
- `requirements.txt` — Python dependencies.

## Required Environment Variables / GitHub Secrets
- `TELEGRAM_BOT_TOKEN` — Bot token from `@BotFather`.
- `GOOGLE_CREDENTIALS_JSON` — Google service account JSON (single-line string).
- `SHEET_NAME` — Name of the subscriber Google Sheet.

## Run Locally
```bash
pip install -r requirements.txt
python daily_news_bot.py
```

## Deployment Status
**Not deployed as a web server** (runs automatically on a schedule via GitHub Actions; `webhook_app.py` can be hosted separately for subscriber onboarding).
