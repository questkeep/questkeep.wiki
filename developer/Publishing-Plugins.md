# Publishing plugins

Questkeep has no plugin gallery yet: plugins are shared as files. This page covers packaging,
versions and what users should know.

## Packaging

A plugin is shared as a **`.zip`** of its folder. Users install it with **Settings → Plugins →
Install from file…**.

- `plugin.json` must be at the top of the zip, **or** inside a single folder at the top
  (`my-plugin-1.2.0.zip/my-plugin/plugin.json`). Both work; GitHub's "Download ZIP" of a
  repository has the second shape.
- Include only what the plugin needs at run time:

  | Kind | Ship | Leave out |
  |---|---|---|
  | Theme | `plugin.json`, the CSS, its fonts and images | |
  | Extension | `plugin.json`, the JavaScript and CSS, assets | `questkeep-plugin.d.ts`, sources before a build step |
  | Store | `plugin.json`, `provider.wasm` | `src/`, `Cargo.toml`, `Cargo.lock`, `target/` |

  When installing from a folder, Questkeep already skips `target/`, `node_modules/` and folders
  starting with a dot.
- At most 20,000 files and 512 MiB.

A small script keeps this repeatable. PowerShell, for a store:

```powershell
cargo build --release --target wasm32-wasip2
Copy-Item target/wasm32-wasip2/release/my_store.wasm provider.wasm
$version = (Get-Content plugin.json | ConvertFrom-Json).version
Compress-Archive -Force -Path plugin.json, provider.wasm -DestinationPath "my-store-$version.zip"
```

## Versions and updates

- Use [semantic versioning](https://semver.org) for `version`, and raise it with every release.
- Installing a zip with the same `id` **updates** the plugin; the install dialog says "Replaces
  the installed version …".
- What survives an update: the plugin's own data folder (`<data>/plugin-data/<id>/`: a store's
  `/data`, an extension's settings), the user's choice of theme and its parameter values, the
  games a store imported.
- **Never change** the plugin `id`, a theme `id` or a store `id` after release: they connect the
  user's data (games, settings, theme choice) to your plugin.
- Keep stored data readable by newer versions, or migrate it in `configure` / `activate`.
- Set `apiVersion` to `1`. Store plugins: build against the SDK tag of the oldest Questkeep
  version you support.

## A good release

- A **README** with what the plugin does, screenshots, which Questkeep version it needs, and for
  stores which folders and hosts it asks for and why.
- A **license** (MIT, like Questkeep, is a common choice).
- A **GitHub release** with the zip attached is the easiest way to distribute and to announce
  updates.
- For store plugins, the `description` should name the store or launcher, and `author` who you
  are, since both show in the install dialog.

## What users see when installing

The install dialog shows the plugin's name, version, author and description, what it brings
(stores, an extension, themes), and the permissions of its stores (folders it may read, web hosts
it may contact), together with this note:

> Plugins are third-party code. A store runs sandboxed and can only read the folders and reach
> the web hosts it declares, but the games it reports are started as programs on this computer.
> An extension is JavaScript that runs inside the app with the app's own rights. A theme is CSS
> that restyles the app. Only install plugins you trust.

Respect that trust:

- Ask for as few folders and hosts as possible.
- Extensions: never start games, delete or change games, or send data anywhere without the user
  clearly asking for it. Say in your README what the extension sends where, if anything.
- Don't collect personal data.

## Telling others

Open a discussion or issue in the [Questkeep repository](https://github.com/MaSch0212/questkeep)
to let others know about your plugin.
