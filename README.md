<p align="center">
  <img src="docs/images/logo.png" width="112" alt="Switchport Diagram Builder icon">
</p>

<h1 align="center">Switchport Diagram Builder</h1>

<p align="center"><b>Turn supported switch configurations into physical port maps and readable VLAN reports.</b></p>

<p align="center">
  <a href="https://github.com/TechSavageWorks/SwitchPort_Diagram_Builder/releases/latest"><img src="https://img.shields.io/github/v/release/TechSavageWorks/SwitchPort_Diagram_Builder?label=latest&color=1765c5" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0b1f43" alt="Windows 10 and 11, 64-bit">
  <img src="https://img.shields.io/badge/runtime-WebView2-0b1f43" alt="Needs the Microsoft Edge WebView2 Runtime">
  <img src="https://img.shields.io/badge/.NET-8%20self--contained-0b1f43" alt=".NET 8, self-contained">
</p>

<p align="center">
  <a href="#download">Download</a> · <a href="#getting-started">Get started</a> · <a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#updates-and-settings">Updates</a> · <a href="#development">Development</a>
</p>

<p align="center">
  <img src="docs/images/hero.png" width="900" alt="Switchport Diagram Builder main window">
</p>

## Features

Switchport Diagram Builder is for network technicians who need accurate, printable port maps and VLAN reports from saved switch and firewall configurations.

<table>
  <tr>
    <td width="33%" valign="top"><h3>🔌 Port maps</h3>Physical device layouts with proportional RJ45 and optical connectors and VLAN keys.</td>
    <td width="33%" valign="top"><h3>🎨 VLANs at a glance</h3>Native fills, tagged circles and voice diamonds in configuration-aware colors.</td>
    <td width="33%" valign="top"><h3>🗂️ Workspaces</h3>Many configurations, in your order, sharing sheets, colors and one VLAN legend.</td>
  </tr>
  <tr>
    <td valign="top"><h3>🧩 Modules</h3>Pick installed modules per slot for supported switches, stack members and chassis.</td>
    <td valign="top"><h3>📡 Supplementary evidence</h3>Drop Auvik reports and CLI output to add observed details without overriding config.</td>
    <td valign="top"><h3>📄 Report package</h3>PDF, 300 DPI PNG, CSV, JSON, a technician summary and a validation report.</td>
  </tr>
</table>

### Diagrams and reports

- **Map physical ports:** generate device layouts with proportional RJ45 and optical connectors, member/chassis/module identity and VLAN keys.
- **Read VLAN membership at a glance:** native VLAN fills, tagged-VLAN circles and voice-VLAN diamonds use configuration-aware colors.
- **Keep the complete inventory:** PDF tables retain full tagged-VLAN lists, with wrapped cells and continuation pages for long rows.
- **Export a report package:** choose US Letter, Legal, Tabloid/Ledger, A5, A4, A3 or A2 in portrait or landscape, with real PDF page dimensions, 300 DPI PNG, CSV, JSON, a technician summary and a validation report. A4 landscape remains the default. Port numbers are printed above top-row sockets and below bottom-row sockets rather than inside their VLAN-colored faces.

### Configurations and hardware

- **Share one sheet:** place switches from different configurations together on selected-paper sheets in workspace order, with shared VLAN/LAG colors, one combined VLAN legend and exact-sheet previews.
- **Organize multiple configurations:** add files or pasted snapshots, drag to reorder (or use up/down), and keep each diagram's model/device details independent.
- **Choose installed modules:** compatible per-slot module selectors supply missing expansion-card inventory for supported switches, stack members and chassis. Automatic detection remains available.
- **Import FortiGate 200G/201G backups (1.18.5):** recognize FortiOS configuration-version model identifiers and render the verified 30-port front panel, with independent RJ45, 5GE, SFP+, SFP, HA and management sockets. VLAN subinterfaces retain their tagged parent connections, and routed interfaces do not invent a native VLAN.
- **Auto-detect supplementary network evidence (1.18.4):** drag and drop Auvik .xlsx reports or switch/firewall show, display and get command output alongside configurations; matching devices receive their own observed interface, neighbor, routing and DHCP/relay details. Observed fields never override VLAN, LAG, module, administrative or physical geometry configuration.

## Screenshots

Current application output generated from fictional switch configurations.

