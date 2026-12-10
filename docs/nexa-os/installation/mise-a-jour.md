---
title: Update Nexa OS
description: Replace the resource files, keep your data, and apply missing migrations.
sidebar_position: 3
---

1. Record your Nexa version, framework, and [database schema](./base-de-donnees.md#verifier-le-schema-et-la-procedure). Prepare a staging copy with the same dependencies.
2. Run `stop rp_computer` on the server. Back up `config/`, the release files, and [the full database](../support/depannage.md#sauvegarde-et-restauration), including routines and triggers.
3. Replace the entire `rp_computer` directory with the new release. Store the old copy outside `resources/`.
4. Reapply your local settings to the new configuration. Keep the framework if character profiles must retain their identities.
5. Apply only missing SQL migrations in order. From 013, import 014. If the schema and procedure already match 014, keep the current database.
6. Run `ensure rp_computer` and check desktop access, mail, a shared document, and published apps with staging characters.
7. If the update fails, retain the logs and test restoring the matching files and database backup on an isolated instance.

:::danger
If an import was interrupted, check which database objects were created before resuming. Replaying all migrations on a live database can make recovery harder.
:::
