# Add Yukti to Daily Log

This page is for you if you use the [`daily-log`](https://github.com/ganeshkumarjammu/second-brain/tree/daily-log) vault and now want **Yukti** too: a list for today, a board, your projects, routines and a focus timer.

It takes about 2 minutes on a computer. Your notes stay as they are, and there's nothing to set up.

## 1. Download

**[Download Yukti (ZIP)](https://github.com/ganeshkumarjammu/second-brain/archive/refs/heads/add-yukti-to-daily-log.zip)** and unzip it. Inside is a folder named `yukti`. Don't rename it.

## 2. Open your plugins folder

In Obsidian: **Settings → Community plugins**. Press the **folder icon** beside *Installed plugins*.

![The folder icon beside Installed plugins](pictures/1-open-plugins-folder.png)

## 3. Copy the folder

Copy the whole `yukti` folder into the folder that opened. If your computer asks, choose **merge** or **replace**.

It should look like this:

```
plugins/
    day-logger/    (already there)
    yukti/         main.js  manifest.json  styles.css  data.json
```

The files must be directly inside `yukti`, not in a second `yukti` folder.

## 4. Turn it on

Back in Obsidian, press the **round arrow** (*Reload plugins*). Yukti appears in the list. Turn it on.

![Reload plugins, then the switch beside Yukti](pictures/2-turn-on-yukti.png)

## 5. Done

Close Settings and click the new **board icon** on the left. Your projects are already there.

![Yukti showing the projects](pictures/3-yukti-is-ready.png)

Your vault is now the same as [`daily-log-and-tasks`](https://github.com/ganeshkumarjammu/second-brain/tree/daily-log-and-tasks), with all your notes still in it. Its page explains how to use Yukti every day.

## On a phone

Do the steps on a computer, then let your sync copy the vault to the phone, with its hidden `.obsidian` folder. On the phone, turn on Yukti in Settings → Community plugins.

## If something is wrong

| Problem | Fix |
| --- | --- |
| Yukti isn't in the list | Look for a second `yukti` folder inside the first, and move the files up. Then press the round arrow, or restart Obsidian |
| Yukti shows no projects | Settings → Yukti → *Projects folder* should be `03_Projects` |
| You use another vault, not Daily Log | Yukti works there too. Set *Projects folder* and *Ignore these folders* in its settings |

**To update Yukti later,** copy only `main.js`, `manifest.json` and `styles.css`. Keep your own `data.json`, which holds your settings.

**To remove it,** turn it off in the same list. Your notes stay.
