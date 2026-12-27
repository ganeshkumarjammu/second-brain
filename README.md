# Daily Log

An [Obsidian](https://obsidian.md) vault for one thing: **writing down what you did today, and how long it took.**

It has one plugin, **Day Logger**, already in place. It works on a computer and a phone, without internet or an account. Your notes are plain text files that stay with you.

> Want tasks and projects as well? Use the [`daily-log-and-tasks`](https://github.com/ganeshkumarjammu/second-brain/tree/daily-log-and-tasks) version.

## Start in 3 steps

1. **[Download this vault (ZIP)](https://github.com/ganeshkumarjammu/second-brain/archive/refs/heads/daily-log.zip)** and unzip it where you keep your files.
2. In Obsidian: **Open folder as vault** → choose the unzipped folder.
3. When Obsidian asks if you trust the author, choose **Trust author and enable plugins**. If it doesn't ask: Settings → Community plugins → **Turn on community plugins**.

Now press `Ctrl+Alt+L`, type what you just did, and press `Ctrl+Enter`. Today's note is made for you.

## Every day

| I want to… | Computer | Phone |
| --- | --- | --- |
| Write down something I did | `Ctrl+Alt+L`, type, `Ctrl+Enter` | notebook icon |
| Write down a thought or a lesson | notebook icon on the left, pick *Note* | notebook icon |
| Time something | `Ctrl+Alt+F`, then `Enter` | play icon |
| Pause or stop | the bar at the top of the note | the bar at the top |

On a Mac, `Ctrl` is `Cmd` and `Alt` is `Option`.

Your day then looks like this:

```
- 06:30-06:55 · 25m · **Morning walk**
- 09:10 · **Reached office**
- 11:00-11:45 · 45m · **Team meeting**
- 12:10 · 📝 **Note:** ask about the new schedule
```

## What's inside

```
01_Journal/Daily/      One note for each day
08_Meta/Templates/     What a new day's note looks like. Change it as you like
.obsidian/             Settings, the Day Logger plugin and the Soft Paper theme
```

If you change the `## Log` heading in the template, choose the new one in Settings → Day Logger too.

## Good to know

- **Private:** Day Logger never goes online. If you put your vault on GitHub, make that repository private, because it is your diary.
- **On a phone:** copy or sync the whole folder, with the hidden `.obsidian` folder, and turn on community plugins there once.
- **To update the plugin:** copy the new `main.js`, `manifest.json` and `styles.css` into `.obsidian/plugins/day-logger`. Keep `data.json`, which holds your settings.

## License

[MIT No Attribution](LICENSE) for this vault: use it, change it, share it. The Soft Paper theme by Nick Milo is under GPL-3.0.
