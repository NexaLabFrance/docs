---
title: Browser and Fouine
description: Publish internal RP pages and configure HTTPS browsing and external search.
sidebar_position: 4
---

Internal pages use `rp://` and render from server configuration. External sites use HTTPS. Fouine searches internal pages and accessible apps and can also return web results when enabled.

## Publish an RP page

Add an entry to `Config.RpPages` in `config/content.lua`, restart Nexa, then visit `rp://bibliotheque`.

```lua
bibliotheque = {
    title = 'Bibliothèque municipale',
    summary = 'Horaires et contact',
    allowedProfiles = { 'public', 'equipe' },
    blocks = {
        { type = 'heading', text = 'Horaires' },
        { type = 'text', text = 'Accueil du lundi au vendredi.' },
        { type = 'link', text = 'Retour à la mairie', address = 'rp://mairie' }
    }
},
```

Nexa ships `mairie` and `annuaire`. Each page has a `title`, `summary`, and `blocks` list. Blocks are `heading`, `text`, or `link` and take `text`. Links also take an `address`. Optional `allowedProfiles` restricts the page to the listed browser profile IDs.

## Configure web browsing

Edit `Config.Browser` in `config/server.lua`.

| Field | Shipped setting | Purpose |
| --- | --- | --- |
| `ExternalEnabled` | `false` | Enables HTTPS browsing. |
| `Mode` | `allowlist` | `local_only` allows RP pages only. `allowlist` requires a matching allowed host. `denylist` uses blocks and the remaining policies. |
| `AllowHosts` | `ville.example`, `*.ville.example` | Allowed hosts. The wildcard matches subdomains. |
| `DenyHosts` | `admin.ville.example` | Blocks a host even if allowed elsewhere. |
| `EmbeddableOrigins` | `https://ville.example`, `https://intranet.ville.example`, `https://admin.ville.example` | Exact HTTPS origins allowed for embedding, without paths or wildcards. |
| `Profiles` | `public` allows `ville.example`; `equipe` adds `intranet.ville.example` | Per-station policy. Global restrictions still apply. |
| `GoogleSearchPage` | Unset | Optional hosted Programmable Search page on an embeddable origin, with a path and no query or fragment. |

Set your own host names and restart Nexa. Administration may store browser policy overrides. A site's `Content-Security-Policy` or `X-Frame-Options` can prevent embedding. Configure headers only for sites you control.

## Configure Fouine {/* #configurer-fouine */}

Set `Config.Fouine` in `config/platform.lua` and restart. A saved Nexa Developer configuration takes precedence.

| Field | Default | Purpose |
| --- | --- | --- |
| `enabled` | `false` | Enables web providers when the browser policy allows them. Internal search remains available. |
| `primary`, `fallback` | `brave`, `internal` | Provider order. Options are `internal`, `brave`, and `google`. |
| `externalPerMinute` | `20` | Server-wide requests per minute (1–100). |
| `externalPerDay` | `200` | Server-wide requests per day (1–50,000). |
| `resultHosts` | `{}` | Optional host allowlist for results. The browser policy still applies. |

The internal index runs on your server. Brave requires a Web Search API subscription. Google requires compatible Custom Search JSON API access, a key, and a search engine ID. The hosted `GoogleSearchPage` setting and the native Google provider are separate.

```bash
# Set only the values required by your provider.
set nexa_fouine_brave_key "BRAVE_KEY"
set nexa_fouine_google_key "GOOGLE_KEY"
set nexa_fouine_google_cx "GOOGLE_SEARCH_ENGINE_ID"
```

:::warning
Use private server convars with `set`. Web queries go to the selected provider. Use the internal index for private RP content.
:::
