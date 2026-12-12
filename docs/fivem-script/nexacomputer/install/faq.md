---
title: "Frequently asked questions"
---
# Frequently asked questions

**Do I import SQL manually?** Not with the shipped automatic mode on a healthy recognized database. Only the optional manual mode requires the administrator to prepare a compatible schema separately.

**Do I create a database?** Yes. Provision MariaDB and configure oxmysql before starting the resource. Nexa creates or updates the expected schema, not the database account or named database.

**How do I upgrade or restore?** Verify the authorized release hash, stop the instances sharing the database, preserve custom configuration and use a paired backup of resource, SQL and any relevant inventory state. MariaDB DDL is not guaranteed to roll back.

**What frameworks are available?** ESX, QBCore, Qbox and standalone adapters exist. Validate your own combinations and profile mapping on staging; modules can add dependencies.

**How do I add an app or a computer?** Enable an explicitly reviewed workstation and set its allowed list. Use Studio for visual definitions or an approved SDK resource for executable extensions. Publication, activation, grants and station access are separate.

**Can I host Studio Web?** The Hosting package is static HTTPS and private only until redistribution is authorized. It does not need FiveM, MariaDB or a backend. Keep the local edition if you cannot authorize a private host.

**Where are projects saved?** In IndexedDB, scoped to browser profile and exact origin. Export `.nexa` backups before clearing the browser or changing domains. That file does not back up the operational database.

**What do the current limits mean?** No claim of production qualification, public marketplace distribution or a complete ADAGIO application. An app listed in this documentation is not automatically enabled for all characters.

**How do I contact support?** Use the support contact supplied with your authorized NexaLab package and include sanitized version and error information. Do not share secrets or actual player records.
