---
title: "Install NexaComputer"
---
# Install NexaComputer

Install NexaComputer from an authorized compiled **FiveM ZIP**; Dev Sources are for development, not installation. Start on a staging server and leave production files untouched until the checks pass.

1. Match the archive SHA-256 to its approved manifest. On Windows: `Get-FileHash -Algorithm SHA256 -LiteralPath 'your-authorized.zip'`.
2. Extract into a clean folder and keep the structure intact. Place the compiled `nexa-computer` resource in the staging resources folder. Do not copy the files over an existing production installation without a backup.
3. Set up OneSync, `oxmysql` and `ox_target`. Install your framework first if using ESX, QBCore or Qbox. Start any prerequisites of these resources as documented by their maintainers.
4. Create an empty MariaDB database on staging and a suitable account, then configure the connection in **oxmysql**, privately. NexaComputer does not provision this database or create SQL accounts.
5. Review `config/server.lua`, `config/stations.lua` and the optional module files. Enable at least one workstation deliberately. Check which characters and apps it allows; leave QuickTest disabled in production.
6. Start the dependency resources and your framework, where applicable, before `nexa-computer`. With the default automatic SQL mode, do **not** pre-import every migration into MariaDB.
7. Read the console. Wait for schema SQL047 and the ready status. If startup blocks, follow the SQL troubleshooting procedure instead of changing migration markers.
8. On your staging FiveM server, join with a fictional test profile and open the configured workstation. Test an allowed profile and a denied one. Workstation checks still apply to QuickTest.

The documentation and the isolated tests do not constitute an acceptance test in FiveM. Keep the staging configuration and SQL dump paired when upgrading or reverting.

## Related guides

[Automatic SQL migration](./sql-migrations.md) · [Configure a workstation](./computers.md)
