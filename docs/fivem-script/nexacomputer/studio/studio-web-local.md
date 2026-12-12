---
title: "Run Studio Web locally"
---
# Run Studio Web locally

## On your Windows PC

1. Extract the entire **Nexa Studio Web** folder from the FiveM ZIP, outside `resources`, including its `web` subfolder.
2. Install Node.js **22.12 or later within the 22 branch**, or **24**. Other branches do not satisfy the launcher’s version check.
3. Double-click `Lancer-Nexa-Studio-Web.bat`. If the browser does not open, go to `http://127.0.0.1:4173/studio-web.html`. The server only listens on your computer and does not need FiveM, MariaDB or an account.
4. If the port is in use, close only your previous Studio launcher, or run `node studio-serve.mjs 4174 web` from the extracted folder. Close the launcher when you are done.

Projects are stored in **IndexedDB** for the browser profile and origin (scheme, hostname and port). Changing from `127.0.0.1` to `localhost`, switching port or using a different profile may show an empty workspace without deleting your projects. Return to the previous origin and export projects before changing URL, clearing browser data or moving your work.
