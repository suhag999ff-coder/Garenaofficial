# Garena Official Tools

Owner-authenticated Flask dashboard for the existing Garena tools project.

## Security configuration

All dashboard actions are protected server-side. `/api/execute` rejects requests without an authenticated owner session. Configure these environment variables before deployment:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Long, random Flask session-signing key (required) |
| `OWNER_PASSWORD` | Owner login password (required) |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token (optional) |
| `TELEGRAM_GROUP_ID` | Telegram group ID (optional) |
| `TELEGRAM_ADMIN_CHAT_ID` | Telegram admin chat ID (optional) |
| `COOKIE_SECURE` | `true` for HTTPS deployments; `false` for local HTTP |

For local development, copy `.env.example` to `.env`, then set `OWNER_PASSWORD` and a unique `SECRET_KEY`. `.env` is ignored by Git and must never be uploaded to a public repository.

For Vercel, add the same values under **Project → Settings → Environment Variables**, then redeploy. Set `COOKIE_SECURE=true` on HTTPS deployments.

## Run locally

```bash
pip install -r requirements.txt
cp .env.example .env
python app.py
```

Open `http://localhost:5000`.

## Important token privacy note

The existing integration can process account access tokens and account-security actions. Only use it with accounts you own or are explicitly authorized to manage. Keep the deployment private to its intended owner. Telegram notifications may contain sensitive request and response data; use private chats only and do not share bot credentials or chat IDs.
