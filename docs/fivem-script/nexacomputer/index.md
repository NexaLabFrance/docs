---
slug: /scripts/nexa-computer
title: NexaComputer
description: Install, use and administer the NexaComputer FiveM workspace.
---
# NexaComputer

NexaComputer brings an in-world desktop to FiveM. A player uses a configured workstation; the apps and data they can open depend on that character’s permissions and the server’s setup. Install the `nexa-computer` resource to provide the desktop.

:::info[Scope]
These guides cover NexaComputer on FiveM: installation, workstations, built-in apps and optional modules.
:::

| Component | Purpose | Availability |
| --- | --- | --- |
| Desktop and apps | Desktop, files, mail, RP pages, calendar and other built-in apps | Included. What appears at a workstation depends on its settings and permissions. |
| Nexa Studio | Hosted editor for apps, data and workflows | Open [studio.nexalab.fr](https://studio.nexalab.fr). |
| Studio Web | Standalone editor and static HTTPS build | See the hosted editor at [studio.nexalab.fr](https://studio.nexalab.fr). |
| Marketplace and Developer Toolkit | Local app catalogue, SDK tools and examples | Included. There is no public code distribution service. |
| Immersion and Intelligence | Optional RP devices and fictional case-management tools | Available when enabled by the server operator; not qualified here on a live FiveM server. |
| ADAGIO Foundation | Foundation content and related features | Off by default; it is not a finished rescue application. |
| Nexa Phone and Community Distribution | Phone integration and community distribution | Not available. |

## Find the right guide

- **Installing the resource:** follow the quick start, then review the SQL migration and configuration guides.
- **Using a workstation:** read the desktop guide, then open the page for the app you need.
- **Building an app:** use [Nexa Studio](https://studio.nexalab.fr) for visual projects, or the Developer guides for the SDK and Toolkit.
- **Maintaining a server:** check the backup and recovery steps before changing files or the database.

The checks behind these guides used isolated MariaDB and desktop/browser test rigs. They did not cover a live FiveM server. Before deployment, test your framework and inventory combination on staging, and leave test mode disabled in production.

## Open a guide

- **Getting started** : [Install NexaComputer](./install/quickstart.md), [Automatic SQL migration](./install/sql-migrations.md).
- **Configuration** : [Local catalogue and RP content](./catalogue-config.md), [Optional module settings](./modules-reference.md).
- **Applications** : [Nexa Desktop](./apps/desktop.md), [File Explorer](./apps/explorer.md).
- **Add-on modules** : [Nexa Display](./admin/display.md), [Nexa Print](./admin/print.md).
- **Nexa Marketplace** : [Nexa Store and the Marketplace catalogue](./studio/marketplace.md).
- **Developer** : [Build your first SDK extension](./developer/developer-first-extension.md), [Nexa SDK 1 API reference](./developer/developer-sdk.md).
- **Administration** : [Verify a staging installation](./staging-validation.md), [Administration and security](./admin/administration-security.md), [Update, back up and restore](./admin/backup-update-rollback.md).
- **Troubleshooting** : [Troubleshooting](./install/troubleshooting.md), [Frequently asked questions](./install/faq.md).
