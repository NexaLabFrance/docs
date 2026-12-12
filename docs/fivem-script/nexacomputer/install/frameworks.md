---
title: "Frameworks and identity"
---
# Frameworks and identity

Choose one adapter in `config/server.lua`. The shipped value is `esx`.

| `Config.Framework` | Required framework resource | Identity/roles |
| --- | --- | --- |
| `esx` | `es_extended` | Full xPlayer identifier, including a multicharacter prefix where applicable; uses the framework job and grade. |
| `qbcore` | `qb-core` | Player `citizenid` and active job/grade from QBCore. |
| `qbox` | `qbx_core` | Uses the native Qbox player export, even if a QBCore compatibility bridge is installed. Supports the active and secondary jobs exposed by Qbox; a secondary job does not count as on duty. |
| `standalone` | None | Uses the FiveM license identifier; framework job rules are not available. Use a public or dedicated ACE gate as appropriate. |

Every adapter still requires OneSync, oxmysql and ox_target for the core resource. Optional personal inventory modules require a provider and item definitions separately; choosing a framework does not select or qualify an inventory automatically.

The framework and character ID together tie a character to a Nexa profile. Changing adapters can change that mapping. Do not copy IDs across organizations or assume profiles will merge. Use a paired backup and an authorized mapping after verifying it on staging. Administrative ACEs, jobs, a document grant and a recorded organizational role are different authorities.

These adapters exist in the source; historical contract checks and the isolated 3.3.0 build do not establish all FiveM combinations. Check character switching, logout, grade changes, an authorized station and a refused station on your own staging setup.
