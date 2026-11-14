# plugin.json reference

Every plugin has a `plugin.json` at the top of its folder (or zip). It is JSON (a UTF-8 byte
order mark is fine). Unknown fields are kept and ignored.

```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "version": "1.2.0",
  "description": "What it does, in one sentence.",
  "author": "Your name",
  "apiVersion": 1,

  "providers": [{ "wasm": "provider.wasm" }],
  "permissions": {
    "read": [{ "path": "%LOCALAPPDATA%/MyStore", "as": "/store" }],
    "http": ["api.example.com", "*.example-cdn.com"]
  },

  "extension": {
    "main": "main.js",
    "styles": ["style.css"],
    "settings": [{ "key": "greet", "label": "Say hello", "type": "toggle", "default": true }]
  },

  "themes": [
    {
      "id": "my-plugin-dusk",
      "name": "Dusk",
      "css": "dusk.css",
      "params": [
        { "key": "accent", "label": "Accent color", "type": "color",
          "default": { "light": "#0f6f96", "dark": "#6cc5e8" } }
      ]
    }
  ]
}
```

## Top level

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | 2 to 64 characters: lowercase letters, digits and `-`. Unique among installed plugins. Installing a plugin with the same id again updates it. |
| `name` | yes | Shown in Settings → Plugins and in the install dialog. |
| `version` | yes | Any text; [semantic versioning](https://semver.org) recommended. Shown to users ("Replaces the installed version 1.1.0"). |
| `description` | no | One sentence, shown in the install dialog and the plugin's row. |
| `author` | no | Shown in the plugin's row and on the cards of its themes. |
| `apiVersion` | yes | `1`. A plugin made for a newer API version than the app supports is refused with a message. |
| `providers` | no | The plugin's stores. See [stores](#stores). |
| `permissions` | no | What the stores may reach. See [permissions](#permissions). |
| `extension` | no | JavaScript for the app window. See [extension](#extension). |
| `themes` | no | Themes. See [themes](#themes). |

All paths in `plugin.json` are relative to the plugin folder, use forward slashes, and must stay
inside the folder (no `..`, no absolute paths, no drive letters).

## Stores

```json
"providers": [{ "wasm": "provider.wasm" }]
```

| Field | Meaning |
|---|---|
| `wasm` | A WebAssembly component built with `questkeep-plugin-sdk` for `wasm32-wasip2`. Installing fails with "build it first" when the file is missing. |

Each component is one store. The store's id (`Provider::id`) must be the plugin's id or start
with it and `-`, and must not be taken by another store. See the
[Store plugin API reference](Store-Plugin-API-Reference).

## Permissions

Only stores use permissions; extensions and themes are not limited by them.

```json
"permissions": {
  "read": [
    { "path": "%LOCALAPPDATA%/MyStore", "as": "/store" },
    { "path": "~/.config/mystore", "as": "/store-linux" }
  ],
  "http": ["api.example.com", "*.example-cdn.com", "http://localhost"]
}
```

### `read`

Folders the stores may read, mounted read-only in the sandbox.

| Field | Meaning |
|---|---|
| `path` | A folder on the PC. `%NAME%` is replaced by the environment variable `NAME` (`%%` is a literal `%`); a leading `~` is the home folder. |
| `as` | Where the store sees it: an absolute path such as `/store`. Not `/plugin`, `/data` or below them; each entry needs its own. |

A folder that does not exist, or that uses a variable that is not set, is not mounted. Use that
to declare a folder per system and check in the store which one exists.

Besides these, every store sees `/plugin` (the installed plugin, read-only) and `/data` (its own
folder `<data>/plugin-data/<id>/`, read-write).

### `http`

Hosts the stores may send requests to through the SDK's `http` module.

| Entry | Allows |
|---|---|
| `api.example.com` | https to exactly that host |
| `*.example.com` | https to every subdomain of `example.com` |
| `http://localhost` | plain http (and https) to that host |

Redirects are not followed. Answers can be up to 16 MB; requests time out after 20 seconds.

## Extension

```json
"extension": {
  "main": "main.js",
  "styles": ["style.css"],
  "settings": [ … ]
}
```

| Field | Meaning |
|---|---|
| `main` | The ES module Questkeep imports into its window. It exports `activate(api)`. |
| `styles` | Optional. Style sheets loaded with the extension and removed with it. |
| `settings` | Optional. Settings the app draws in Settings, in a section named after the plugin. |

### Declared settings

| Field | Meaning |
|---|---|
| `key` | The key for `api.settings.get(key)`. Unique within the plugin. |
| `label` | The control's label. |
| `hint` | Optional. A line of help under it. |
| `type` | `toggle`, `text`, `number`, `select` or `color`. |
| `default` | Optional. Used until the user changes the value. |
| `min`, `max`, `step` | `number` only. |
| `options` | `select` only: `[{ "value": "…", "label": "…" }]`. |

| `type` | Control | Value |
|---|---|---|
| `toggle` | Checkbox | `true` / `false` |
| `text` | Text field | string |
| `number` | Number field | number |
| `select` | Dropdown | one of the option values |
| `color` | Color picker and hex field | `#rrggbb` |

Entries without a key, label or known type are left out, as are repeated keys and selects
without options. A default that doesn't fit the type falls back to the type's own default.

See the [Extension API reference](Extension-API-Reference).

## Themes

```json
"themes": [
  {
    "id": "my-plugin-dusk",
    "name": "Dusk",
    "description": "Optional.",
    "css": "dusk.css",
    "params": [ … ],
    "preview": { "light": ["#bg", "#surface", "#text", "#accent"], "dark": [ … ] }
  }
]
```

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | The value of `data-theme`: 2 to 64 lowercase letters, digits and dashes. The plugin's id or starting with it and `-`; not the id of a built-in theme, not starting with `user-`. |
| `name` | yes | Shown in the theme picker, as written. |
| `description` | no | A line under the name. |
| `css` | yes | The theme's CSS file, at most 1 MiB. |
| `params` | no | Options for the user. See [parameters](Theme-Reference#parameters). |
| `preview` | no | Four hex colors per mode for the picker's swatches: background, surface, text, accent. Computed from the CSS when missing. |

A theme entry that is invalid is skipped and reported in the plugin's row; the plugin's other
themes still load. See the [Theme reference](Theme-Reference).

## Checking a manifest

Questkeep checks `plugin.json` when installing and reloading and says exactly what is wrong, for
example:

- "plugin.json is not valid: expected `,` or `}` at line 7 column 3."
- "The plugin's store file "provider.wasm" is missing. If this is a plugin's source folder,
  build it first."
- "Two folder permissions use the same name "/store"."
- "The web permission "https://api.example.com/v1" is not valid: use a host name such as
  api.example.com or *.example.com."
