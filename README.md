# codex-reset-widget

Data endpoint for an iOS HTTPWidget home-screen widget showing the latest
OpenAI Codex usage-limit reset time (Beijing time).

- `reset.json` — the widget polls the raw file and displays the `display` field.
- Updated by an assistant cron job that checks X (@thsottiaux) every 2 hours
  for new reset announcements.

Raw URL (China): https://gitee.com/qiebei/codex-reset-widget/raw/master/reset.json
Mirror: https://raw.githubusercontent.com/qiebei/codex-reset-widget/main/reset.json
