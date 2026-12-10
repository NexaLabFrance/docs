---
title: Apps and advanced settings
description: Configure built-in declarative apps, optional installations, and server limits.
sidebar_position: 5
---

## Configuration files

| File in `config/` | Purpose |
| --- | --- |
| [`stations.lua`](./ordinateurs.md) | Workstations, positions, targets, access, and app catalogue. |
| [`server.lua`](./frameworks.md) | Framework, roles, desktop, mail, browsing, and limits. |
| `content.lua` | RP pages, document templates, and declarative apps. |
| [`platform.lua`](./navigation.md#configurer-fouine) | Modules, releases, and Fouine providers. |
| [`quick-test.lua`](../installation/installation-rapide.mdx#tester-avec-f7-ou-nexa) | Optional staging shortcut. |

Restart after editing. [Database overrides](../administration/gestion.md#priorite-des-reglages) may take precedence.

## Declare an app

In `config/content.lua`, add a unique ID to `Config.Applications`. The shipped examples are `infos_services` (directory) and `infos_pratiques` (information page).

| Model | Fields |
| --- | --- |
| `page` | `body` text for an information page. |
| `directory` | `entries` list of `{ label = 'Reception', detail = 'accueil@ville.rp' }` rows. |
| `form` | `fields` list, with optional `viewers` rules for staff access to responses. |

```lua
demande_visite = {
    name = 'Demander une visite',
    icon = 'form',
    model = 'form',
    body = 'Indique le motif de ta demande.',
    fields = {
        { key = 'motif', label = 'Motif de la visite', type = 'string', required = true, maxLength = 200 }
    },
    viewers = { { type = 'job', name = 'mairie', minGrade = 2 } },
    stations = { 'mairie_accueil', 'mairie_equipe' },
    published = true
},
```

Set `name`, `icon`, `model`, `stations`, and `published`. Available icons for simple declarations are `compass`, `mail`, `files`, `directory`, `building`, `form`, and `bell`. Each field has a stable `key`, `label`, and `type` (`string`, `number`, or `choice`). Fields are required by default. Text defaults to 250 characters unless `maxLength` is given. Choices require `options`.

Optional `access` or `organizationId` restricts use. Set `installable = true` to require installation for each character. Use `description`, `release`, `category`, or `color` for catalogue metadata. Use [Nexa Studio](../studio/premiere-application.md) for multi-page apps and workflows.

## Other settings

| Setting | Default | Purpose |
| --- | --- | --- |
| `Config.AppAccess` | `{}` | Global access rules by app ID. |
| `Config.StoreOptional` | `{}` | Makes an eligible app individually installable, for example `{ browser = true }`. |
| `Config.DocumentJobAccess` | Unset | Limits job-based sharing, for example `{ mairie = 2 }`. |
| `Config.DocumentTemplates` | `demande` | Pre-populates documents using `id`, `title`, and `lines`. In `config/content.lua`. |
| `Config.Retired` | Built-in exclusions | Hides retired stations, policies, pages, services, apps, and templates while retaining saved records. |
| `Config.LogLevel` | `info` | Also accepts `debug`, `warning`, or `error`. |
| `Config.AllowedAppResources` | Example allowlist | Add your [SDK resource](../developpeurs/sdk.md#register-a-resource) name with the value `true`. |
| `Config.Modules` | `infos_municipales` | Declares locally managed extensions in `config/platform.lua`. |
| `Config.Releases` | `{}` | Local version catalogue in `config/platform.lua`. |

The shipped retirement map hides `police_accueil` as a station, `police` in policies, pages, and services, `intervention` as a template, and `bspp`, `police`, `police_nationale`, `douane`, `gendarmerie`, and `gendarmerie_nationale` as apps.

## Limits {/* #limites */}

`Config.Limits` is in `config/server.lua`. One KiB is 1,024 bytes.

| Field | Default |
| --- | --- |
| `requestBytes` | 300 KiB per RPC request |
| `idleSeconds` | Server session expires after 300 idle seconds |
| `requestsPerTenSeconds` | 65 requests per 10 seconds |
| `mailPerMinute`, `recipients`, `attachments` | 10 sends/min, 20 recipients total, 5 attachments |
| `subject`, `body` | 140 and 12,000 characters |
| `tabs`, `bookmarks`, `history`, `historyDays` | 8 browser tabs, 100 bookmarks, 200 history entries, 30 days |
| `documentBytes` | 256 KiB per document |
| `windows` | 18 concurrent windows |
| `notificationDays` | 90 days for notices and session history |
| `noteLength` | 12,000 characters per note |
| `searchResults` | 20 universal search results per response |
| `studioBytes` | 150 KiB per Studio definition |
