# smaports

Port definitions for the **SmechMobile Coalition**: device, kernel and UI
packages that land in SmechMobile and are not sent upstream to other projects.

Original upstream trees live in
[`pmaports`](https://github.com/SmechMobile-Coalition/pmaports). Our own work
lives here. The rules are in
[`org-policy`](https://github.com/SmechMobile-Coalition/org-policy); read them
before contributing.

## Branches

| Branch | Contents |
|---|---|
| `main` | This README and the provenance record. |
| `maintained` | Ports we actively maintain. |
| `submissions` | Open a pull request here to propose a new port or change. |
| `retrieved` | Scattered work found elsewhere, gathered for preservation and review. |
| `archived` | Ports that are no longer maintained. |

## Current contents

| Port | Branch | Status |
|---|---|---|
| Samsung Galaxy Tab A7 Lite Wi-Fi (SM-T220), mainline kernel | `maintained` | Work in progress. Board DTS builds. **Not booted yet.** |
| Samsung Galaxy Tab A7 Lite Wi-Fi (SM-T220), old downstream 4.19 packages | `archived` | Moved here from `pmaports`. Archived upstream. |

## Rules in short

- Every commit is signed off (`git commit -s`).
- AI assistance is disclosed per commit with an `Assisted-by:` line.
- Upstream authorship and licenses are kept. See `PROVENANCE.md`.
- New original port work is GPL-3.0-or-later (see `LICENSE`). Upstream code keeps its upstream license.

To submit a port, read [`CONTRIBUTING.md`](CONTRIBUTING.md).
