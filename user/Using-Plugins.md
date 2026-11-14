# Using plugins

> Plugins need **Questkeep 0.6 or newer**.

Plugins add to Questkeep:

| Kind | Adds |
|---|---|
| **Store** | Games from another store or launcher |
| **Extension** | Features: buttons in the title bar, menu entries, pages in the sidebar, settings, dialogs |
| **Theme** | New looks for Settings → Appearance |

One plugin can bring any combination. There is no plugin gallery yet: plugins come as a folder or
a `.zip` file, for example from their author's GitHub page.

## Installing a plugin

1. **Settings → Plugins**.
2. **Install from file…** for a `.zip`, or **Install from folder…** for a folder.
3. The dialog shows what the plugin is: its name, version, author, what it brings, and the
   folders and websites a store may access. Read it, then click **Install**.

![Installing a plugin](https://raw.githubusercontent.com/wiki/MaSch0212/questkeep/images/plugin-install.png)

The plugin starts right away, no restart needed:

- a **store** is synced at once, and appears in Settings → Stores and accounts with its options;
- an **extension** adds its buttons, menu entries and pages, and its settings appear in Settings
  under the plugin's name;
- **themes** appear in Settings → Appearance.

Questkeep copies the plugin into its data folder, so you can delete the downloaded file afterwards.

## Managing plugins

![Settings → Plugins](https://raw.githubusercontent.com/wiki/MaSch0212/questkeep/images/settings-plugins.png)

Each plugin's row shows what it is (Store, Extension, Theme) and its state (**Loaded**,
**Disabled**, **Failed to load** with the reason).

| Button | Does |
|---|---|
| **Details** | Where it was installed from, its stores, and the folders and websites they may access |
| **Disable** / **Enable** | Turns the plugin off and on. Its files and settings are kept. |
| **Reload** | Copies the plugin from where it was installed from again and restarts it |
| **Reload on change** | For plugin authors: reloads whenever the source folder changes |
| **Remove…** | Unloads and deletes the plugin. Optionally also its own data. |

**Updating** a plugin: install the new version the same way. The dialog says which version it
replaces. Settings and data are kept.

**When a plugin goes away** (disabled or removed): games a store plugin imported **stay in your
library** (like the games of any store that isn't available); a theme you had chosen is replaced
by the default theme until the plugin is back.

## Is it safe?

Plugins are written by other people. What each kind can do:

- **Stores** run in a **sandbox**: they can only read the folders and reach the websites they
  declare (shown in the install dialog and under Details), and can't touch anything else on your
  PC. But the games they report are started as programs on your computer, like any game.
- **Extensions** are JavaScript running inside Questkeep **with Questkeep's own rights**: they can
  do anything Questkeep can, including starting and removing games. There is no sandbox.
- **Themes** are only CSS. They can't run code, but they can change how everything looks, including
  hiding parts of the app.

**Only install plugins from people you trust**, as you would with any program.

## Making plugins

Want to make your own? The [Developer Manual](Developer-Manual) has step-by-step tutorials for
themes, extensions and stores.
