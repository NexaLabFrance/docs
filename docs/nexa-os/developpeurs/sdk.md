---
title: FiveM application SDK
description: Register a FiveM app and expose a validated server action through the desktop bridge.
sidebar_position: 2
---

The SDK is for developers hosting their own UI in a FiveM resource. To build an app from ready-made forms and components within Nexa OS, use the [built-in editor](../studio/premiere-application.md).

:::note
The following minimal example is for staging. The JavaScript bridge example was checked with a simulated parent window. Validate the resource in FiveM.
:::

## Register a resource

Create a sibling resource directory named `nexa_municipal`. Add a local `icon.png` and the manifest below. Add `nexa_municipal = true` to `Config.AllowedAppResources` in `config/server.lua`. Add `bulletin` to the station's `apps` list.

**`fxmanifest.lua`**

```lua
fx_version 'cerulean'
game 'gta5'
version '1.0.0'

dependency 'rp_computer'
server_script 'server.lua'
files { 'index.html', 'app.js', 'icon.png' }
```

**`server.lua`**

```lua
local registration = exports.rp_computer:RegisterApp({
    id = 'bulletin',
    labels = { fr = 'Bulletin municipal', en = 'Municipal bulletin' },
    version = '1.0.0',
    apiVersion = 1,
    entry = 'index.html',
    icon = 'icon.png',
    capabilities = {}
})

if not registration.ok then
    print(('Bulletin registration failed (%s)'):format(registration.code))
    return
end

local action = exports.rp_computer:RegisterAppAction('bulletin', 'read', {}, function(context, input)
    -- Nexa has checked the workstation and character for this instance.
    -- Check the business permissions of any resource you call here.
    return { title = 'Town hall office hours on Friday' }
end)

if not action.ok then
    exports.rp_computer:UnregisterApp('bulletin')
    print(('Bulletin action registration failed (%s)'):format(action.code))
end
```

## Connect the UI

Post messages to the Nexa desktop origin and check both the origin and source window of incoming messages.

**`index.html`**

```html
<!doctype html>
<html lang="en">
  <meta charset="utf-8">
  <title>Municipal bulletin</title>
  <main>
    <h1>Municipal bulletin</h1>
    <p id="bulletin" role="status">Loading…</p>
  </main>
  <script src="app.js" defer></script>
</html>
```

**`app.js`**

```javascript
const desktopOrigin = 'https://cfx-nui-rp_computer';
const output = document.querySelector('#bulletin');
const requestId = 'lire-bulletin';
let instanceId;

window.addEventListener('message', ({origin, source, data}) => {
  if (origin !== desktopOrigin || source !== window.parent || !data) return;

  if (data.type === 'desktop:init' && data.apiVersion === 1 && !instanceId) {
    instanceId = data.instanceId;
    window.parent.postMessage({
      type: 'app:request',
      instanceId,
      requestId,
      action: 'read',
      input: {},
    }, desktopOrigin);
  }

  if (data.type === 'desktop:response' &&
      data.instanceId === instanceId && data.requestId === requestId) {
    output.textContent = data.ok ? data.data.title : 'Bulletin unavailable.';
  }
});

window.parent.postMessage({type: 'app:ready'}, desktopOrigin);
```

Start `nexa_municipal` after `rp_computer`. Open **Municipal bulletin** on the staging station, verify that the server title appears, check an unauthorised station, and stop the app resource to confirm it disappears.

## Server exports and capabilities

| Export | Purpose |
| --- | --- |
| `RegisterApp(spec)` | Registers an ID, `fr` and `en` labels, version, `apiVersion = 1`, relative HTML and icon paths, and capabilities. |
| `RegisterAppAction(appId, action, inputSchema, handler)` | Adds a validated action owned by the calling resource. The handler receives `{profileId, stationId}` and validated input. |
| `UnregisterApp(appId)` | Removes the calling resource's app. Stopping that resource also removes its registration. |

Exports return `ok` with `data` or an error `code`. App, action, and field IDs have 3–32 characters, starting with a lowercase ASCII letter and continuing with letters, digits, or underscores. Supported input types are `choice`, `string`, `number`, `boolean`, and `date`. Set `required = false` for optional fields, `maxLength` for strings, and `options` for choices. Action results must fit in 32 KiB of JSON. Check your own server-side business permissions before writing data outside Nexa.

| Capability | Bridge method and bounds |
| --- | --- |
| `storage.self` | `storage.get` with `{key}` and `storage.set` with `{key, value}`. Up to 64 keys per character and app, 4 KiB per JSON value. |
| `notifications.self` | `notifications.send` with `{title}` for the character using the app. |

The desktop supplies its theme in `desktop:init` and sends `desktop:theme` when it changes. Check origin and instance before applying it.
