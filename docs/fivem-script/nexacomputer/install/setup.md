---
title: "Nexa Setup"
---
# Nexa Setup

Use Node.js 22.12 or newer within the 22 line, or Node.js 24. From the authorized archive extraction directory:

```powershell
node "Nexa Setup/setup.mjs" --root ./rp_computer
```

Open the loopback address printed by the tool. With `--resources` plus a directory, the assistant can check recognized resources and manifests. This does not start FiveM or certify a dependency.

| Step | What you do | Expected result |
| --- | --- | --- |
| Welcome | Choose the language and whether you are preparing an installation or an upgrade. | The rest of the plan uses that scope. |
| Framework | Select the actual framework. On upgrade, review the existing configuration. | Identity mapping is explicit; no automatic conversion. |
| Dependencies | Review required resources and optional providers for requested modules. | Missing or unverified dependencies remain visible. A recognized file is not proof of a running provider. |
| Database | Keep automatic for a fresh plan, choose manual if deliberately prepared, or preserve the server mode on upgrade. Optionally import a sanitized SQL summary. | The report describes an observed state, not a live check by Setup. |
| Modules | Review available and optional modules. | No activation of physical devices from a checkbox alone. |
| Computers | Prepare a fictional station and check for collisions with existing identifiers. | A proposal for an intentional station, without replacing existing positions. |
| Permissions | Review roles and access gates. Leave unrestricted QuickTest off. | No automatic ACE or role assignment. |
| Review | Inspect the proposal and download it, then merge approved changes into the correct files. | A reviewable text proposal, not an executable installer. |

For upgrades, load the appropriate configuration files for comparison and make a paired backup first. Lua is read as text; dynamic or ambiguous constructs require manual review. Setup does not execute Lua, alter files or connect the browser to MariaDB. Follow the actual migration in the server console. Stop the local tool with Ctrl+C.
