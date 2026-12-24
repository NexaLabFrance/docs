---
title: "Build your first SDK extension"
---

Build a meter-to-kilometer converter and verify personal storage separately. Conversion does not use any character data. Work in a development directory with the standalone Toolkit path. When working from source, replace `cli.mjs` with `tools/nexa-sdk/cli.mjs`.

## 1. Generate and build

```sh
node cli.mjs create --name "RP Converter" --id rp_distance --resource rp_distance --author "Your team" --template html --capabilities storage.self
node cli.mjs build ./rp_distance
node cli.mjs validate ./rp_distance
node --test ./rp_distance/project.test.mjs
```

The HTML template includes a buildable page and a test action. Passing `--capabilities storage.self` also adds the storage field and buttons to the generated interface. The project is a resource directory, not a `.nexa` export.

## 2. Add the conversion

Inside the registration function in `rp_distance/server.lua`, add the following **after** a successful `RegisterApp`:

```lua
local result = exports['nexa-computer']:RegisterAppAction('rp_distance', 'kilometers', {
    meters = { type = 'number', required = true }
}, function(_, input)
    if input.meters < 0 or input.meters > 1000000 then
        return { accepted = false }
    end
    return { accepted = true, value = input.meters / 1000 }
end)
if not result.ok then
    print('[rp_distance] Action unavailable: ' .. tostring(result.code))
end
```

Add this button before the `output` element in `rp_distance/web/src/index.html`:

```html
<button id="convert-distance" type="button">Convert 2,500 m</button>
```

Append the handler to `rp_distance/web/src/app.js`, in the same module as the generated `sdk` bridge. Keep the existing origin and theme initialization.

```js
document.getElementById('convert-distance').addEventListener('click', async () => {
  const output = document.getElementById('status')
  try {
    await sdk.ready
    const reply = await sdk.call('kilometers', { meters: 2500 })
    output.value = reply.accepted ? reply.value + ' km' : 'Distance out of range.'
  } catch {
    output.value = 'Conversion unavailable.'
  }
})
```

## 3. Try it locally

Add this entry to the `actions` object in `nexa.preview.json`, keeping the other entries:

```json
"kilometers": { "response": { "accepted": true, "value": 2.5 } }
```

Build again with `node cli.mjs build ./rp_distance`, validate, then run `node cli.mjs preview ./rp_distance`. The button should show **2.5 km**. This verifies the interface wiring and fixture response, **not** the Lua calculation. Stop the preview and generate the ZIP with `node cli.mjs package ./rp_distance`.

## 4. Authorize and verify on a test server

1. Inspect the ZIP and compare its SHA-256. Extract the `rp_distance` resource onto a test server only and add `Config.AllowedAppResources['rp_distance'] = true` to the NexaComputer server configuration. The `config.example.lua` snippet is not executed automatically.
2. Start the new resource after `nexa-computer`. An administrator reviews the manifest, enables the app and grants `storage.self` in Extensions. Activate the app according to your Store and workstation rules.
3. Verify that conversion returns **2.5 km** and that a fictional value can be saved and read from the generated interface. Using another character, verify that the value is not visible.
4. Revoke `storage.self`. An already open instance may be invalidated. Reopen the app if needed and verify that storage access is denied. Do not have the browser automatically retry a write with an unknown outcome.

Local preview never replaces these checks. Do not include real identifiers or storage contents in bug reports.
