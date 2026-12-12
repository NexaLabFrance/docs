---
title: "Server configuration reference"
---
# Server configuration reference

Values loaded from `config/server.lua`. Table entries can be extended where the module's rules permit. Preserve existing identity and settings during upgrades. Workstation gates, the catalogue and optional module configuration are described separately.

| Key | Type | Default | Use |
| --- | --- | --- | --- |
| `Framework` | string | `esx` | Choose esx, qbcore, qbox or standalone before creating profiles. |
| `LogLevel` | string | `info` | Allowed: error, warning, info or debug. Follow the startup phases without exposing secrets in logs. |
| `Migrations.mode` | string | `automatic` | automatic applies approved missing migrations; manual verifies without applying. |
| `AdminAce / StudioAce` | string / optional string | `rpcomputer.admin / unset` | Administration and optional limited Studio publishing permission are distinct. Do not assign the administrative ACE to an entire job. |
| `AppAccess / StoreOptional` | table | `{} / {}` | Global app gates and optional installation settings. A station can impose additional rules. |
| `DocumentJobAccess` | optional table | `unset` | Optional per-job minimum grade for job-based document sharing; not a station or organization role. |
| `Retired` | table | `historical deny lists` | Withdrawn integrations retain persisted data for compatibility. Do not change this list to try to recover permissions. |
| `MailDomain` | string | `ville.rp` | Domain used for fictional local email addresses; not SMTP or public Internet email. |
| `MailImages` | table | `one packaged image` | Allowed static message images are packaged locally, not arbitrary external URLs. |
| `ServiceMailboxes` | table | `{}` | No service mailbox is enabled on a clean installation. Review local read/send/manage grants separately; preserve existing mailboxes on upgrades. |
| `AllowedAppResources` | table | `nexa-computer_announcements only` | Explicit SDK resource allowlist; it is not activation, ownership migration or a capability grant. |
| `SDK.LegacyOwners` | table | `announcements → nexa-computer_announcements` | Explicit ownership mapping for historical storage/installations; do not attach existing state by reusing somebody else's ID. |
| `StudioWebPackageResources` | table | `{}` | Allowed Studio Web package resource declarations. No automatic SDK approval or publication. |
| `AutonomousWorkflows / AutonomousBusinessWorkflows` | boolean | `false / false` | Separately gated scheduling and organization workflows. Requires published definitions and explicit local approvals. |
| `WorkflowOutbox / WorkflowSessionOutbox` | boolean | `false / false` | Separate routing gates for autonomous and session-triggered transactional service delivery. Enable only with qualified local routes/grants. |
| `Clipboard.historyEntries` | integer | `20` | Session clipboard, bounded to 1–20; not a host clipboard or durable synchronization. |

## Desktop and lock screen

Profile and presentation defaults; these do not grant access to a workstation. An `idleSeconds` value of 0 sets no automatic idle screen delay here.

| Key | Type | Default |
| --- | --- | --- |
| `Desktop.name` | string | `Nexa` |
| `Desktop.defaults.theme / accent / wallpaper` | string | `light / #6d58b5 / paper` |
| `Desktop.defaults.scale / opaque` | number / boolean | `100 / false` |
| `Desktop.defaults.pins` | list | `browser, mail, documents, desktop_settings` |
| `Desktop.lockScreen.enabled / automaticTyping / showTime / showDate` | boolean | `true / true / true / true` |
| `Desktop.lockScreen.welcome` | string | `Bienvenue, {prenom}` |
| `Desktop.lockScreen.idleSeconds` | integer | `0` |
| `Desktop.lockScreen.durations` | map, ms | `wake 350 · identify 400 · typing 650 · verify 300 · unlock 500 · reveal 400` |

## Global limits (`Config.Limits`)

These are resource budgets, not permissions. Values are numeric; units are indicated by the key or table. Each operation still applies its own validation.

| Key | Shipped value |
| --- | --- |
| `requestBytes` | `300 KiB` |
| `idleSeconds` | `300` |
| `requestsPerTenSeconds` | `65` |
| `mailPerMinute` | `10` |
| `recipients` | `20` |
| `attachments` | `5` |
| `subject` | `140` |
| `body` | `12000` |
| `tabs` | `8` |
| `bookmarks` | `100` |
| `history` | `200` |
| `historyDays` | `30` |
| `documentBytes` | `256 KiB` |
| `windows` | `18` |
| `notificationDays` | `90` |
| `noteLength` | `12000` |
| `searchResults` | `20` |
| `studioBytes` | `150 KiB` |

## External navigation

`Config.Browser.ExternalEnabled` is `false`. When external navigation is explicitly authorized, the shipped `Mode` is `allowlist`, with `EmbeddableOrigins`, `AllowHosts`, `DenyHosts` and per-station `Profiles`. Shipped host entries are illustrative, not actual hosted services. An external page can still prohibit embedding; do not attempt to bypass its policies.
