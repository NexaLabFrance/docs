---
title: "Troubleshooting"
---
# Troubleshooting

Start on staging with a fictional account. An expected permission denial is not a defect; don't disable a protection to make it disappear.

| Symptom | Check and safe next step |
| --- | --- |
| Resource not ready / dependency missing | Check OneSync and that oxmysql and ox_target are running; start the selected framework before Nexa. |
| Database unreachable | Check oxmysql's connection locally, the target database name and account grants; do not send the connection URI to support. |
| SQL permission or metadata refusal | Have the database administrator check metadata visibility and required maintenance privileges on the intended schema. Insufficient grants do not mean the database is empty. |
| Interrupted or inconsistent migration | Stop all instances sharing the database, retain sanitized state and work from a matched backup on staging. Do not clear the journal, advance a marker or blindly retry DDL. |
| Framework not recognized / missing character | Check the exact adapter and framework resource, and confirm the player is actually loaded. Do not switch frameworks to escape an identity error. |
| Cannot open a computer | Check station ID, enabled state, bucket, open distance, job/ACE and exclusivity. Confirm expected access with an authorized fictional profile. |
| App missing or permission refused | Check station and global app gates, local installation, organization/resource permissions and actual current session. A denied profile must not gain access. |
| Desktop or NUI does not open | Confirm the resource is ready and came from the compiled FiveM ZIP. Look for an NUI asset error; the Dev Sources ZIP is not a ready-to-run resource. |
| Studio Web will not start / project disappeared | Check Node and the launcher console; keep the exact local origin/port and browser profile. Restore an exported .nexa instead of cleaning IndexedDB first. |
| Package import or SDK invalid | Check the expected .nexa format and validation messages. Executable SDK extensions are not .nexa projects; validate and review their resource and compatibility separately. |
| USB device unavailable or custody uncertain | Check allowed station, actual possession, provider and item; stop transferring until the approved diagnostic reconciles state. |
| Print not collected or write uncertain | Check the authorized printer and existing job receipt before requesting another print. |
| Display blank / control denied | Check active screen, association, control and audience permissions, routing bucket and distances. Do not create repeated screens to bypass a limit. |

## When to ask for support

If the cause remains unclear after the staging checks, use the NexaLab support channel provided with your authorized package. Include versions, time, stage, error code and expected/actual result. Remove player identifiers, private contents and secrets; do not send a raw database dump or complete configuration.
