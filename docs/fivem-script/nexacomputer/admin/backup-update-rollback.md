---
title: "Update, back up and restore"
---
# Update, back up and restore

1. Read the notes for the exact authorized release and check its SHA-256. Stop all Nexa processes using the database before maintenance.
2. Keep the matching resource files and configuration, and a MariaDB backup including data, routines and triggers. If virtual media and paper have inventory state in an external provider, coordinate a backup of that provider. Store backups outside publicly served paths.
3. Restore the complete set on staging once before relying on it. Check the identity adapter and character mapping, the business schema, station access, documents and module-specific reconciliation.
4. Preserve your custom settings on upgrade. Install newly verified resources and start dependencies, then Nexa. Follow SQL047 qualification in the console; use automatic SQL mode unless an administrator deliberately prepared the database in manual mode.
5. Check basic navigation, sessions, access allowed and refused, application state and affected optional modules. Confirm that a subsequent restart does not replay a migration.
6. If in doubt, keep the interrupted state for authorized diagnosis and restore the **paired** code, configuration, SQL and relevant inventory state together. Do not reuse a newer schema with older code without compatibility evidence. Do not edit the migration marker or release a failed lock by hand.

DDL is not automatically reverted. Rollback can lose writes made after the selected snapshot; reconcile them only with a reviewed plan. A SQL-only restore can leave external inventory references inconsistent.
