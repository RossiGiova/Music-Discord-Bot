# 🎵 Music Discord Bot

A simple Discord music bot written in Python. It searches songs on YouTube, saves them in a Django-managed database and plays them in your voice channel, with a queue for the songs that come next.

## Requirements

- Python 3.x
- [FFmpeg](https://www.ffmpeg.org) installed on your machine
- The following Python libraries:

```bash
pip install discord django nest-asyncio pytube PyNaCl ffmpeg
```

## Setup

1. **Django secret key** — put your Django secret key in `db/django_key.txt`.
2. **Discord bot token** — put your Discord bot token in `token.txt`.
3. **Database** — create the database with Django:
   ```bash
   python manage.py migrate
   ```
4. **FFmpeg path** — in `music_bot.py`, set the path to your FFmpeg executable (by default `ffmpeg/bin/ffmpeg.exe`).
5. **Run the bot**:
   ```bash
   python music_bot.py
   ```

> ⚠️ Never commit your real token or secret key to the repository.

## Commands

| Command | Description |
|---|---|
| `!play <YouTube link or search text>` | Searches the song, saves it in the database and plays it in the voice channel. If a song is already playing, it is added to the queue |
| `!queue` | Shows the songs waiting in the queue |
| `!join` | The bot joins your voice channel |
| `!leave` | The bot leaves the voice channel |
| `!stop` | Pauses the current song |
| `!resume` | Resumes the paused song |
| `!skip` | Skips to the next song in the queue |
