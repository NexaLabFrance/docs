---
title: Mail and shared mailboxes
description: Configure RP email addresses, mailbox permissions, and document attachments.
sidebar_position: 3
---

Nexa Mail delivers messages between characters and services on your server. It uses addresses such as `accueil@ville.rp` for internal RP mail.

| Setting in `config/server.lua` | Default | Purpose |
| --- | --- | --- |
| `Config.MailDomain` | `ville.rp` | Domain for new profiles. Existing addresses stay in the database. |
| `Config.ServiceMailboxes` | Entry named `accueil` | Maps service IDs to shared mailboxes. |
| `Config.MailImages` | `nexa` → `nexa-pliage.jpg` | Adds a bundled image from `web/dist/mail-images/`. |
| `Config.Limits` | 10 sends/min, 20 recipients, 5 attachments, 140-character subject, 12,000-character body | Controls delivery and message size. See [limits](./applications.md#limites). |

## Set up a shared address

The shipped `accueil` entry already uses `accueil@ville.rp`. Edit the entry as needed or add another with a unique ID and address.

```lua
Config.ServiceMailboxes.accueil = {
    label = 'Accueil de la mairie',
    address = 'accueil@ville.rp',
    enabled = true,
    rules = {
        { type = 'job', name = 'mairie', minGrade = 0, read = true },
        { type = 'job', name = 'mairie', minGrade = 2, send = true, manage = true }
    }
}
```

Replace `mairie` and the grades with your framework's values, then restart Nexa. If the mailbox is already configured through Administration, check the saved settings too.

- `address` is required and becomes immutable after creation.
- `label` names the mailbox in Mail. Optional `enabled` defaults to active.
- `rules` is a list of [access rules](./frameworks.md#regles-dacces). Matching grants accumulate.
- `read` allows reading messages, `send` allows drafts and sending, and `manage` handles folders and operations such as moving messages. Each grant must be set explicitly.

Send a test message as a resident, then check it as a grade 0 employee and send a reply as a grade 2 employee. Attachments refer to a version of a Nexa document. The sender needs access to attach it, and the recipient needs mailbox and document access to read it.
