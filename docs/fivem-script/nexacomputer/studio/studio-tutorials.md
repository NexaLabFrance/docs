---
title: "Five no-code exercises"
---
# Five no-code exercises

Use fictitious sample data in Studio Web. Builder names below refer to its editors. A local preview is not a server session or a database commit.

1. **Personal notes.** Add a page called Notes in Interface, place a text component for the heading, and create a Notes table in Data with Title and Content text fields. Add two sample records. Bind a list or table to Notes and confirm that the labels and sample record values match in Preview. Export, then import into a separate browser profile to exercise a backup.
2. **Vehicle register.** Create Vehicles with a registration field and a status. Create Services as a separate table, then add a relation from Vehicles to Services to avoid copying the service name. Use Query Builder to select the registration, status and related service label. Save the query and use it in a table. Filter to vehicles at the garage and sort by registration; verify two vehicles of different status.
3. **Task tracking.** Create Tasks with a due date and a status. Save a view sorted by due date, and bind it to a list. Add a form for permitted fields and use sample data in Preview. Use a simple click action or form transaction only when it is offered by the builder and separately authorized on the server. An expected stale-record refusal is not a broken interface.
4. **Organization permissions.** Create a limited organizational project and separate readers from editors in Policies. Bind an organizational table to an authorized view, then use preview personas to compare the two roles. After draft import to staging, repeat with real roleplay profiles and a deliberately excluded profile. UI hiding is not authorization; verify server read and write policies.
5. **Approved workflow.** Build a manual practice workflow first: for a permitted input, add a condition and branch to a local sample record result; branch separately for failure. Step through both cases. If moving to a server-approved plan, choose an exposed trigger and configure only supported blocks. Validate the package and ask the authorized administrator to review the plan, route, permissions and schedule before enabling it. An export includes definitions, not service approvals.

Do not enter real records in the test dataset, treat simulator notices as sent mail, or use your production database to validate a tutorial.
