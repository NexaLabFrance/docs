---
title: "Host Studio Web privately"
---
# Host Studio Web privately

**The Studio Web Hosting archive is a private technical candidate.** Do not deploy it publicly or redistribute it without confirmed rights. Private hosting also requires appropriate authorization: verify both rights and restricted access before uploading any files. The ZIP does not deploy a site.

- Verify SHA-256 and extract the Hosting ZIP. For this ZIP only, `index.html` and `assets/` are at the static output root. Do not confuse them with `web/studio-web.html` and the launcher in the FiveM ZIP.
- On an authorized, access-controlled HTTPS host, keep relative URLs, correct JavaScript/CSS MIME types and the bundled notices. No host-side Studio build, secrets or API are required. Verify that the main domain, preview domain and direct asset URLs are not public before use.
- Conditional example: the [Cloudflare Pages Direct Upload documentation](https://developers.cloudflare.com/pages/get-started/direct-upload/) describes uploading prebuilt static files. The dashboard accepts a ZIP or folder; Wrangler requires a folder. A Direct Upload project cannot later switch to Git integration. Cloudflare now recommends Workers Static Assets for new CLI-driven static sites. These options alone do not guarantee private access.
- Once authorized, test with a fictional project: refresh the page, reopen the project, export the `.nexa` and reimport it in a fresh browser profile.

Hosted Studio still stores projects in browser IndexedDB. It does not provide synchronization, hosting-side backups, or a connection to FiveM or MariaDB. Exporting does not install an application on a server or grant access.

**SHA-256 : Nexa Studio Web 3.3.0 - Hosting.zip**

```text
2c94aeaf9f3c3bcce41ff0908b20995eb0578be50c23ebe4f540130c07c1d027
```
