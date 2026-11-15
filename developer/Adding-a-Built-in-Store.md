# Adding a built-in store

Most stores can be [store plugins](Tutorial-Store-Plugin). A store belongs **in Questkeep
itself** when it needs something plugins can't do yet:

- **account sign-in** (a login window, tokens in the system keyring, a website session),
- a credentials form (an API key),
- the **Windows registry**, other apps' SQLite databases, AppX packages or other platform APIs,
- it is popular enough that every user should have it without installing anything.

Built-in stores implement the same ideas as plugins, with the richer `LibraryProvider` trait of
`questkeep-store-api`.

## Steps

1. **Create a crate** `crates/stores/<id>` named `questkeep-store-<id>`, depending on
   `questkeep-store-api`. Look at a store of similar shape:

   | Shape | Good example |
   |---|---|
   | Local files only | `prism`, `lutris` |
   | Registry and install folders (Windows) | `ubisoft`, `ea` |
   | Account sign-in with a login window | `gog`, `epic` |
   | Website session | `battlenet` |
   | API key as an alternative | `steam` |

2. **Implement `LibraryProvider`**: id, name, an `icon.svg` next to `src/`, `scan_installed`,
   and what else the store supports (`scan_owned`, `install_action`, `uninstall_action`,
   `metadata`, `cover_candidates`, `scan_categories`, `launcher`, `launcher_process`, …).
3. **Accounts** (optional): an `AccountSession` from the injected `TokenStore`, and a
   `LoginWindow` describing the login page, which navigation carries the code and what to
   capture. The shell draws the window without knowing the store. Signed out, `scan_owned`
   returns `NotConfigured`, so syncs fall back to installed games.
4. **Settings** (optional): `settings()` with options (switches) and/or `credentials` (a form whose
   secret fields go to the keyring).
5. **Register it** in `questkeep_stores::builtin` (`crates/questkeep-stores`).
6. **Tests with fixtures:** real files from the launcher, personal data removed, in `fixtures/`
   next to `src/`. Parse them in unit tests.
7. Add the logo where stores are listed if needed, a changeset, and the store to the
   [Stores](Stores) page of this wiki.

No core, shell, UI or database changes are needed: everything store-specific stays in its crate.

## Rules that apply to every store

- Install and uninstall are always handed to the store's client; Questkeep never deletes game
  files.
- Read other apps' files read-only, and tolerate missing or half-written files.
- Never log tokens or personal data; `UreqHttp` redacts request secrets from errors.
- Keep the store's game ids stable forever: they connect the user's playtime and categories to
  the games.
- Logic derived from Playnite is re-implemented and marked as such (see `AGENTS.md`).
