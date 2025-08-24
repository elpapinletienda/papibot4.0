
# Telegram Userbot Forwarder (Heroku)

Minimal project to forward/copy messages from a source channel to a target channel using your personal Telegram account (Telethon).

## Files
- `main.py` - the userbot
- `requirements.txt` - Python deps
- `Procfile` - Heroku process (worker)
- `.python-version` - Python version for Heroku
- `.gitignore` - ignore junk
- `gen_session.py` - create SESSION_STRING


## Heroku Config Vars
- `API_ID`
- `API_HASH`
- `SESSION_STRING`
- `SOURCE`
- `TARGET`
- optional: `MODE=copy`

