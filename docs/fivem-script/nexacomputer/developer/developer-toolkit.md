---
title: "Nexa Developer Toolkit"
---

The Toolkit creates, validates and packages **SDK 1 extensions**. An extension contains Lua server code installed by an administrator. It is separate from a Studio project and is not installed from a `.nexa` file.

## Set up the tool

Use **Node.js 22 or later**. In a distribution with a “Nexa Developer Toolkit” folder, open that folder and run `node cli.mjs --help`. The equivalent source entry point is `tools/nexa-sdk/cli.mjs`. To build TypeScript or React, install locked dependencies with `npm ci --prefix deps` in the standalone Toolkit, or `npm ci --prefix web` at the source root. HTML and data do not need Vite.

| Template | Working entry point | Included |
| --- | --- | --- |
| `html` | `web/src/app.js` | Lightweight interface with a test action and Desktop theme. |
| `data` | `web/src/app.js` | Personal storage interface, with notification if requested. Requires `storage.self`. |
| `typescript` | `web/src/app.ts` | Typed action, strict TypeScript checking, then a Vite build. |
| `react` | `web/src/app.tsx` | React starter component, strict TypeScript and Vite. |

## Commands

| Command | Effect |
| --- | --- |
| `create --name … --id … --resource … --author …` | Creates a new project. Its resource name is also its directory name. Options: `--template` (`html`, `typescript`, `data` or `react`), `--description`, `--version`, `--capabilities` (comma-separated), `--into` (existing, non-redirected parent directory other than the filesystem root). |
| `build <project>` | Builds runnable assets under `web/dist/` and synchronizes the declared file list. |
| `validate <project>` | Checks the manifest, paths, assets and compatibility with the local target version. Does not execute Lua or authorize the extension on a server. |
| `preview <project> [--port 0]` | Opens the compiled interface on `127.0.0.1`. Storage, permissions, notifications and actions are simulated. Port 0 selects a free port. |
| `package <project> [--out existing-directory]` | Writes a resource ZIP and its SHA-256 checksum. Creation commands do not overwrite existing projects or archives. |

Packaging uses the Toolkit's supported file list. The built-in checks for known secret patterns are not a content audit. Inspect the archive and code before installing. The preview does not run Lua, contact MariaDB or validate the permissions of a FiveM installation.
