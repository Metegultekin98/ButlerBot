# Butler Bot

A Discord music bot that answers like a butler. It was my graduation thesis project in 2021, built with Node.js, discord.js 12, DisTube and FFmpeg.

## Run it

You need Node.js 16 or newer and a bot token from the [Discord Developer Portal](https://discord.com/developers/applications).

```sh
npm install
token=YOUR_BOT_TOKEN node bot.js
```

In PowerShell, set the token first with `$env:token = "YOUR_BOT_TOKEN"`, then run `node bot.js`.

discord.js 12 uses version 7 of the Discord API, which Discord has [deprecated](https://docs.discord.com/developers/reference). The bot may need a newer discord.js to run again.

## Commands

| Command | What it does |
| --- | --- |
| `<play song name or link` | Plays a song or adds it to the queue |
| `<queue` | Shows the first ten songs in the queue |
| `<skip`, `<pause`, `<resume`, `<stop` | Control the current song |
| `<volume 50` | Sets the volume in percent |
| `<loop 1` | Repeats the song. `2` repeats the queue and `0` turns it off |
| `<shuffle` | Shuffles the queue |
| `<autoplay` | Turns autoplay on or off |
| `<radio jazzcafe` | Plays a saved station |
| `<radio link URL` | Plays a stream without saving it |
| `<add URL name` | Checks a stream and saves it as a station |

Saved stations are kept in `streamlinks.json`.
