# Sage support workspace

A responsive support workboard for Skunkworks and Manhattan Computers, built with the official Skunkworks design tokens and master mark.

## Open the workspace

Visit [Sage support workspace](https://manhattan-computers.github.io/sage-support/), choose **Open private case**, and select the private JSON supplied with the assessment. No customer case is bundled with this public site.

The interface provides action filters, owners and targets, dependency gates, milestones, a dated workline, evidence confidence, risks, optional assessment budget, JSON export, a spreadsheet compatible action CSV and a printable status report.

Every status update requires a name and note. Dependent actions and milestones cannot be marked complete while prerequisite actions remain open. Planned dates are not evidence of completed work. The blocked KPI counts only actions explicitly marked Blocked; awaiting evidence and awaiting approval have their own filters.

## Shared working record and live updates

The working workbook in the controlled Microsoft 365 workspace is the authoritative shared record. Configure its link in **Workspace settings**, or supply it in the private case JSON. Existing Microsoft permissions apply.

This public static portal shows an imported snapshot. Interface updates appear immediately in the local workline, but there is **no shared live synchronisation** with Microsoft 365, Sage, Outlook, GitHub issues or a customer environment. Update the shared workbook separately and export the local JSON when retaining or handing over changes. Last recorded update and a 24-hour stale-data indicator make the freshness limit visible.

The next integration should use an authenticated Microsoft backend with per-case authorisation, server timestamps, version checks and a retained audit trail. Never embed a service credential, personal access token, customer backup or client-side access secret in this repository.

## Data handling

- Private case data is held in browser memory by default. Close or refresh the page and session-only data is lost.
- Remembering the case is an explicit opt-in for trusted devices. Browser local storage is not encrypted by this application. Clear it in settings when finished.
- No analytics, third-party scripts or network data requests are used. The content security policy blocks connections and embedding.
- User-supplied data is rendered as text, never as HTML. Imports validate structure, size, references and dependency cycles. Invalid imports leave the existing case intact.
- CSV exports prefix spreadsheet formula characters. Exported files remain confidential.
- The workline records changes through the interface, but imported files can be edited outside it. This is not a tamper resistant audit system.

## Development and deployment

No build or dependency installation is required. Serve this directory with a static HTTP server. The existing GitHub Pages configuration deploys the main branch root; `.nojekyll` preserves the static module files. This repository adds no competing Pages deployment workflow.

Run the validation suite with a current Node runtime:

```sh
node --test core.test.mjs
```

See [the workspace schema](WORKSPACE_SCHEMA.md) for private JSON structure. Keep real data outside the repository; `.gitignore` protects common case-data directories and backup formats as an additional precaution.

## Brand provenance

`brand-tokens.css` is copied from [Skunkworks brand tokens](https://github.com/skunkworks-africa/brand/blob/main/tokens.css). `logo-black.svg` is the exact [official black master mark](https://github.com/skunkworks-africa/www/blob/main/assets/logo-black.svg), used according to the [logo guidelines](https://brand.skunkworks.africa/logos/). The mark is not stretched, recoloured or redrawn.
