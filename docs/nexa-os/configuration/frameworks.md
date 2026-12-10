---
title: Frameworks, access, and desktop
description: Connect character profiles, set permissions, and define desktop defaults.
sidebar_position: 2
---

## Choose your framework

Set `Config.Framework` in `config/server.lua` and restart Nexa.

| Value | Framework and profile identity |
| --- | --- |
| `'esx'` (default) | ESX Legacy, `es_extended`; uses the full character identifier, including the character prefix. |
| `'qbcore'` | QBCore, `qb-core`; uses the character's `citizenid`. |
| `'qbox'` | Qbox, `qbx_core`; uses `citizenid` and also reads available secondary jobs. |
| `'standalone'` | Uses the FiveM `license` identifier and player name. Use public or ACE rules for access. |

The profile key combines the framework and character identifier. Plan an identity migration separately if you change frameworks and need characters to retain their data.

## Access rules {/* #regles-dacces */}

```lua
access = { type = 'public' }
access = { type = 'job', name = 'mairie', minGrade = 2 }
access = { type = 'ace', object = 'rpcomputer.admin' }
```

`public` admits any eligible character. `job` checks the framework's technical job name with an inclusive `minGrade` (default `0`). Set `onDuty = true` only if the framework supplies duty status for that job. Secondary Qbox jobs in the grade map do not report duty. `ace` checks the exact FiveM permission in `object`.

Use `access` on a station for the right to open it. Use `Config.AppAccess` for application-wide rules and `station.appAccess` for station-specific application rules.

```lua
Config.AppAccess = {
    mail = { type = 'job', name = 'mairie' }
}
```

For example, add `appAccess = { mail = { type = 'job', name = 'mairie', minGrade = 2 } }` to a station. With the global rule above, only town hall staff at grade 2 or higher can use Mail there. Store installation retains all access checks.

## Set desktop defaults

Edit `Config.Desktop` in `config/server.lua` and restart. Character preferences saved in the database take precedence over `defaults`.

| Field | Default | Purpose |
| --- | --- | --- |
| `name` | `Nexa` | Desktop name. |
| `defaults.theme` | `light` | Set to `dark` for a dark default. |
| `defaults.accent` | `#6d58b5` | UI accent colour. |
| `defaults.scale` | `100` | UI scale as a percentage. |
| `defaults.wallpaper` | `paper` | Built-in wallpaper ID. |
| `defaults.opaque` | `false` | Set to `true` for opaque surfaces. |
| `defaults.pins` | `browser`, `mail`, `documents`, `desktop_settings` | Pinned apps. Pins do not grant access. |
| `lockScreen.enabled` | `true` | Enables the initial and sign-out lock screen. |
| `lockScreen.automaticTyping` | `true` | Enables the automatic typing effect. |
| `lockScreen.showTime`, `showDate` | `true`, `true` | Displays the clock and date. |
| `lockScreen.welcome` | `Bienvenue, {prenom}` | Message template. `{prenom}` inserts the displayed first name. |
| `lockScreen.idleSeconds` | `0` | Auto-lock delay in seconds. Zero disables it. |
| `lockScreen.durations` | `wake=350`, `identify=400`, `typing=650`, `verify=300`, `unlock=500`, `reveal=400` | Animation timings in milliseconds. |

The lock-screen timer and the [server session timeout](./applications.md#limites) are configured separately.
