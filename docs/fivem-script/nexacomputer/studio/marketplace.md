---
title: Nexa Store and the Marketplace catalogue
---

Nexa Store shows the applications actually available to your character. You can browse listings, install or uninstall permitted applications and find them in your library. Release notes are shown when they match the currently available version.

**Install** activates an application for your character. It does not download code, start a resource or grant additional rights. Uninstalling an application does not automatically delete its storage.

| Type | How it gets into the catalogue |
|---|---|
| Built-in application | An administrator makes it available in the Nexa configuration. |
| Studio application | An administrator imports and validates the package, then publishes the draft. |
| SDK extension | An administrator deploys the resource locally and approves it in Extension Manager with explicitly permitted capabilities. |

## Manage listings

From a normal session with the administration ACE, open **Extension Manager → Catalogue administration**. Check the application identity and owner, then configure its summary, category, declared publisher, ordering, visibility and notes. The declared publisher is not a verified identity. An optional organization limits visibility and activation to actual members; this does not replace native permissions or the extension’s capability restrictions.

For screenshots, use fictional images you have rights to use, placed locally in `rp_computer/marketplace-media/` and mapped to the application in `Config.MarketplaceMedia`. The catalogue accepts up to three PNG/JPEG files per listing, each no larger than 100 KiB and 1600 × 1200, with alt text. Listings do not accept remote image URLs or direct file uploads.

Purchases, community publishing and downloading remote resources are not part of this release. After configuring a listing, check it with a permitted character and another who should not see it.
