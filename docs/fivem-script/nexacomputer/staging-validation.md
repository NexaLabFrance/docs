---
title: "Verify a staging installation"
---
# Verify a staging installation

A successful SQL047 startup confirms that the runtime can open its expected schema. It does not show that the entire FiveM installation, framework or inventory provider behaves correctly. Use a disposable staging server before enabling production modules.

| Scenario | What to check | Expected result |
| --- | --- | --- |
| First startup | Start dependencies before the resource; inspect the console. | Check readiness and the reported schema. Do not exercise stations while the schema is blocked. |
| Restart without changes | Stop and start the resource against the same staging database. | It does not replay completed migrations. Previously saved test data remains present. |
| Station permissions | Use an enabled fictional station with two profiles: one entitled to open it and one deliberately excluded. | The entitled profile can open it in the configured range. The excluded profile cannot. |
| Normal session | Open, lock or sign out; close the UI using its controls, then check game input. | Session actions and closing are distinct. Only run this part manually in a permitted FiveM staging environment. |
| Virtual document | Save a fictional document and reopen it after leaving the desktop. | Authorized readers see the saved version; a shortcut or shared workstation does not grant access. |
| Optional modules | Enable one module at a time; test an allowed and denied path and restart. | The rules hold across reconnection. No test provider becomes automatically approved in production. |
| Upgrade or rollback | Restore a paired staging copy of the resource, configuration and databases; coordinate external inventory if used. | Relevant authorization, ownership and state agree after the restore. A SQL-only restore is not a general rollback technique. |

Record the Nexa version, oxmysql version, framework, optional provider, enabled modules, expected results and observed results. Use fictional names and content. For a support ticket, provide the sanitized stage and error code, not a credential, raw server configuration, database dump, or real player record.
