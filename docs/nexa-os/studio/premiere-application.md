---
title: Build a request form in Nexa Studio
sidebar_label: Nexa Studio
description: Create, test, and publish an app using the editor included in Nexa OS.
sidebar_position: 1
---

Build a town hall request form using **Nexa Studio**, the editor available from the desktop. Residents will submit requests and authorised staff will move each request through its workflow.

## Create the app and form

1. On a staging server, open **Start → Nexa Studio** with a character who has the [Studio role](../administration/gestion.md#attribuer-les-roles).
2. Choose **New project** and start from the citizen requests template (**Demandes citoyennes**), or choose a blank project.
3. Name the app **Administrative requests**, pick an icon and category, and set version `1.0.0`. Keep the generated `studio_` ID for future versions.
4. Add a heading and instructions to the first page. Add a second page with office hours or a link to `rp://mairie`. Select a component to change its contents and reposition it.
5. Add or edit the primary form. For example, collect a required `subject` text field, a long-text `reason`, and a `category` choice. The primary collection is `main`. Add collections only if you need separate records with different fields.

## Set access and workflow

Select `mairie_accueil` and your staff station in **Permissions**. Leave access public for residents. Give processing access to job `mairie` from grade 2, or use a staff-only ACE if you run Standalone. Processing access also permits editing and deleting requests.

| Status ID | Display name | Transition |
| --- | --- | --- |
| `recue` | Received | Staff can move the request to In progress. |
| `en_cours` | In progress | Staff can mark the request Completed. |
| `traitee` | Completed | Final state for this flow. |

Put **Received** first so new requests start there. A transition can require an additional job, grade, or ACE check. Enable the status notification if the applicant should be notified.

## Preview, publish, and install

1. Save a draft and use **Preview** to check navigation and form fields with fictional data.
2. Publish from Studio. As a resident, use a selected station to [install the app in Nexa Store](../utilisateur/enterprise-store.md#installer-une-application).
3. Submit a request and confirm the resident can review it without gaining staff access.
4. As an authorised employee, install the app and change the request status. Reopen it as the resident and check the new status and notification.
5. Reconnect and restart Nexa to confirm persistence. Check a third character without processing access.

Unpublishing removes the catalogue entry and keeps its records. Use **Versions** to inspect earlier definitions. Keep status and collection IDs stable once records use them. The editor uses Nexa's built-in components, actions, and permissions.
