---
title: Optional module settings
---
# Optional module settings

The values below are the defaults shipped with NexaComputer. Paths are relative to `config/`. Unless noted, each key is under `Config.`. `screens.<id>` denotes an entry in `Config.Display.screens`. Telecom and Analysis keys are relative to `Config.Intelligence`. Keep your custom IDs and settings during upgrades.

## Connect, Cloud, Reader, Downloads

File : `connect.lua`, `cloud.lua`, `reader.lua`, `downloads.lua`.

| Key | Type | Shipped default | Use |
| --- | --- | --- | --- |
| `{Connect,Cloud,Reader,Downloads}.enabled` | boolean | `true` | Enable the named virtual service. Station and permission checks still apply. |
| `{Connect,Cloud,Reader,Downloads}.optionalInstall` | boolean | `false` | If true, require per-profile installation through the local Store. |
| `Connect.maxMessageCharacters` | integer | `2000` | Maximum message length, bounded to 1–2,000. |
| `Connect.messagesPerTenSeconds` | integer | `8` | Sending budget per profile per ten seconds, bounded to 1–8. |

## USB, Print, Sign

File : `immersion.lua`.

| Key | Type | Shipped default | Use |
| --- | --- | --- | --- |
| `Immersion.enabled` | boolean | `false` | USB/immersion master switch. Independent of framework selection. |
| `Immersion.stations` | table | `{}` | Exact physical station allowlist; empty authorizes no station. |
| `Immersion.diagnostics.enabled` | boolean | `false` | Optional bounded, in-memory diagnostic for trusted server operators. |
| `Immersion.diagnostics.capacity` | integer | `128` | Diagnostic record capacity, not an inventory limit. |
| `Immersion.diagnostics.retentionSeconds` | integer | `600` | Lifetime of a diagnostic record in seconds. |
| `Immersion.inventory.provider` | string | `none` | Keep none when no compatible provider is commissioned. Providers are explicitly configured, not auto-detected. |
| `Immersion.inventory.usbItem / paperItem` | string | `nexa_usb / nexa_paper` | Inventory identifiers; configure matching items before commissioning a provider. |
| `Print.enabled / inventory / paperItem` | mixed | `false / ox_inventory / nexa_paper` | Independent print switch, provider and physical paper item. |
| `Print.printers` | table | `{}` | Map of printer definitions; no printer is configured by default. Review physical placement, allowed stations and access before enabling it. |
| `Sign.enabled / allowDirectEditors` | boolean | `false / false` | Independent RP signature switch; the second control allows only directly granted editors with a persistent RP identity. |

## Display

File : `display.lua`.

| Key | Type | Shipped default | Use |
| --- | --- | --- | --- |
| `Display.enabled / interactive / extended` | boolean | `false / false / false` | Base output, interactive mode and extended desktop. The latter requires interactive mode and restricted audiences. |
| `Display.screens` | table | `example entries / exemples` | Map of output definitions. Module remains disabled regardless of example entries. |
| `screens.<id>.label / enabled` | mixed | `per screen / par écran` | Display label and per-screen activation. |
| `screens.<id>.coords / yaw / width / height` | mixed | `per screen / par écran` | Centre of the display plane, rotation and its physical extents. Do not copy staging world coordinates into production. |
| `screens.<id>.pixelWidth / pixelHeight / model` | mixed | `per screen / par écran` | Render resolution and visual model. |
| `screens.<id>.bucket / renderDistance / interactionDistance` | number | `per screen / par écran` | Routing bucket and ranges for visibility and control. These do not replace server authorization. |
| `screens.<id>.stations / initialStation / initialOn` | mixed | `per screen / par écran` | Allowed station association and initial station/power state. |
| `screens.<id>.control / audience` | table | `per screen / par écran` | Control and view authorization are separate. Use restricted audiences for advanced modes. |

## Intelligence

File : `intelligence.lua`.

| Key | Type | Shipped default | Use |
| --- | --- | --- | --- |
| `Intelligence.enabled / Analysis.enabled / Telecom.enabled` | boolean | `false / false / false` | The base, analysis and manual telecom flows are separately gated. Fictional RP only. |
| `Intelligence.organizations / Telecom.organizations` | table | `{} / {}` | Explicit organizations and eligible stations/roles. Existing membership is still required. |
| `Telecom.adapter / scenarioEnabled / requireWarrant` | mixed | `manual / false / true` | Manual entry is the shipped adapter. Do not connect real communications or weaken the configured authorization workflow. |
| `Intelligence.limits` | table | `400 / 96 / 82000 / 16 / 12` | In order: casesPerOrganization, entriesPerCase, contentBytesPerCase, assignmentsPerCase, documentsPerCase. |
| `Telecom.limits` | table | `32 / 32 / 120 / 40 / 365` | In order: numbersPerCase, warrantsPerCase, communicationsPerCase, transcriptsPerCase, retentionDays. |
| `Intelligence.archive.auditDays` | integer | `unset / absent` | Optional journal retention (30–3,650 days); absence retains it. |

## ADAGIO Foundation

File : `adagio.lua`.

| Key | Type | Shipped default | Use |
| --- | --- | --- | --- |
| `Adagio.enabled` | boolean | `false` | Disabled by default. Leave disabled; no operational rescue workflow is qualified here. |

:::warning[Staging before activation]
Shipped examples do not establish FiveM compatibility. On staging, enable one module at a time at a fictional station, check allowed and denied access, then restart the resource and verify persistence. Configuration limits do not grant any permission.
:::

## Related guides

[Nexa USB](./admin/usb.md) · [Nexa Print](./admin/print.md) · [Nexa Sign](./admin/sign.md) · [Nexa Display](./admin/display.md)
