# Backups and data

## Automatic backups

Questkeep backs up your library by itself: **once a week** by default, a minute after it starts,
in the background. It keeps the **last 5** backups.

A backup holds:

- the **library** (games, running time and sessions, favorites, categories, notes, views, your edits),
- the **settings**,
- the **downloaded images** (covers, backgrounds, icons).

Not included: API keys and store sign-ins (they are in your system's credential store), store
browser sessions, plugins and their data, your own themes, caches and logs.

**Settings → Backups:**

| Setting | Default |
|---|---|
| Back up the library automatically | On |
| How often | Every time Questkeep starts / Once a day / **Once a week** |
| Backups to keep | 5 |
| Folder | `backups` in the data folder; **Change…** to pick another, e.g. a cloud-synced folder or another drive |

**Back up now** makes one right away. The list below shows the backups in the folder.

If you quit Questkeep while a backup is being written, it asks whether to wait, keep Questkeep
open or quit now (which deletes the unfinished backup).

![Settings → Backups](https://raw.githubusercontent.com/wiki/questkeep/questkeep/images/settings-backups.png)

## Restoring a backup

1. **Settings → Backups**, find the backup, **Restore…**.
2. Confirm with **Restore and restart**.

Questkeep first backs up your current library (so a restore can be undone), then replaces the
library, settings and images with the backup and restarts. Your backup settings stay as they are.
API keys and sign-ins are not touched. A backup from a newer Questkeep version can't be restored
into an older one.

Separately, before an update changes the library's database format, Questkeep saves a copy of the
database next to the backups (`library-<date>-schema<N>.sqlite`, the last 5 kept).

## Moving to a new PC

1. On the old PC: **Back up now**, and copy the newest backup zip to the new PC.
2. On the new PC: install Questkeep, set the backup folder (Settings → Backups → **Change…**) to the
   folder with the zip, and **Restore…** it.
3. Sign in to your stores again and re-enter your API keys (they are not part of backups).
4. Reinstall your plugins.

## The data folder

| System | Folder |
|---|---|
| Windows | `%APPDATA%\questkeep` |
| Linux | `~/.local/share/questkeep` |
| [Portable](Installation#portable-mode) | `data` next to the exe |

**Settings → About** shows it and opens it. Inside:

| Item | What it is |
|---|---|
| `library.sqlite` | The library database |
| `settings.json` | Your settings (no keys or passwords) |
| `images/` | Downloaded covers, backgrounds and icons |
| `backups/` | Automatic backups (unless you chose another folder) |
| `logs/` | Log files, one per day, the last 7 kept |
| `cache/` | Store answers kept between runs; safe to delete |
| `webview/` | The browser sessions of the Steam, Battle.net and EA sign-ins |
| `plugins/` | Installed plugins |
| `plugin-data/` | Plugins' own data and settings |
| `themes/` | Themes you made in the theme editor |
| `window.json` | The window's last position and size |

API keys and store sign-in tokens are kept in the system's credential store (Windows Credential
Manager or the Linux keyring) under `dev.masch0212.questkeep`, never in this folder.
