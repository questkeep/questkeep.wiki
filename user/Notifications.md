# Notifications

Questkeep does a lot while its window is closed or a game is running: syncing, running scripts,
closing launchers. When something goes wrong there, you'd never see a short pop-up. So problems
are collected in the **notification bell**, at the top right of the title bar.

<!-- SCREENSHOT: images/notification-bell.png — the title bar's bell with an unread badge and its open popover showing an error with an "Open log" button and a warning -->
![The notification bell](https://raw.githubusercontent.com/wiki/MaSch0212/questkeep/images/notification-bell.png)

## The bell

- A **badge** counts the notifications you haven't seen yet. It is colored when one of them is an
  error.
- Click the bell, press **Ctrl+Shift+N**, or choose **Show notifications** in the command bar to
  open the list. Opening it marks the entries as read.
- The newest entry is on top. Each one shows its time, its message and where it came from
  (Launch, Scripts, Launchers, Sync or App).
- **Dismiss** (the small button on an entry) removes one entry; **Clear all** empties the list.

## What goes in

Errors and warnings: a game that couldn't start, a script that failed or whose runtime is
missing, a store launcher that couldn't be closed, a sync that failed. Messages that only report
success ("Synced 12 games") are shown briefly and don't enter the list.

Entries you can act on have a button:

| Button | Opens |
|---|---|
| **Open log** | The log of a failed [script](Game-Scripts#when-a-script-fails) |
| **Edit script** | The script, to fix it |
| **Store settings** | The store's row in Settings → Stores and accounts |
| **Open file** | A file the message is about |

The last **100** entries are kept, also when you quit Questkeep.

## System notifications

When Questkeep's window is **minimized or hidden in the tray**, errors and warnings also appear as
notifications of your system (a Windows toast, a Linux notification). Clicking one opens Questkeep
with the bell open.

Turn this off in **Settings → General → Notifications → Show system notifications while Questkeep
is in the background**. It is on by default. The entries stay in the bell either way.

Questkeep does nothing special for fullscreen games: whether Windows shows a toast over a game is
up to Windows (Focus Assist).
