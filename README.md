<p align="center"><img src="docs/assets/banner.png" alt="RView, the RMLX multiplexer service" width="960"></p>

Installs and runs [RMLX](https://github.com/SilentDemonSD/RMLX), the Telegram mirror and leech bot. One bot on your PC, or
many on a server, with no Docker, Python or database server.

## Install a bot

You need four values:

| | Where to get it |
|:--|:--|
| `BOT_TOKEN` | send `/newbot` to [@BotFather](https://t.me/BotFather) |
| `OWNER_ID` | your own Telegram id, from [@userinfobot](https://t.me/userinfobot) |
| `TELEGRAM_API`, `TELEGRAM_HASH` | [my.telegram.org](https://my.telegram.org), under *API development tools* |

**Windows 10 and 11:** open [RMLX-Setup.exe](https://rmlx.mysterysd.in/RMLX-Setup.exe), or run this in PowerShell:

```powershell
irm https://rmlx.mysterysd.in/install.ps1 | iex
```

**Linux**, 64-bit Intel or AMD with systemd:

```bash
curl -fsSL https://rmlx.mysterysd.in/install.sh | bash
```

Then send `/start` to your bot. You don't need administrator rights.

> [!NOTE]
> RView also starts on a Mac, but there is no RMLX build for macOS or ARM yet.

## The Windows app

Set up a bot, choose its helper programs, read the live log, and start, stop, update or remove it. The bot keeps running when
you close the window.

![Setting up a bot, with example values](docs/assets/app-setup.png)

## RView, for many bots

A full screen in the terminal, made for servers. Each bot has its own folder, settings and service.

```bash
curl -fsSL https://rmlx.mysterysd.in/install-rview.sh | bash
```

```powershell
irm https://rmlx.mysterysd.in/install-rview.ps1 | iex
```

![RView's dashboard, with example bots](docs/assets/rview.png)

`rmlx-view` opens it, and `rmlx-view quick` asks only the four questions.

- **Many bots together:** start, stop, restart or update several at once, and copy settings to a new bot.
- **The whole server:** processor, memory, disk, network, and what each bot uses.
- **Helper programs once:** FFmpeg, yt-dlp, rclone, qBittorrent and others are downloaded once and shared, each with a switch.
- **Nothing unsigned:** only RMLX releases with a valid signature are installed, and an update that fails is undone.
- **WZML-X too:** it can run the older Python bot, which needs Docker and MongoDB.

<details>
<summary><b>Keys</b></summary>

| Key | What it does |
|---|---|
| `1` to `6` | Dashboard, Deploy, Bots, Logs, Server, Settings |
| `ctrl+k`, `?` | Find a bot, a screen or an action, list every key |
| `d` | Deploy a bot, from the dashboard or the list |
| `enter`, `esc` | Open or confirm, go back or cancel an install |
| `s` `x` `r` `u` | Start, stop, restart, update the chosen or marked bots |
| `space`, `a` | Mark a bot, mark all or none |
| `/`, `o` | In the list: find by name, change the order |
| `←` `→` | Next tab of a bot, next bot in the logs |
| `b` `c` `d` | In a bot's Actions: start by itself, copy to a new bot, delete |
| `ctrl+r`, `ctrl+s` | In a bot's Settings: show or hide secrets, save and restart |
| `ctrl+d`, `ctrl+l`, `ctrl+o`, `ctrl+t` | In Deploy: deploy, copy a bot's settings, more settings, start by itself |
| `space` | In Deploy: turn a yes or no |
| `w`, `f`, `/` | In the logs: several side by side, follow the end, filter |
| `q`, `ctrl+c` | Quit |

</details>

<details>
<summary><b>Helper programs</b></summary>

- What is missing is downloaded once into one folder that all your bots share, with progress for each program.
- Every program has a switch, for a new bot and later. Off means off for that bot only.
- qBittorrent and HatchZip are there for both systems. SABnzbd is for Windows; on Debian and Ubuntu RView shows the command.
- JDownloader brings its own Java. Its first start takes 2 to 3 minutes.
- Without MEGA, RView gets the smaller bot; switch it on again and it gets the full one.

</details>

<details>
<summary><b>What is checked before anything runs</b></summary>

- The install scripts compare every download with the release's `checksums.txt` and stop if they differ.
- An RMLX release is used only with a valid signature from its key. No switch skips this.
- An update that doesn't start is undone, with its data. An older release is refused.
- Your token and hashes stay in a file only your account can read, never on a command line or in a log.

</details>

<details>
<summary><b>Where things are</b></summary>

| | Linux and macOS | Windows |
|---|---|---|
| RMLX bots | `~/.rmlx`, or `/var/lib/rmlx` as root on Linux | `%USERPROFILE%\.rmlx` |
| WZML-X bots | `~/.rview/deployments` | `%USERPROFILE%\.rview\deployments` |
| RView's settings | `~/.rview/config.json` | `%USERPROFILE%\.rview\config.json` |
| Programs | `~/.local/bin`, or `/usr/local/bin` as root | `%LOCALAPPDATA%\RMLX` and `%LOCALAPPDATA%\RView` |
| Shared helper programs | `~/.local/share/rmlx/tools`, or `/usr/local/lib/rmlx/tools` as root, on Linux | `%LOCALAPPDATA%\RMLX\tools` |

</details>

## Help

Questions and faults: [RMLX issues](https://github.com/SilentDemonSD/RMLX/issues).

## Licence

Free to use. All rights reserved. The open-source parts inside keep their own licences, listed in `THIRD-PARTY.txt` of each
[release](https://github.com/SilentDemonSD/RView/releases/latest).
