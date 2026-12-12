---
title: Export, import and publish an application
---

**An export transfers the definition, not server records.** Keep a copy of the definition and a matched data and configuration backup before upgrading.

## Prepare the transfer

1. In Studio Web, validate the project, check permissions, and test pages and actions with fictional data.
2. Export the **`.nexa`** file. Studio selects the required envelope: for example, named relational queries and bindings require **v9**; a project that does not need it is not automatically promoted to v9.
3. Check the file’s SHA-256 and re-import it in a test project or separate browser profile. A hash detects byte differences; it does not authenticate the author or grant permission. An older version should reject a format it cannot read.

## Install on an authorized test instance

1. In **native Studio**, open **Import**, select the package and request validation using the appropriate admin account. Review permissions, workstations and dependencies.
2. Confirm import **as a draft**, then open and explicitly publish the draft for permitted workstations. Importing does not publish or approve any automation.
3. In **Nexa Store**, install the app from an authorized session. Open it, create a fictional record and use another character to check the access restrictions.

Alternative: **Export FiveM ZIP** produces a resource containing the same `.nexa`, a manifest and a predefined adapter. In the test instance, the administrator extracts the app resource without renaming it and adds **its exact name** to `Config.StudioWebPackageResources`. Start `rp_computer` before the application resource, then select the pending package in native Studio and follow the same validation, draft, publication and installation steps. Do not run a third-party executable.

To update an app, retain its stable identifier, increment the version and do not remove or change published fields, collections or states without checking compatibility. Verify old records survive in an isolated test instance before deploying. Recovery means restoring matched backed-up code, configuration and data, not publishing an old version over the current one.
