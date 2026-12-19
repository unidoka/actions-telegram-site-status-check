# GitHub Actions Uptime Monitor

A lightweight, zero-cost website uptime and SSL certificate monitor powered by GitHub Actions and Telegram. No second VPS or paid third-party subscriptions required.

## Features

* **Multi-URL Monitoring:** Check multiple websites and API endpoints in a single workflow run.
* **Keyword Verification:** Ensure the page actually renders expected content (catches `200 OK` blank pages or PHP/Nginx error screens).
* **Anti-Flapping:** Retries failed checks after 20 seconds before sending an alert to prevent false positives.
* **Detailed Failure Reasons:** Reports timeouts, DNS/SSL errors, non-2xx/3xx HTTP status codes, or missing keywords.
* **SSL Expiration Alerts:** Warns when an HTTPS certificate has 7 days or fewer remaining.

## Setup

### 1. Create a Telegram Bot
1. Message [@BotFather](https://t.me) on Telegram, run `/newbot`, and copy your **API Token**.
2. Open a chat with your newly created bot and send `/start`.
3. Get your numeric **Chat ID** via [@userinfobot](https://t.me) or [@getmyid_bot](https://t.me).

### 2. Configure Repository Secrets
Go to your repository **Settings** → **Secrets and variables** → **Actions** → **New repository secret** and add:

| Name | Description |
| :--- | :--- |
| `TG_BOT_TOKEN` | Your Telegram bot token from BotFather |
| `TG_CHAT_ID` | Your Telegram user or group chat ID |

*(Optional)* If you want to hide your monitored URLs from public workflow logs, store your target list in a secret named `MONITOR_TARGETS` and reference `${{ secrets.MONITOR_TARGETS }}` in `.github/workflows/uptime.yml`.

### 3. Add Your Targets
Edit the `TARGETS` block in `.github/workflows/uptime.yml` using the `URL|Expected_Keyword` format (leave the keyword empty after `|` to check HTTP status only):

```yaml
TARGETS: |
  https://example.com|Example Domain
  https://example.com|ok
  https://example.com|
```

### 4. Test the Workflow
Go to the **Actions** tab, select **Website Uptime Monitor**, and click **Run workflow** to verify the setup.

## Notes
* **Schedule Delay:** GitHub Actions `cron` jobs may experience a slight delay (usually 2–5 minutes) during peak load.
* **Inactivity Limit:** GitHub automatically disables scheduled workflows if a repository has no commits for 60 days.
