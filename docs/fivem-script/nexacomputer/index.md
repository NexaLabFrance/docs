---
slug: /fivem-script/nexacomputer
title: NexaComputer
description: Install, use and administer the NexaComputer FiveM workspace.
---
# NexaComputer

NexaComputer gives roleplay characters a desktop on configured FiveM computers. Players open a station in the world and use the apps their character can access. Administrators decide which stations and modules are available; an app in the catalogue is not itself a grant of access.

:::info[Version covered]
This **documentation 3.3.1** describes **Nexa OS 3.3.0 Final Consolidation**, runtime identifier `3.3.0-rc.1`, business schema **SQL047**. The runtime remains a private preview. There is no public client installer on this site.
:::

| Part | What it does | Status |
| --- | --- | --- |
| Nexa OS | Desktop, files, mail, RP pages, calendar and other native tools | Included; availability depends on the station, permissions and module settings |
| Nexa Setup | Local assistant that prepares configuration and reports what it can verify | Included; it does not install SQL from the browser |
| Nexa Studio | Visual editing for Nexa applications, data and workflows | Included; preview and server publication are separate |
| Studio Web | Local standalone editor; separately packaged static HTTPS build | Hosting is a private technical candidate, not an official public deployment |
| Marketplace and Developer Toolkit | Local catalogue, SDK tooling and example apps | Included; not a public code download or distribution network |
| Immersion and Intelligence | Optional RP devices and fictional case-management tools | Opt-in; no claim of qualification on a live FiveM server |
| ADAGIO Foundation | Inactive foundation, not a finished operational rescue application | Off by default; developed operational features are not announced here |
| Nexa Phone and Community Distribution | Not an operational integration or service in this release | Not available here |

## Choose your starting point

- **Deploying a test server?** Start with installation, then check the SQL migration and configuration guides.
- **Using a roleplay computer?** Start with the desktop guide and the page for your app.
- **Building an app?** Start with Studio for no-code projects, or Developer for the SDK and CLI.
- **Maintaining an installation?** Read the backup, diagnostic and troubleshooting procedures before changing a live database.

Qualification used isolated MariaDB and desktop/browser test rigs. It is not a real FiveM acceptance test. Keep test mode off in production and qualify your own framework and inventory combination on staging.

## Open a guide

- **Getting started** : [Install NexaComputer](./install/quickstart.md), [Automatic SQL migration](./install/sql-migrations.md), [Nexa Setup](./install/setup.md).
- **Configuration** : [Local catalogue and RP content](./catalogue-config.md), [Optional module settings](./modules-reference.md).
- **Nexa OS** : [Nexa Desktop](./apps/desktop.md), [File Explorer](./apps/explorer.md).
- **Immersion RP** : [Nexa Display](./admin/display.md), [Nexa Print](./admin/print.md).
- **Nexa Studio** : [Run Studio Web locally](./studio/studio-web-local.md), [Build an application in Nexa Studio](./studio/studio-builders.md), [Export, import and publish an application](./studio/studio-publication.md).
- **Nexa Marketplace** : [Nexa Store and the Marketplace catalogue](./studio/marketplace.md).
- **Developer** : [Build your first SDK extension](./developer/developer-first-extension.md), [Nexa SDK 1 API reference](./developer/developer-sdk.md).
- **Administration** : [Verify a staging installation](./staging-validation.md), [Administration and security](./admin/administration-security.md), [Update, back up and restore](./admin/backup-update-rollback.md).
- **Troubleshooting** : [Troubleshooting](./install/troubleshooting.md), [Frequently asked questions](./install/faq.md).
