---
title: Database and migrations
description: Import Nexa OS schema 014 and check access to the folder procedure.
sidebar_position: 2
---

The database keeps character profiles, mail, files and revisions, preferences, apps, permissions, organisations, and notifications across sessions and server restarts.

## Import into a new database

Select the database configured in `mysql_connection_string`. With a migration account, run the files in the resource's `sql/` directory in this order. Check that each import succeeds before starting the next.

1. `001_profiles_mail.sql`
1. `002_documents.sql`
1. `003_browser_apps_admin.sql`
1. `004_document_drafts.sql`
1. `005_store.sql`
1. `006_studio.sql`
1. `007_system.sql`
1. `008_productivity.sql`
1. `009_enterprise.sql`
1. `010_studio_collections.sql`
1. `011_platform.sql`
1. `012_workspaces.sql`
1. `013_workspace_details.sql`
1. `014_filesystem_trees.sql`

For example, run the following from the resource directory. Supply the actual database name and migration account. The `-p` option prompts for a password.

```bash
mariadb -u MIGRATION_ACCOUNT -p DATABASE_NAME < sql/001_profiles_mail.sql
```

For an existing database, follow the [update guide](./mise-a-jour.md).

## Check the schema and procedure {/* #verifier-le-schema-et-la-procedure */}

```sql
SELECT MAX(version) FROM rp_computer_schema;
```

The result must be **14**. Nexa OS 2.1.1 uses schema **014**.

```sql
SHOW PROCEDURE STATUS
WHERE Db = DATABASE() AND Name = 'rp_computer_folder_operation';
```

Migration 014 creates `rp_computer_folder_operation`. Nexa calls it to trash, restore, or permanently delete a folder tree in one transaction. Use a SQL client that understands `DELIMITER`, such as the MariaDB command-line client.

:::warning[Database permissions]
The migration account needs permission to create or alter tables and indexes, routines, and triggers. Nexa's runtime account needs access to its tables and `EXECUTE` permission for the procedure. After a restore, check that the procedure's definer still exists and has the required access.
:::
