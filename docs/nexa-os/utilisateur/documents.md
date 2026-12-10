---
title: Organise and share documents
description: Work with folders, revisions, inherited permissions, and the Recycle Bin.
sidebar_position: 2
---

## Create and edit

1. Open **File Explorer**, choose a location you own, and create a folder.
2. Create and name a document in that folder, or start with a template in **Documents**. Save it before closing.
3. Open **Versions** to view earlier revisions. If you have edit access, restoring an earlier revision creates a new revision.
4. If another editor saved first, review the current revision before applying your changes.

Explorer and Desktop show Nexa's virtual files. Nexa Notes has separate storage.

## Share a folder or file

Open **Properties → Sharing**. Choose a character, an enabled job, or an Enterprise organisation. Grant **Read** to allow viewing or **Edit** to allow changes to documents. The owner retains sharing, creation, move, and delete controls for their folder tree.

| Folder share scope | Result |
| --- | --- |
| This folder only | Grants access to the folder itself. |
| Folder and its direct contents | Also grants access to documents directly inside it, including future additions. |
| Folder, subfolders, and contents | Grants access across the whole branch, including future additions. |

The **Security** tab shows effective access. Direct and inherited grants can coexist, and the strongest one applies. When moving a file, check whether it will gain or lose inherited access from its parent.

## Restore deleted items

Move an item to the **Recycle Bin** and use **Restore** to recover it. For a folder, check the descendant count and restore the whole group from its root. If the original parent or name conflicts, choose another allowed location or the root.

:::danger
Permanent deletion requires separate confirmation. A version still referenced by Mail can prevent deletion.
:::
