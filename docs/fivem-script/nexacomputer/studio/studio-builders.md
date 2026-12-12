---
title: Build an application in Nexa Studio
---

Studio separates presentation, data, actions and permissions. Start with a fictional project and check each layer before importing a definition into a server.

| Builder | What you configure |
|---|---|
| **Interface** | Pages and their hierarchy, containers, text, buttons, forms, tables and charts. Select a block and set its style and source in the inspector. A text table is not a data-bound table. |
| **Data** | Tables and typed fields, constraints, relationships, views and declarative queries. Choose which view to bind to a component; a historical project can keep its classic data model. |
| **Workflows** | Classic workflow or visual graph: trigger, variables, conditions, actions and error branches. The graph does not accept arbitrary code or SQL. |
| **Permissions** | Roles, app access rules, pages, components and permitted data operations. The server also checks the workstation, character, installation and data scope. |

## Separate presentation from data

In **Data**, create a table and at least one view. In **Interface**, add a form and a table bound to the view. Choose the table and fields in the inspector. Test with fictional records. If you reuse the same card on several pages, use a synchronized component. Editing its shared definition can update its instances, so preview each instance and its overrides before publishing.

In **Data → Relational queries**, pick a starting table, direct or related fields, filters, sorts and measures. Results on a multiple relationship are treated as multiple values or a count, not a single scalar. To require two conditions on the *same* related row, use a correlated existence filter. Connect the result to a table or chart in **Interface**. Queries have limits and may be refused if they are too broad. Do not assume an advanced query is available to an autonomous workflow; use a compatible classic view for that case.

## Test actions and denials

In **Workflows → Graph**, connect a trigger to a button or an explicitly configured form. Link continuation and error ports, then configure each action’s fields. For writes that must succeed or fail together, use a supported transaction block rather than separate writes. Post-commit side effects require an approved server route and permissions; do not rely on a hidden button for security.

Test the normal path, errors, unauthorized roles and an empty data set. **Debugging** and **Preview** use fictional local data and do not test server permissions or writes. After publishing to an authorized test instance, check permissions by role, organization, row and field. An applicable explicit denial takes priority over an allow; seeing a page does not grant access to all its data.