<table>
  <tr>
    <td width="50%" align="center"><b>Port map of a five-member stack: native, tagged and voice VLANs, LAGs and the VLAN key</b><br><img src="docs/images/port-map-stack.png" alt="Port map sheet for a five-member switch stack"></td>
    <td width="50%" align="center"><b>Modular chassis with per-slot modules and VLAN membership</b><br><img src="docs/images/port-map-chassis.png" alt="Port map sheet for a modular chassis switch"></td>
  </tr>
  <tr>
    <td align="center"><b>Paste a configuration into the workspace</b><br><img src="docs/images/paste-configuration.png" alt="Paste a configuration into the workspace"></td>
    <td align="center"><b>Import Auvik reports or saved CLI outputs alongside a configuration</b><br><img src="docs/images/supplementary-data.png" alt="Supplementary data dialog with fictional Auvik and command captures"></td>
  </tr>
</table>

<details>
<summary><b>More screenshots</b></summary>

<table>
  <tr>
    <td width="50%" align="center"><b>Eight-member stack on one sheet</b><br><img src="docs/images/port-map-large-stack.png" alt="Port map sheet for an eight-member switch stack"></td>
    <td width="50%" align="center"><b>Port inventory table with full tagged-VLAN lists</b><br><img src="docs/images/port-inventory.png" alt="Port inventory table page"></td>
  </tr>
  <tr>
    <td align="center"><b>Validation warning kept visible beside valid configurations</b><br><img src="docs/images/validation-warning.png" alt="Validation warning kept visible beside valid configurations"></td>
    <td align="center"><b>Workspace output name and shared-sheet report title</b><br><img src="docs/images/workspace-name.png" alt="Workspace output name and shared-sheet report title"></td>
  </tr>
  <tr>
    <td align="center"><b>Per-slot module selection</b><br><img src="docs/images/device-details.png" alt="Per-slot module selection"></td>
    <td align="center"><b>Independent details for each stack member</b><br><img src="docs/images/stack-device-details.png" alt="Independent details for each stack member"></td>
  </tr>
  <tr>
    <td align="center"><b>Application updates</b><br><img src="docs/images/updates.png" alt="Application updates"></td>
    <td></td>
  </tr>
</table>
</details>

## Download

<p>
  <a href="https://github.com/TechSavageWorks/SwitchPort_Diagram_Builder/releases/latest"><b>⬇️ Get the latest release</b></a> · <a href="https://github.com/TechSavageWorks/SwitchPort_Diagram_Builder/releases">All releases</a>
</p>

| File | What it is |
| --- | --- |
| `SwitchportDiagramBuilder.exe` | The app as a single self-contained Windows x64 executable. |
| `Switchport-Diagram-Builder-<version>-Windows-x64.zip` | Portable ZIP: the executable, `READ_ME.txt`, `UPDATE_INFO.txt` and an inner `SHA256SUMS.txt`. Extract before launching. |
| `update-manifest.json` | The manifest the built-in updater reads (package and executable sizes and SHA-256 values). |
| `SHA256SUMS.txt` | SHA-256 hashes for the release files. |

## Requirements

| Requirement | Details |
| --- | --- |
| Operating system | Windows 10 or 11, 64-bit x64 |
| Runtime | Microsoft Edge WebView2 Runtime; no separate .NET installation for published builds |
| Configuration input | Supported HPE/Aruba, Cisco IOS/IOS XE, documented MikroTik RouterOS and FortiGate 200G/201G FortiOS configuration backups |
| Coverage | Model, syntax and export-format support are bounded; check the guides below before relying on a diagram |

> **Validate before sharing:** a researched model is not automatically a supported layout. Typing a model name does not bypass physical-layout validation. Unknown hardware, conflicting identity or layouts beyond readable A4 capacity can block export rather than silently omit information.

See [FortiOS support](docs/FORTIOS_SUPPORT.md), [hardware coverage](Source/SUPPORT_COVERAGE.md), [module support and compatibility](docs/MODULE_SUPPORT.md), [Cisco module references](docs/CISCO_MODULE_REFERENCES.md), [Cisco support and inventory limits](docs/CISCO_SUPPORT.md), [MikroTik support](Source/MIKROTIK_SUPPORT.md), [layout rules](Source/LAYOUT_SIZING.md) and [color selection](Source/COLOR_SELECTION.md).

The [complete model/module catalog](Source/ALL_MODELS_MODULES.csv) lists all 451 recorded identities, including 279 selectable switch/chassis models, 75 compatible module PIDs and 97 entries awaiting verified layouts. Version 1.18.0 corrects physical port rows, bank spacing and module positions across supported hardware. See the [manufacturer reference audit](docs/PHYSICAL_POSITION_AUDIT.md) and [catalog research and limits](docs/CATALOG_REFRESH.md).

## Getting started

