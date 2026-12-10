---
title: Workstations
description: Place computers and configure their targets, access rules, and app catalogue.
sidebar_position: 1
---

Add one entry per computer to `Config.Stations` in `config/stations.lua`. Use a stable ID of 3 to 32 characters starting with a lowercase letter, followed by lowercase letters, digits, or underscores. Apps, shortcuts, and saved overrides can refer to this ID.

## Public reception desk

```lua
-- Entrée à ajouter dans Config.Stations.
mairie_accueil = {
    label = 'Accueil de la mairie',
    enabled = true,
    coords = vector3(215.76, -810.12, 30.73),
    heading = 90.0,
    target = { type = 'zone', radius = 0.8 },
    bucket = 0,
    openDistance = 2.0,
    useDistance = 3.0,
    exclusive = false,
    access = { type = 'public' },
    apps = { 'browser', 'mail', 'documents', 'directory' },
    browserProfile = 'public'
},
```

| Field | Shipped example | Purpose |
| --- | --- | --- |
| Station ID and `label` | `mairie_accueil`, Accueil de la mairie | Stable reference and in-game label. |
| `enabled` | `true` | Set to `false` to take the station offline. |
| `coords` and `heading` | `vector3(215.76, -810.12, 30.73)`, `90.0` | Position in world space and object rotation in degrees. |
| `target` | `{ type = 'zone', radius = 0.8 }` | Interaction type and its options. |
| `bucket` | `0` | OneSync routing bucket. A player must be in the same instance. |
| `openDistance` / `useDistance` | `2.0` / `3.0` metres | Distance to open and to keep using the station. Opening distance must be positive. Use distance must be at least that large and at most 30 metres. |
| `exclusive` | `false` | Set to `true` for one active session at a time. |
| `access` | `{ type = 'public' }` | Controls workstation access. See [access rules](./frameworks.md#regles-dacces). |
| `apps` | `browser`, `mail`, `documents`, `directory` | List of base and SDK app IDs allowed on the station. |
| `appAccess` | Unset | Map of extra rules by application ID. |
| `managedApps` | Unset | Map of booleans to allow or hide individual managed apps. Publication and access rules still apply. |
| `browserProfile` | `public` | Name from [`Config.Browser.Profiles`](./navigation.md). |

## Target types

- `zone` attaches a spherical interaction area to an existing location. Set `radius` in metres from above 0 to 10.
- `local` creates a client-side object. The shipped laptop uses `model = 'prop_laptop_01a'` and `offsetZ = -0.75`.
- `network` creates a server-side object in the configured bucket. Set a GTA model and, if needed, a vertical `offsetZ` in metres. The server checks distance to the spawned object.

Use your server's coordinate tool to get X, Y, Z and heading. In a development resource, `GetEntityCoords(PlayerPedId())` and `GetEntityHeading(PlayerPedId())` return them on the client. Restart Nexa after editing, then test reach, object height, and rotation in game.

## Adapt the station

| Use case | Suggested settings |
| --- | --- |
| Public counter | Keep `access = { type = 'public' }`. |
| Town hall staff | Use `access = { type = 'job', name = 'mairie' }` and `browserProfile = 'equipe'`. |
| Management office | Add `minGrade = 3` and set `exclusive = true`. |
| Laptop | Use `target = { type = 'local', model = 'prop_laptop_01a', offsetZ = -0.75 }`. |
| Information kiosk | Keep `apps = { 'browser', 'directory' }` and allow `infos_pratiques` with `managedApps` if published. System apps have separate rules. |

The shipped `mairie_equipe` is public. Update its access rule for a staff-only station and check the effective values in **Administration**. [Saved overrides](../administration/gestion.md#priorite-des-reglages) may take precedence.
