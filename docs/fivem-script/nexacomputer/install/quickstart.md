---
title: "Install NexaComputer"
---
# Install NexaComputer

The distribution is a private preview. Use an authorized compiled **FiveM ZIP**, not Dev Sources. No public installer is linked from this documentation. Work on a staging server first.

1. Match the archive SHA-256 to its approved manifest. On Windows: `Get-FileHash -Algorithm SHA256 -LiteralPath 'your-authorized.zip'`.
2. Extract into a clean folder and keep the structure intact. Place the compiled `rp_computer` resource in the staging resources folder. Do not copy the files over an existing production installation without a backup.
3. Set up OneSync, `oxmysql` and `ox_target`. Install your framework first if using ESX, QBCore or Qbox. Start any prerequisites of these resources as documented by their maintainers.
4. Create an empty MariaDB database on staging and a suitable account, then configure the connection in **oxmysql**, privately. NexaComputer does not provision this database or create SQL accounts.
5. Open **Nexa Setup** from the extracted archive and choose a framework, intended modules, fictitious stations and roles. Review the proposal and merge it manually into the correct files; the assistant does not overwrite your configuration.
6. Review `config/server.lua`, `config/stations.lua` and the optional module files. At least one station must be enabled deliberately for ordinary use. Review whether the intended characters and apps are authorized. Do not enable QuickTest for production.
7. Start the dependency resources and your framework, where applicable, before `rp_computer`. With the default automatic SQL mode, do **not** pre-import every migration into MariaDB.
8. Read the console. Wait for schema SQL047 and the ready status. If it blocks, use the SQL troubleshooting procedure instead of changing migration markers.
9. On your staging FiveM server, join using a fictional test profile and open the configured station. Test both an allowed and a denied profile. Workstation checks still apply to QuickTest.

The documentation and the isolated tests do not constitute an acceptance test in FiveM. Keep the staging configuration and SQL dump paired when upgrading or reverting.

## Related guides

[Nexa Setup](./setup.md) · [Automatic SQL migration](./sql-migrations.md) · [Configure a workstation](./computers.md)