1. Open [the latest release](https://github.com/TechSavageWorks/SwitchPort_Diagram_Builder/releases/latest). Download **`SwitchportDiagramBuilder.exe`** or extract the **Windows x64 ZIP**.
2. Launch the executable from a writable local folder. **Microsoft Edge WebView2 Runtime** must be installed.
3. Choose one or more saved configurations, drop files into the window, or use **Paste new → Add configuration**. Imports add items; duplicate names stay separate.
4. Select a configuration in the workspace. Open **Device details**, leave its model empty for automatic detection, or supply an exact supported SKU when hardware identity is missing. Choose installed modules from the compatible dropdown for each available slot. Leave a slot automatic to use the configuration; unconfirmed hardware stays labeled. Each item retains its own member/module details.
5. Set shared output-folder/logo preferences and the selected switch's **Device details**, then choose **Build selected** or **Build all**.
6. Use **Open chart** and **Open output folder** to see the latest successful project, regardless of which configuration is selected.

Reports are saved in a child folder named for the switch hostname or identified model. Repeated exports create numbered folders rather than replacing earlier results.

## How to use

- **Build:** **Build selected** exports the selected configuration; **Build all** exports every configuration. **Build all configurations / Shared sheets** (on by default) puts several complete switch diagrams on each sheet in list order.
- **Results:** **Open chart** opens the first project PNG in the image viewer, **Open PDF** opens the PDF, **Open output folder** and **Copy** follow the latest successful project. **Sheets…** previews multi-sheet output; **Open PNG** opens the displayed page.
- **Order:** drag list items or use **Move up / Move down**. **Undo** restores a removed item or a **Clear all**.
- **Save:** **Save workspace** writes a versioned `.spworkspace.json`; **Name…** sets an optional output label and report title.
- **Paper:** in Diagram settings choose **Paper size** and **Orientation**; save the workspace to keep the choice.
- **Supplementary data:** drop Auvik `.xlsx` reports or CLI captures into the window, or use **Add report or command file** / **Paste show output** in the Supplementary data dialog.

| Output | Purpose |
| --- | --- |
| `wall-chart.png`, `a4-one-page.png` | Default A4 landscape port maps at 300 DPI; the chosen paper controls output dimensions. Non-default names include the paper size and orientation. |
| `a4-one-page.pdf` | Single-page visual diagram |
| `a4-booklet.pdf` | Diagram followed by detailed port inventory |
| `port-map.csv`, `technician-summary.txt` | Tabular data and a readable summary |
| `inventory.json`, `validation-report.txt` | Complete inventory and diagnostic records for internal review |

The validation report records assumptions and provenance. Review it alongside the diagram; configuration exports do not establish live device state.

<details>
<summary><b>Supplementary data import (optional)</b></summary>

**Drag and drop** primary switch configurations, Auvik Excel reports (.xlsx), and supported CLI captures (.txt/.log and recognizable command-output .csv) into the main workspace, including mixed batches in any file order. The app automatically classifies them, adds primary configurations first, then matches Auvik reports by hostname across loaded switches. CLI output with a recognizable prompt matches the corresponding hostname; promptless output uses the explicitly targeted or selected configuration. Unmatched and ambiguous evidence is reported instead of becoming a switch configuration. You can also drop supplementary files directly into the Supplementary data dialog, or choose **Add report or command file** / **Paste show output**. Multiple sources per device are supported, and each can be removed separately.

- Dragged Auvik workbooks are matched by **configuration hostname** to each matching workspace device, even from a site-wide report. When importing manually in the Supplementary data dialog, the selected configuration is the target. Accepted tables include Interfaces, Devices/Network Elements, Routes, ARP Entries and Forwarding Database (FDB). Unknown or duplicate device identities require review rather than automatic assignment.
- Command text supports recognizable interface status/address, LLDP/CDP detail, route next-hop and DHCP relay entries, plus source-labeled reference lines from relevant show, display and get commands. Command formats vary by vendor: unrecognized table columns remain reference observations, not inferred configuration.
- Port neighbor, link state and speed may fill *unknown* fields in the exported inventory, labeled "Observed". They cannot replace configuration-derived VLAN membership, port modes, LAGs, interface numbering, supported hardware or layout. Historical operational data is not proof of current cabling.
- Each report package with supplementary sources includes **supplementary-data.csv** and **supplementary-data.json**. Selected operational facts appear in the existing port inventory and assumptions. Full supplementary tables do not alter the A4 physical sheet geometry or create an independent topology diagram. Workspace saves keep parsed evidence, not the source workbook or complete raw command transcript.

Auvik workbooks are read locally using the Open XML file contents; they are not uploaded. Store saved workspaces and reports securely, as IP addresses, MAC addresses and operational details can still be sensitive. In particular, imported CLI output is not a substitute for checking live LLDP/CDP, MAC tables and links before production changes.

See [supplementary import details and limits](docs/SUPPLEMENTARY_IMPORT.md).
</details>

<details>
<summary><b>Ordered workspaces, naming and saving</b></summary>

Drag list items or use their **Move up / Move down** controls. Selection follows the item, not its old position. Remove affects only that item, without a repeated modal prompt. **Undo** restores its position, selection and unsaved device settings. **Clear all** empties workspace items, naming/title and palette settings; Undo restores them too. Undo history is memory-only until closing/opening another workspace; neither action deletes original configurations or generated outputs. App-wide preferences remain. Retained results are explicitly labeled as previous output when the workspace is empty. Unsupported configurations remain visible with validation warnings so you can supply missing model details without blocking the others.

**Save workspace** writes a separate versioned `.spworkspace.json` containing ordered configuration snapshots, selection and per-item details. Existing workspaces remain compatible. Saving is explicit; these files are not uploaded automatically. **Protect workspace files like the original configurations: they can contain credentials and network details.** Opening validates before replacing current items. Reopened workspaces rebuild exports rather than trusting external output paths.

The generated workspace folder defaults to the **saved workspace filename**. Before saving, it derives a compact label from switch names/models. Use **Name…** for an optional custom output label (clear it to return to automatic naming). A renamed workspace uses its new filename when reopened, unless you explicitly set a custom label. The **base output folder** remains separate; repeated exports use `Name (2)`, `Name (3)` rather than overwriting.

**Optional document title:** open **Name…**, enable **Use workspace name as report title (shared sheets)**, and Apply. It is off by default. The title uses the saved workspace filename (for example, a closet/location); unsaved workspaces use switch identities. The custom output folder label is separate. Save the workspace to retain the option; rename/save the workspace to change its title. Both individual and combined diagrams place the symbol/icon key in a reserved bottom band above the safety footer.

See [workspace format and development handoff](docs/DEVELOPMENT_HANDOFF.md) and [1.18.2 release notes](docs/releases/1.18.2.md).
</details>

<details>
<summary><b>Shared sheets, shared colors and build results</b></summary>

**Build all configurations / Shared sheets** is enabled by default. Multiple complete switch diagrams from separate configurations share each selected-paper sheet in list order, with each switch's own header, minimal separation, one shared symbol key at the bottom and one deduplicated VLAN legend at the side per sheet. Source filenames are omitted from switch headers. No generic workspace title bar is added. Common reference port geometry and readable labels are retained; another page is added when the next complete switch block or a complete readable side key cannot fit. Dense chassis/stack configurations can require their own sheet and are explicitly reported. A complete configuration that fits a readable standalone side-key layout stays together: if compact layout cannot accommodate its details, it receives a dedicated fresh page using the standalone solver before continuation is considered. It never splits just to fill leftover page space. If merging individually fitting side VLAN keys would overflow, the next whole configuration starts a fresh page. A workspace title can share the existing top header on a tightly fitting dedicated page. Trunk/LAG memberships and port descriptions that genuinely exceed fresh-page capacity continue onto clearly labeled detail sheets with the switch identity, side VLAN key and bottom icon key. Text is wrapped at readable size, including unusually long individual descriptions; physical socket geometry is not squeezed. **Sheets…** previews the actual exported PNG pages of the latest multi-switch project; the PDF uses the same vector scenes. The combined booklet begins with shared sheets, followed by complete per-switch inventory/detail pages. Individual eight-file packages and **Build selected** remain available.

**Shared colors:** matching **VLAN IDs** receive one shared color and key entry across all configurations, regardless of name. Differing names are retained as aliases; blank names do not create separate identities. The combined key stays beside the diagrams, with readable continuation pages when necessary. Matching trimmed, case-insensitive **LAG labels** still share contrast-checked outline colors; colors do **not** imply physical connections. Mappings survive reorder, selection and save/reopen and apply to individual workspace exports too. Consistent legacy ID/name overrides migrate to ID-only keys; contradictory old choices are rejected with an explicit resolution message rather than choosing by list order.

Invalid configurations are reported independently, while valid ones still export. **Build & results** keeps one latest-successful project: **Open chart**, **Open output folder** and **Copy** follow it, whether it was built from one configuration or all configurations. Selection never redirects these actions. Source/order/settings changes mark the result as an earlier build without removing access; failed or cancelled builds preserve it. **Open chart** opens the first available project PNG in the image viewer, never a PDF. **Open PDF** is a separate action. For multiple sheets, **Sheets…** previews the pages; **Open PNG** opens the displayed page. Output directory, report logo and update preferences remain app-wide; device/model details remain independent per configuration.
</details>

<details>
<summary><b>Report paper and external port numbering</b></summary>

In Diagram settings, select **Paper size** (US Letter, Legal, Tabloid/Ledger, A5, A4, A3 or A2) and **Orientation** (landscape or portrait). Save the workspace to keep the selection. The paper size is applied to both individual and shared PDF/PNG reports, not just the print dialog. The standard A4 working layout is uniformly fitted to the selected media without clipping or changing RJ45/SFP proportions. Small portrait pages can make printed numbers/text smaller; use A4 or larger landscape paper for dense stacks. Port numbers sit outside the socket in matching top and bottom number bands, centered to the correct port and separate from VLAN markers, voice diamonds and LAG outlines. Default A4 filenames remain unchanged; nondefault filenames identify the requested paper.
</details>

## Updates and settings

Open **Updates** for manual checks, release notes, download progress, reminder delay and the automatic-check setting. Automatic checks are enabled by default and run shortly after startup and periodically while the app is open.

**Download and installation are separate actions.** Installation requires explicit confirmation and waits for report generation to finish. The updater verifies package/executable SHA-256 hashes and Windows executable identity. It retains the previous executable and attempts recovery if the new interface does not become ready after restart. From 1.18.7 updates keep working after the repository moves to the TechSavageWorks organization on GitHub.

Current builds are not Authenticode signed. Checksums verify integrity through the trusted release repository; they are not a code-signing certificate.

Settings, your report logo and generated reports persist between sessions and future updates. **1.12.1 starts the current application identity:** install it from the release download. Earlier builds are historical and do not update into this identity.

| What | Where |
| --- | --- |
| App data, embedded runtime files and startup errors | `%LOCALAPPDATA%\SwitchportDiagramBuilder` |
| Update recovery files and diagnostic logs (per portable installation) | `%LOCALAPPDATA%\SwitchportDiagramBuilder\Updates` |
| Reports | A child folder of the output folder you choose, named for the switch or workspace |
| Saved workspaces | The `.spworkspace.json` files you save |

See [UPDATING.md](docs/UPDATING.md) for writable-folder requirements, trust limitations and recovery instructions.

## Troubleshooting

- **Export is blocked for a switch:** unknown hardware, conflicting identity or layouts beyond readable A4 capacity block export rather than silently omitting information. Open **Device details** and supply an exact supported SKU or installed modules, and check the coverage guides under [Requirements](#requirements).
- **A configuration shows a validation warning:** it stays in the workspace so you can supply missing model details; valid configurations still export.
- **The app can't start its embedded runtime:** confirm that your Local AppData folder is writable; details are written to `startup-error.txt` in `%LOCALAPPDATA%\SwitchportDiagramBuilder`.
- **An update can't install:** the application folder must be writable. Choose a writable portable location or update it through the normal Windows account/admin process; the updater does not silently request elevation.
- **The new version doesn't start after an update:** failed startup restores the previous executable and reopens it. See [UPDATING.md](docs/UPDATING.md).
- **Text is small on the printout:** small portrait pages shrink printed numbers and text; use A4 or larger landscape paper for dense stacks.

## Development

Read [AGENTS.md](AGENTS.md), [DEVELOPMENT.md](DEVELOPMENT.md) and [docs/DEVELOPMENT_HANDOFF.md](docs/DEVELOPMENT_HANDOFF.md) first. Editable application, generator, resources and regression checks are in [Source](Source/). Keep private configuration backups and generated client reports out of the repository.

The Windows host uses .NET 8, WinForms and WebView2. The generator and shared updater validation library also build on Linux.

```sh
dotnet build Source/SwitchportDiagramBuilder/SwitchportDiagramBuilder.csproj -c Release
```

Publish a self-contained Windows executable:

```sh
dotnet publish Source/SwitchportDiagramBuilder/SwitchportDiagramBuilder.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o artifacts/windows
```

Repository checks:

```sh
python3 -m unittest discover -s scripts -p "test_*.py" -v
```

<details>
<summary><b>Packaging and release safeguards</b></summary>

Package with [scripts/package_release.py](scripts/package_release.py). The [build workflow](.github/workflows/build-and-release.yml) defines the complete regression checks and publishes new versioned releases after a successful main build. Existing published releases are not overwritten; documentation updates must not bump the application version.

Source is available in this repository and GitHub's versioned source archives. Update ZIPs contain application/update files, not user configurations. Native helper tests do not replace interactive Windows/WebView2 and real restart testing.
</details>
