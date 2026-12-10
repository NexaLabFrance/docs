---
title: Troubleshooting and backups
description: Diagnose common installation problems, back up data, and verify Nexa OS in FiveM.
sidebar_position: 1
---

## Common problems

| Symptom | What to check |
| --- | --- |
| Workstation missing | Nexa and `ox_target` are running. Check coordinates, bucket, `enabled`, and the object model. |
| Station present, access denied | Load a character and check `openDistance`, the station rule, and exclusive use. |
| F7 or /nexa does nothing | Quick test is off by default. On staging, check `Config.QuickTest`, ACE, station, bucket, and FiveM key mapping. |
| Framework unavailable | Check `Config.Framework` and the order of `ensure` commands. Select `qbox` for Qbox. |
| SQL schema or procedure unavailable | Check the database selected by `oxmysql`, schema 14, the folder procedure, and SQL grants. |
| Blank desktop | Check the resource name, manifest location, and the bundled `web/dist/` files. |
| Lua changes have no effect | Restart and check [stored settings](../administration/gestion.md#priorite-des-reglages). |
| App missing from the Store | Check publication or SDK registration, station, extension, organisation, and access rules. |
| Mail attachment unavailable | Check that the recipient can access the document and that it is outside the Recycle Bin. |
| Site blocked or blank | Check [browser policies](../configuration/navigation.md) and the website's embedding headers. |
| New profile after changing framework | Check the framework and character ID that identify the original profile before changing data. |

The compiled desktop is included in `web/dist/`. Install with FXServer using the [quick start](../installation/installation-rapide.mdx). Studio project exports contain definitions. Use a database backup for player records and history.

## Backup and restore {/* #sauvegarde-et-restauration */}

1. Record the version, framework, and schema. Stop Nexa and any other resource writing to its tables.
2. Keep the release, `config/`, and SQL backup together in a private location outside `resources/`.
3. With an authorised account, export the database including routines, triggers, and events.

```bash
mariadb-dump --single-transaction --routines --triggers --events -u BACKUP_ACCOUNT -p DATABASE_NAME > nexa-backup.sql
```

4. Restore to a separate staging database first. Check [the schema and routine](../installation/base-de-donnees.md#verifier-le-schema-et-la-procedure) and restore the necessary SQL privileges.
5. Check a profile, email attachment, Studio revision, and shared folder on staging before using the restored database in production.

## FiveM checklist {/* #recette-en-jeu */}

Use fictional data and record component versions and outcomes. The full checklist is in `docs/RECETTE-MANUELLE-FIVEM-2.1.1.md` within the resource.

1. Open a physical station, then check a denied station, incorrect bucket, and an occupied exclusive station.
2. Share a file and folder, revoke access, and check the result as two characters. Trash and restore the folder.
3. Send test mail and check the attachment from authorised and unauthorised accounts.
4. Save a draft in Studio, publish it, and install it through the Store. Verify processing permissions and persistence.
5. Repeat after reconnecting and restarting. Test a grade change. If quick test is enabled, compare its access rules with the physical station.

Record failed and untested scenarios. Documentation builds and simulated previews do not exercise FiveM.
