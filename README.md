# Medical Device Database Uploader

A Python Telegram bot for collecting structured medical-device information and saving it to a local SQLite database.

## Features

- Guided collection of device definitions, types, structure, operation and safety information.
- Collection of advantages, disadvantages, related technologies and device photos.
- Local SQLite storage.

## Getting started

Install Python and the dependencies:

```bash
pip install python-telegram-bot python-dotenv
```

Create a local `.env` file with `token` set to your Telegram bot token. Keep credentials out of Git.

```bash
python Uploader_on_db.py
```

Send `/start` to the bot to begin.

Runtime compatibility has not been verified in this documentation review.
