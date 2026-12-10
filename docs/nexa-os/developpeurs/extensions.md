---
title: Nexa Developer and extensions
description: Validate built-in extension manifests and configure the local version catalogue.
sidebar_position: 3
---

Open **Nexa Developer** from Start with the administrator ACE. It shows SDK examples, validates declarative module manifests, and can test Fouine providers.

## Declare a module

Edit `Config.Modules` in `config/platform.lua`. The shipped `infos_municipales` module controls the `infos_services` app. Each module points to one existing managed app, and two modules cannot share that target.

| Field | Shipped example and purpose |
| --- | --- |
| `manifestVersion` | `1`, the declarative manifest format. |
| `name`, `description`, `author` | Display text and author. |
| `version`, `minNexa` | `1.0.0` and `1.7.0`, the module version and minimum Nexa version. |
| `app` | `infos_services`, the managed app ID. |
| `dependencies` | `{}`, IDs of modules that must be enabled first. |
| `permissions`, `events` | Both must remain empty for declarative modules. |
| `documentation` | Help text for the administrator. |

Restart Nexa, then enable the module in **Extension Manager**. This persists in SQL. Check that the app is published and that its stations and permissions allow the intended users.

## List a release

In the same file, `Config.Releases` defaults to an empty table. Add entries with `version` and optional `schema` and `notes`.

```lua
Config.Releases = {
    nexa_os = { version = '2.1.1', schema = 14, notes = 'Adds a staging shortcut.' }
}
```

Restart to reload the catalogue. The Update Center compares versions and displays SQL history. Follow the [update guide](../installation/mise-a-jour.md) to apply a release.
