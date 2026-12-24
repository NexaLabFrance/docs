---
title: "Configure a workstation"
---
# Configure a workstation

Add an independently named entry to `Config.Stations` in `config/stations.lua`. The stock examples are disabled. Keep IDs stable during upgrades, and create stations only for fictional staging users while validating access.

| Field | Role |
| --- | --- |
| Table key | Stable station ID; use a distinct identifier for every workstation. |
| `label`, `enabled` | Display name and activation flag. Disable a station until it has been checked. |
| `coords`, `heading` | Position as a FiveM `vector3`, and heading in degrees. Use coordinates from your staging layout. |
| `target` | Staging examples use a `zone` with radius, or a `local` target with model and vertical offset. |
| `bucket` | Routing bucket; it must match the player's instance. |
| `openDistance`, `useDistance` | Opening range and range while using the workstation. The latter must not be smaller; server validation caps it at 30. |
| `exclusive` | `true` locks use to one open session; `false` allows sharing the physical station without sharing each character's private files. |
| `apps`, `appAccess`, `browserProfile` | App list, additional per-app gates and the selected browser policy. Global rules still apply. |
| `access` | Physical station gate: `public`, `ace` with `object`, or `job` with `name`, optional `minGrade` and `onDuty`. Organizations and documents have separate permissions. |

| Use | Example configuration choice |
| --- | --- |
| Town hall counter | A public zone with a short opening range and a curated app list. |
| RP company desk | Dedicated ACE or a job/grade rule supported by your actual framework, plus company-only app authorizations. |
| Private desk | Use an ACE assigned only to the intended players and consider `exclusive = true`. |
| Shared workstation | Select `exclusive = false` and test that separate profiles still see only their own permitted data. |

Test the server bucket, range, access and allowed apps separately. If no one can open the station, first confirm activation, ox_target and routing bucket. A QuickTest shortcut cannot grant missing station permissions.
