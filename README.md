# Nodal for Autodesk® Revit® software

A Revit add-in for BIM and VDC work: conduit, MEP connections, alignment, section boxes, selection, family
parameters and renumbering. **Version 2.1.0** has 29 tools on eight ribbon panels and supports Revit 2022 to 2027.

- **Nodal** includes 21 free tools.
- **Nodal+** adds 8 advanced tools with a subscription from [nodal.design](https://nodal.design/).

![The Nodal tab in Revit, with all eight panels](images/nodal-ribbon-2.0.0.png)

*The Nodal tab with Nodal+ active. In the free edition the eight Nodal+ buttons keep their places, greyed.*

This repository hosts the release notes for Nodal 2.x. Get the installers from the links below.

---

## Get Nodal

| | Nodal | Nodal+ |
| --- | --- | --- |
| Price | Free | Subscription, with a 7-day free trial |
| Tools | 21 | All 29 |
| Get it from | [Autodesk Marketplace](https://nodal.design/autodesk-marketplace-revit) | Your [nodal.design account](https://nodal.design/account/) |

The Autodesk Marketplace listing may lag behind the latest release while Autodesk reviews updates.

You can also use the free tools with the **Nodal+ 2.1.0 installer**. Sign in to download it without starting a trial
or paying. To unlock all 29 tools, [start a 7-day free trial](https://nodal.design/download/#nodal-plus) without a
card or [see the plans](https://nodal.design/pricing/). Your license key will be in your account. The Nodal+
installer replaces a free Nodal already on the machine.

One installer covers every supported Revit release. There is no ZIP to unblock and no files to copy by hand. Install,
activation and troubleshooting steps are on the [docs page](https://nodal.design/docs/).

---

## Upgrading from 1.x

Nodal 1.x was copied by hand into Revit's Addins folder. Nodal 2.x installs somewhere else and does not remove it, so
Revit would find two copies of Nodal. Remove 1.x first:

1. Close Revit.
2. For each Revit year you installed 1.x into, delete `Nodal.addin` and the `Nodal` folder from that year's Addins
   folder. 1.x was in one of these:

   | Folder | Used for |
   | --- | --- |
   | `C:\ProgramData\Autodesk\Revit\Addins\<Year>\` | Revit 2022 to 2026 |
   | `C:\Program Files\Autodesk\Revit\Addins\<Year>\` | Revit 2027 |
   | `%AppData%\Autodesk\Revit\Addins\<Year>\` | A per-user install |

3. Install Nodal 2.x as above.

Two settings do not carry over from 1.x:

- **Power Knife categories.** Set them once in Power Knife's settings after upgrading.
- **A keyboard shortcut on Parallelize.** The button's id changed, so assign the shortcut again.

---

## What's new in 2.1.0

- **Dark mode.** Nodal windows follow Revit's theme, even while they're open. Dark mode works in Revit 2024 and newer.
- **A new Nodal Settings.** Drag panels into order, hide the ones you don't use and switch between saved profiles.
  The ribbon updates without a restart. Your custom 2.0.0 layout carries over as **Profile 1**.
- **Report a bug.** Open the [bug report page](https://nodal.design/bug-report/) from Nodal Settings or a tool's account menu.
- **General improvements.** A cleaner, more consistent look across the tools, with item counts that are easier to read.
- **Security update.** We updated Nodal+ licensing behind the scenes to keep licenses and free trials secure.
  There's nothing you need to do.

See the screenshots and demo in the [changelog](https://nodal.design/changelog/#v2.1.0) or read the
[v2.1.0 release notes](https://github.com/ed-fos/Nodal.Design.Release/releases/tag/v2.1.0).

---

## Panels and tools

The panels below follow the default order on the Nodal tab, as shown above. The About panel's **Nodal** button
opens Nodal Settings. Each tool name links to its page, with a video where one has been recorded.

### Family

| Tool | Edition | What it does |
| --- | --- | --- |
| [Parameter Board](https://nodal.design/tools/family/#parameter-board) | Nodal+ | Reorder and regroup family parameters on a board. |
| [Save Families](https://nodal.design/tools/family/#save-family) | Free | Pull editable families out to organized folders. |

### Select, Filter and Analyze

| Tool | Edition | What it does |
| --- | --- | --- |
| [Sieve](https://nodal.design/tools/filter-select-analyze/#sieve) | Nodal+ | Filter your selection by live element properties. |
| [Element ID Selector](https://nodal.design/tools/filter-select-analyze/#element-id-selector) | Free | Select elements by ID, or straight from an error report. |
| [Run Selector](https://nodal.design/tools/filter-select-analyze/#run-selector) | Free | Click one piece, select the whole connected run. |
| [Run Lookup](https://nodal.design/tools/filter-select-analyze/#run-lookup) | Free | Get the length, bends, and total angle of any run. |

### Conduits

| Tool | Edition | What it does |
| --- | --- | --- |
| [Conduit Offset](https://nodal.design/tools/conduits/#conduit-offset) | Free | Drop a clean offset between two parallel conduits. |
| [Conduit Kick 90](https://nodal.design/tools/conduits/#conduit-kick-90) | Free | Join two perpendicular conduits with a clean kick 90. |
| [3-Point Saddle](https://nodal.design/tools/conduits/#three-point-saddle) | Free | Hop a round obstruction with a clean 3-point saddle. |
| [4-Point Saddle](https://nodal.design/tools/conduits/#four-point-saddle) | Free | Clear a wider obstruction with a flat-topped 4-point saddle. |
| [Conduit Loom](https://nodal.design/tools/conduits/#conduit-loom) | Nodal+ | Run a whole bundle of conduits between two points at once. |

### Power Tools

| Tool | Edition | What it does |
| --- | --- | --- |
| [Power Knife](https://nodal.design/tools/power-tools/#power-knife) | Free | Drag a box to cut conduit, tray, pipe, duct, or lines. |
| [Power Connect](https://nodal.design/tools/power-tools/#power-connect) | Free | Connect two elements that won't join on their own. |
| [Power Disconnect](https://nodal.design/tools/power-tools/#power-disconnect) | Free | Break a connection without deleting anything. |

### 3D Views

| Tool | Edition | What it does |
| --- | --- | --- |
| [Smart Section Box](https://nodal.design/tools/3d-views/#smart-section-box) | Nodal+ | Build a section box from a selection or linked rooms. |
| [Section Box Repeat](https://nodal.design/tools/3d-views/#section-box-repeat) | Nodal+ | Re-run your last section box on a new selection. |
| [Section Box Expand](https://nodal.design/tools/3d-views/#section-box-expand) | Nodal+ | Grow the section box by exact amounts per side. |
| [Section Box Reduce](https://nodal.design/tools/3d-views/#section-box-reduce) | Nodal+ | Shrink the section box by exact amounts per side. |

### Align

| Tool | Edition | What it does |
| --- | --- | --- |
| [Align to Reference](https://nodal.design/tools/align/#align-to-reference) | Free | Line a whole selection up to one element you pick. |
| [Align Top](https://nodal.design/tools/align/#align-top) | Free | Line a selection up to its top element. |
| [Align Bottom](https://nodal.design/tools/align/#align-bottom) | Free | Line a selection up to its bottom element. |
| [Align Left](https://nodal.design/tools/align/#align-left) | Free | Line a selection up to its left element. |
| [Align Right](https://nodal.design/tools/align/#align-right) | Free | Line a selection up to its right element. |
| [Align Center (H)](https://nodal.design/tools/align/#align-center-horizontal) | Free | Center a selection on its horizontal middle. |
| [Align Center (V)](https://nodal.design/tools/align/#align-center-vertical) | Free | Center a selection on its vertical middle. |
| [Distribute Vertically](https://nodal.design/tools/align/#distribute-vertically) | Free | Space a selection out evenly, top to bottom. |
| [Distribute Horizontally](https://nodal.design/tools/align/#distribute-horizontally) | Free | Space a selection out evenly, left to right. |
| [Parallelize](https://nodal.design/tools/align/#parallelize) | Free | Rotate elements parallel to a reference, exactly. |

### Utility

| Tool | Edition | What it does |
| --- | --- | --- |
| [Renumerate](https://nodal.design/tools/utility/#renumerate) | Nodal+ | Renumber elements in the order you click them. |

---

## Supported versions

| Revit | .NET runtime |
| --- | --- |
| 2022 | .NET Framework 4.8 |
| 2023 | .NET Framework 4.8 |
| 2024 | .NET Framework 4.8 |
| 2025 | .NET 8 |
| 2026 | .NET 8 |
| 2027 | .NET 10 |

Both editions support all six. Revit brings the runtime it needs, so there is nothing else to install.

---

## Help and feedback

- **How to:** the [docs page](https://nodal.design/docs/), or hover any Nodal button and press F1.
- **Support:** support@nodal.design. Nodal keeps a log in `%LOCALAPPDATA%\Nodal\logs` that you can attach. Remove any
  license keys or sign-in links from it first.
- **Ideas:** [request a feature](https://nodal.design/request-a-feature/).
- **Bugs:** [report a bug](https://nodal.design/bug-report/) or email support.

---

## Older versions

Nodal 1.0.0 to 1.1.2 stay on the [Releases](https://github.com/ed-fos/Nodal.Design.Release/releases) page as `.7z`
archives for installing by hand. They are no longer updated.

---

## Author

Edward Foster, [Nodal Design Labs](https://nodal.design/)

## License

© 2026 TD Vision U. All rights reserved. Nodal Design Labs is a trademark of TD Vision U.

Use of Nodal and Nodal+ is governed by the [Terms of Service](https://nodal.design/legal/terms/) and the
[Privacy Policy](https://nodal.design/legal/privacy/).

Nodal is not affiliated with, endorsed by, or sponsored by Autodesk, Inc. Autodesk and Revit are trademarks of
Autodesk, Inc.
