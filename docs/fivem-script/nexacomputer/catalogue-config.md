---
title: "Local catalogue and RP content"
---
# Local catalogue and RP content

For a notice board or a fictional directory, use the built-in content definitions in `config/content.lua`; an external resource or SDK app is not required for these simple cases. Add entries to the existing tables rather than replacing them during an upgrade.

| Table | Entries and fields | Shipped example/default |
| --- | --- | --- |
| `Config.RpPages` | Map of page IDs; each entry has `title`, `summary` and a list of `blocks`. The shipped pages show text, headings and links to `rp://` pages. | Two fictional municipal pages |
| `Config.DocumentTemplates` | List of templates with `id`, `title` and `lines`. Text content only in this example. | One administrative request template |
| `Config.Applications` | Map of declared app IDs. The simple entries expose `name`, `icon`, `model`, `body`, `published`, `stations`, and `entries` for directories. | A directory and an information page; both published, with demo station restrictions |

After provisioning an enabled fictional station with ID `archives_accueil`, a plain notice can be declared like this:

```lua
Config.Applications.archives_horaires = {
  name = 'Archive desk hours',
  icon = 'building',
  model = 'page',
  body = 'Visit the RP archive desk for this week’s fictional opening hours.',
  published = true,
  stations = { 'archives_accueil' }
}
```

Include the app ID on the intended station and apply the station's access rules. Test discovery with one profile that is allowed and one that is not. Project publication or a catalogue card does not replace station authorization.

## Platform settings

`config/platform.lua` keeps the optional local platform surface separate:

| Setting | Shipped value | Role |
| --- | --- | --- |
| `Config.Modules` | A declarative municipal information example | Associates a declared module with one existing managed app. Review manifest version, descriptive fields, app ID, compatibility and declared dependencies before activation. A declaration does not download or run external code. |
| `Config.Releases` | Empty table | Optional display catalogue, maintained by the server operator; it does not install an advertised version. |
| `Config.Fouine.enabled` | `false` | External web search opt-in. RP search remains separate. |
| `Config.Fouine.primary / fallback` | `brave / internal` | Provider choices accepted by the validator: `internal`, `brave`, `google`. External providers need the corresponding server-side configuration. |
| `Config.Fouine.externalPerMinute / externalPerDay` | `20 / 200` | Validated integer budgets, respectively 1–100 and 1–50,000. |
| `Config.Fouine.resultHosts` | Empty table | Optional restriction on result hosts; accepts up to 50 entries. It does not override the browser’s external access rules or a site’s frame policy. |
| `Config.MarketplaceMedia` | Empty table | Approved static app images associated by app ID. Use only material authorized for distribution, without private data. |
| `Config.MarketplaceHighlights` | Example promotion for Nexa Intelligence | Local presentation only, effective for accessible apps. Promotion does not enable a module or grant access. |

Provider credentials belong in server-only configuration, never in the browser, public docs, package examples or support screenshots. When testing an advertised link, distinguish an available search result from a site that accepts embedding.

## Related guides

[Nexa Store and the Marketplace catalogue](./studio/marketplace.md) · [Configure a workstation](./install/computers.md) · [Fouine and Browser](./apps/browser.md)
