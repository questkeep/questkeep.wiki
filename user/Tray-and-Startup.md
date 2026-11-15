# Tray and startup

## Keeping Questkeep in the tray

By default, **closing the window keeps Questkeep running in the tray** (the notification area).
In the tray, the window is closed completely, so Questkeep uses very little memory, while it
keeps tracking playtime, syncing stores and making backups.

- **Left-click** the tray icon to open the window again.
- **Right-click** it for the tray menu.
- **Exit** in the tray menu (or **Exit Questkeep** in the Questkeep menu) really quits.

The settings for this are in **Settings → General → Window and tray**:

| Setting | Default |
|---|---|
| Close to the tray instead of quitting | On |
| Minimize to the tray | Off |
| Start Questkeep when I sign in to my computer | Off |
| Start minimized to the tray | On (only when started with your computer) |

## While a game runs

In [Settings → General → When a game starts](Settings-Reference#general), Questkeep can **minimize** or **hide itself to the tray** when a game starts from Questkeep, and **bring itself back** when the game closes. Hiding never quits Questkeep, so playtime is still tracked. Errors that happen meanwhile wait in the [notification bell](Notifications) and show as system notifications.

## The tray menu

![The tray popup on Windows](https://raw.githubusercontent.com/wiki/MaSch0212/questkeep/images/tray-popup.png)

On **Windows**, right-clicking the tray icon opens a popup with:

- **Recently played**: covers of your last played games (up to 8); click one to start it,
- **Favorites**: your favorite games (scroll for more),
- **Launchers**: your installed stores' apps,
- **Update to X.Y.Z** when an update is available, **Open Questkeep** and **Exit**.

It works with the keyboard (arrow keys, Tab, Enter, Esc) and with screen readers.

On **Linux**, a menu offers the same: recently played games, a Favorites submenu, Launchers, Open
Questkeep and Exit.

Only installed games that aren't hidden are listed; apps are marked "(App)". Which game a tray
entry starts follows its default [launch profile](Managing-Games#launch-profiles).

## Starting with your computer

Turn on **Start Questkeep when I sign in to my computer**. Questkeep then starts in the tray
(unless you turn off **Start minimized to the tray**), syncs your stores and is ready when you
are.

## Only one Questkeep at a time

Starting Questkeep while it already runs brings the running one to the front. If you start a
different copy (say, a portable one while the installed one is in the tray), the running copy
stays and tells you so: choose **Exit** in its tray menu first.
