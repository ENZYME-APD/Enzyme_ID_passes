# Handover: Enzyme ID Passes

Context for anyone (person or AI assistant) picking up work on this plugin. Last updated 28 Dec 2026.

## Status
- **Live version:** 0.2.2 on the Rhino Package Manager (`EnzymeIDPasses`) and on GitHub Releases.
- **Nothing in progress.** No open issues.
- This repo is the **template** the other Enzyme Rhino plugins were built from: project layout, `.csproj` targets and `release.yml`.

| Date | Version | Change |
|---|---|---|
| 5 Nov 2026 | 0.2.2 | Left-aligned section headers, responsive narrow panel, short labels with tooltips |
| 5 Nov 2026 | 0.2.1 | Panel layout fixes |
| 4 Nov 2026 | 0.2.0 | Rhino plugin + script for ID, normals and viewport passes; CI releases and Yak publishing |

## What it is
It exports Material, Object and Layer ID passes, a world-space normals pass and a standard viewport capture for every saved Named View. Every pass lines up pixel for pixel with renders at the same resolution. A legend sheet (PNG + CSV/JSON) shows each ID colour next to its material texture. Commands: `EnzymeIDPasses` (panel), `EnzymeIDPassesExport` (scriptable, uses the panel's saved settings). `script/EnzymeIDPasses.py` is a no-install script version of the same tool.

## Code map
| Path | Role |
|---|---|
| `plugin/EnzymeIDPasses.csproj` | net7.0 + net48, RhinoCommon 8.0.23304.9001, `<Version>` |
| `plugin/EnzymeIDPassesPlugin.cs` | Plugin, panel registration, saved export settings |
| `plugin/EnzymeIDPassesCommand.cs` | Panel and export commands |
| `plugin/Core/IdPassCore.cs` | Exporter and `IdOverrideConduit` (the temporary display override) |
| `plugin/Core/LegendSheet.cs` | Legend PNG / CSV / JSON |
| `plugin/UI/IdPassPanel.cs` | The panel (Eto) |
| `script/EnzymeIDPasses.py` | Standalone script (installs numpy on first run); included in GitHub Releases |
| `plugin/Properties/AssemblyInfo.cs` | Plug-in GUID `de10317c-cb0f-43c5-8883-53d4d788bf4d`: never change it |

## Design decisions to keep
- ID colours are drawn through a display conduit, so the document's materials and layers are never modified.
- "Clean edges" snaps anti-aliased pixels to the exact ID colours so magic-wand selections are exact.
- The panel layout was tuned for narrow docked panels on Mac (0.2.1–0.2.2): check it on Mac after any UI change.

## Known limitations (from the README)
- Per-face (sub-object) materials take the object's main material.
- Clipping planes and section views are not handled yet.
- Legend thumbnails use the diffuse / PBR base-colour bitmap; procedural textures show their base colour.

## Open items
- [ ] Handle clipping planes and section views.
- [ ] Test on Rhino 9 and on Windows.

## Shared workflow for Enzyme Rhino plugins
- **Repos:** public, MIT, under ENZYME-APD. Each was created empty on GitHub and then filled from this repo's template. Published as "Enzyme Digital Solutions".
- **Build:** .NET 8 SDK, `dotnet build plugin/<Name>.csproj -c Release` → `plugin/bin/Release/{net48,net7.0}/<Name>.rhp`. net7.0 is for Rhino 8/9 on Mac and Windows' default runtime; net48 for Windows Rhino set to .NET Framework.
- **Release:** bump `version:` in `yak/manifest.yml` **and** `<Version>` in the `.csproj`, push to `main`. `.github/workflows/release.yml` (windows-latest) builds both targets, packs the `.yak` (yak 0.15.1), creates a GitHub Release if that version has none, and publishes to the Rhino package server. A version already on the server is skipped.
- **Yak token:** organisation secret `YAK_TOKEN` on ENZYME-APD, shared by all plugin repos. To renew: `"/Applications/Rhino 8.app/Contents/Resources/bin/yak" login --ci` (quotes needed: the path has a space), then paste the token into the organisation secret. Never paste it into a chat or a file.
- **Check what's live:** `https://yak.rhino3d.com/packages/<PackageName>` returns the current version as JSON.
- **AI sessions in the cloud:** can build, commit, push and read workflow results through the GitHub REST API (GraphQL and Actions secrets are blocked). They can't run Rhino, so every change must be tested in Rhino by a person before a release is announced.
- **Conventions:** title "Enzyme <Name>", Yak package and assembly `Enzyme<Name>`, commands prefixed `Enzyme…`, README with Features, Install, Usage, Build, Releasing.

| Plugin | Repo | Live (28 Dec 2026) |
|---|---|---|
| Enzyme Quick Layers | [Enzyme-Quick-Layers](https://github.com/ENZYME-APD/Enzyme-Quick-Layers) | 0.2.0 |
| Enzyme Clipping Manager | [Enzyme-Clipping-Manager](https://github.com/ENZYME-APD/Enzyme-Clipping-Manager) | 0.1.0-beta.8 |
| Enzyme Align View | [Enzyme-Align-View](https://github.com/ENZYME-APD/Enzyme-Align-View) | 0.1.1 |
| Enzyme ID Passes | [Enzyme_ID_passes](https://github.com/ENZYME-APD/Enzyme_ID_passes) | 0.2.2 |
| UserText DB | [UserTextDB](https://github.com/ENZYME-APD/UserTextDB) | 1.2.0-beta (package `RhinoUserTextDatabase`; older setup with manual releases, see its HANDOVER.md) |
