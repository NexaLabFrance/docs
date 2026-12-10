---
title: Administer Nexa OS
sidebar_label: Administration
description: Assign ACE roles, manage stations and apps, and understand saved configuration overrides.
sidebar_position: 1
---

## Assign roles {/* #attribuer-les-roles */}

| Role | Setting in `config/server.lua` | Access |
| --- | --- | --- |
| Nexa administrator | `Config.AdminAce` defaults to `rpcomputer.admin` | Administration, Developer, Extensions, organisation management, and Studio project oversight. |
| Studio creator | Optional `Config.StudioAce`; commented out by default | Can create and publish projects they own. To enable it, uncomment `Config.StudioAce = 'rpcomputer.studio'`. |
| User | No Nexa ACE by default | Only stations, apps, and data allowed for that character. |

Add ACE and group membership rules to `server.cfg`. Replace the placeholder identifier with the intended account.

```bash
add_ace group.admin rpcomputer.admin allow
add_ace group.nexa_studio rpcomputer.studio allow
# Add the intended account to the creator group.
add_principal identifier.license:ACCOUNT_IDENTIFIER group.nexa_studio
```

Restart Nexa if you changed its Lua settings. Open **Administration** from **Start** at an authorised station. Test both an administrator and a Studio creator to confirm their respective access.

## Manage and audit

| Tool | Purpose |
| --- | --- |
| Workstations | Enable or disable a declared station, change its rule, choose apps and app access, and select a browser profile. Edit [`config/stations.lua`](../configuration/ordinateurs.md) for coordinates, model, or bucket. |
| Browser policies | Override global or per-profile host lists and modes. Set embeddable origins in the Lua configuration. |
| Service mailboxes | Change the label, active status, or grants of a declared mailbox. Its created address is immutable. |
| Apps | Manage declarative app listings and publishing. Use Nexa Studio for Studio project versions. |
| Admin log | Find the actor, action, target, version, and date. Enterprise also has an organisation log. |
| Extension Manager and Update Center | Toggle declared modules and inspect the configured version catalogue and SQL schema history. Apply changes on the server. |
| Security Center and Nexa Developer | Inspect activity and SDK capabilities, validate manifests, or configure and test Fouine providers. |

## Configuration precedence {/* #priorite-des-reglages */}

- Saved station changes override editable fields from Lua. Station app rules can merge by ID.
- Browser overrides replace allowed global or profile fields. A profile can inherit the global value.
- A saved service mailbox or managed app definition takes precedence for that ID.
- Saved Fouine settings take precedence. Keys stay in server convars.
- Character preferences override desktop defaults, and declarative extension state persists.

If concurrent edits cause a conflict, reload the entry and apply your change to the current revision. Check workstation, application, and document access separately with accounts that should and should not have access.
