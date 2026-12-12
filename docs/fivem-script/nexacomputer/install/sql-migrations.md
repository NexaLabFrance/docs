---
title: "Automatic SQL migration"
---
# Automatic SQL migration

## Choose a mode

```lua
-- config/server.lua
Config.Migrations.mode = 'automatic'
```

- **automatic** is the shipped default. Create the target MariaDB database and configure oxmysql before startup. The runtime validates the bundled catalogue and migration file hashes, then applies the missing local steps in order on a recognized healthy schema. The business schema target is **SQL047**.
- **manual** checks compatibility but applies no migration. Use it when your database administrator has already brought the database to the required schema using the approved release files and a MariaDB client that handles `DELIMITER`. Do not replay all SQL against a partially migrated database.
- An already compatible database needs no unrelated write. A newer or unrecognized schema is refused; qualification does not authenticate every row or prove that a manually edited routine is unchanged.

## Before maintenance

Stop all Nexa processes sharing the database. Back up the resource, configuration and MariaDB data with routines and triggers together. Include the relevant external inventory state when the installation depends on it. Test the backup in isolation.

Use an account scoped to the intended schema. Metadata visibility must be sufficient to verify the schema; automatic mode also requires the ability to create and change the objects required by the release. Insufficient privileges are not interpreted as an empty database. The resource downloads no SQL and does not change accounts or grants.

## During startup or a failure

The runtime checks files and expected objects before accepting the target. An InnoDB journal records progress and coordinates new instances participating in the same migration protocol. It does not prevent an older runtime or another tool from writing to the database. The journal is technical metadata, not SQL048.

MariaDB can implicitly commit DDL. There is **no general automatic rollback**. If the startup is blocked after an interruption, stop the instances, preserve sanitized diagnostic information and restore the matched code/configuration/database set on staging before retrying. Never manually clear a migration lock or advance a schema marker to bypass a rejection.

The read-only diagnostic is separate from Nexa Setup. The Setup browser does not connect to MariaDB. Verify the final outcome in the server console; builds, browser tests and isolated MariaDB qualification are not a real FiveM launch.

## Related guides

[Troubleshooting](./troubleshooting.md) · [Update, back up and restore](../admin/backup-update-rollback.md) · [Nexa Setup](./setup.md)
