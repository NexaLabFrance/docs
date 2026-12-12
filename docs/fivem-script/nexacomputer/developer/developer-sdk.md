---
title: "Nexa SDK 1 API reference"
---

This reference applies to executable extensions compatible with NexaComputer 3.3.0. It covers the public contract, not internal Desktop events. A downloaded or copied extension is **trusted server code**: review it before granting access.

## Declare an extension

The `nexa.manifest.json` manifest declares `id` (or `appId`; they must match if both are present), `labels.fr` and `labels.en`, a SemVer `version`, `apiVersion: 1`, `entry` (local HTML file) and `icon`. Paths are relative to the resource, not external URLs. IDs begin with a lowercase ASCII letter and contain only lowercase letters, digits and underscores, for a total of 3 to 32 characters.

Optional fields: `manifestVersion: 1`, `minNexa`, `maxNexa`, `author`, `description`, `category`, `documentation`, `capabilities` and `dependencies`. A dependency specifies `id`, `kind` (`sdk` or `module`) and optionally `minVersion`. Local validation does not start dependencies. The server checks their presence, versions and state; nothing is silently downloaded.

## Interface API

In the app iframe, import the module supplied with the Toolkit. Supply the exact Desktop origin (in NUI, `https://cfx-nui-rp_computer`, with no trailing slash). The Toolkit template handles the separate local Dev Preview origin.

| Signature | Contract |
| --- | --- |
| `connectDesktop(origin, { timeoutMs? })` | Opens a bridge. Timeout defaults to 8,000 ms; valid integers are 1 to 30,000 ms. |
| `ready`, `state`, `apiVersion` | Await the `ready` promise. States: `connecting`, `ready`, `failed`, `closed`. The version is 1 once the bridge is ready. |
| `call(name, input?)` | Invokes a registered server action. `input` is an object and defaults to an empty object. The promise resolves to the action's result. |
| `onTheme(listener)` | Subscribes to theme updates, immediately sends the latest known theme, and returns an unsubscribe function. |
| `applyDesktopTheme(theme, root?)` | Applies language, theme, accent and CSS variables to the supplied element or document root. |
| `storage.get(key)`, `storage.set(key, value)` | Reads `{ found, value? }` or stores a JSON value and returns `{ saved: true }`. Requires `storage.self`. |
| `notify(title)` | Notifies the current character and returns `{ sent: true }`. Titles are limited to 180 characters. Requires `notifications.self`. |
| `close()` | Releases local subscriptions and outstanding requests in this iframe. It does not uninstall the app or send a server close call. |

Storage is scoped to the app **and** character: 64 keys, each up to 48 characters made up of ASCII letters, digits, `_` and `-`; 4 KiB of JSON per value. Lua action results are limited to 32 KiB of JSON. The bridge allows up to 16 pending requests. TypeScript declarations include `Action<Input, Output>`, `Json`, `DesktopTheme` and `DesktopConnection`.

## Lua server exports

| `rp_computer` export | Signature and result |
| --- | --- |
| `RegisterApp` | `RegisterApp(spec)` registers the manifest on behalf of the calling resource. |
| `RegisterAppAction` | `RegisterAppAction(id, name, inputSchema, handler)` registers an action for an app owned by that resource. |
| `UnregisterApp` | `UnregisterApp(id)` removes the owner's active registration. Do not use it to erase data or reset permissions. |

Exports return either `{ ok = true, data = … }` or `{ ok = false, code = … }`. An action handler receives two arguments, `(context, input)`. The server supplies `context.profileId` and `context.stationId` and validates input fields using the schema. Supported types are `string` (optional `maxLength`), `number`, `boolean`, `date` and `choice` (with `options`). Fields are required by default; use `required = false` for optional fields. Return simple JSON-serializable data. Your Lua handler remains responsible for business rules and authorization outside this contract.

## Authorization, revocation and errors

A manifest request is not a permission grant. An administrator first allows the local resource, then controls activation and grants in Extensions. Store, workstation and session rules still apply. A revoked revision or stopped resource invalidates older instances: do not use cached data to work around that refusal. After permission is restored, close and reopen the app if needed. Revocation does not undo an effect that already committed.

Interface requests reject with `NexaSDKError`. `INVALID_INPUT` indicates an invalid input or configuration; `NO_SESSION` no usable session; `TIMEOUT` no reply in time. `FORBIDDEN` indicates a missing grant, `NOT_FOUND` an unavailable action or instance (including invalidation), `RATE_LIMIT` a reached limit, and `UNAVAILABLE` an unavailable operation. Handle unknown codes without displaying sensitive information. Do not automatically retry a write after a timeout: it may have completed on the server.
