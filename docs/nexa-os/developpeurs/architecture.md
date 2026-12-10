---
title: Architecture and protocol
description: Understand how the FiveM client, desktop NUI, server, and database communicate.
sidebar_position: 1
---

Start with [Nexa Studio](../studio/premiere-application.md) or [a declarative app](../configuration/applications.md) for a page or form. Use the [SDK](./sdk.md) if you need your own interface or a server action.

| Directory | Responsibility |
| --- | --- |
| `client/` | `ox_target` interactions, focus, and communication with the UI and server. |
| `server/` | Sessions, roleplay adapters, permissions, business rules, and SQL. |
| `config/` | Server-specific stations, permissions, and content. |
| `shared/` | `protocol.lua` defines prefix `rp_computer:`, RPC version 1, and schema 14. |
| `sql/` | Database creation and migrations. |
| `web/dist/` | Compiled in-game interface. The distribution includes the compiled assets. |
| `docs/` and `examples/` | Technical notes, FiveM validation checklist, and configuration examples. |

## From interaction to database

Selecting a workstation makes the Lua client request a session. The server verifies the station, position, bucket, identity, and permissions before loading the profile. The client then displays the NUI, FiveM's in-game web interface.

```text
Player → ox_target → Lua client → Lua server → SQL database
NUI ↔ Lua client ↔ Lua server ↔ SQL database
```

A remote procedure call (RPC) is a structured request and response. The internal NUI `rpc` callback forwards the request with its version and session. The server validates fields and rights. Responses from an old session are discarded.

```json
{
  "v": 1,
  "requestId": "exemple-1",
  "sessionId": "identifiant-de-session",
  "method": "browser.navigate",
  "payload": { "address": "rp://mairie" }
}
```

Responses contain `requestId` and either `ok` with `data` or an error `code` with optional `details`. Paginated responses can include `items` and `nextCursor`. Use these names when reading the implementation or debugging.

| Internal API | Purpose |
| --- | --- |
| `rp_computer:open` and `rp_computer:openResult` | Correlate a workstation request with its result. |
| `rp_computer:rpc` and `rp_computer:result` | Transport requests within a session. |
| `rp_computer:release` and `rp_computer:closed` | Release and close a session. |
| `preferences.save`, `browser.navigate`, `documents.save` | Desktop methods. A document save requires the base revision. |
| `apps.open`, `apps.invoke`, `apps.close` | Internal SDK app instance management. |

Use the documented SDK exports to integrate a third-party FiveM resource.
