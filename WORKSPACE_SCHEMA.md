# Workspace file format

The portal imports a private JSON snapshot. Do not commit completed case files to this public repository. The working workbook remains the authoritative shared record. Browser edits and exports are not a live connection to the workbook.

## Required root structure

```json
{
  "schemaVersion": 1,
  "case": {
    "id": "CASE-IDENTIFIER",
    "title": "Case title",
    "summary": "Case summary",
    "status": "Assessment",
    "priority": "P2",
    "owner": "Case owner",
    "product": "Product and version, or To confirm",
    "reviewedAt": "2026-01-01T09:00:00+02:00",
    "timezone": "Africa/Johannesburg",
    "workbookUrl": ""
  },
  "actions": [],
  "milestones": [],
  "evidence": [],
  "activity": [],
  "risks": []
}
```

## Records

Every `id` must be unique within its record type. Strings have a maximum length of 10,000 characters. A file may not exceed 2 MB. Arrays allow 1,000 records except activity, which allows 5,000. Dates must be full ISO 8601 timestamps including seconds and timezone, or an empty string where optional. IDs in evidence references and dependencies must exist in the imported file. Circular action dependencies are rejected.

| Record | Fields |
| --- | --- |
| Action | `id`, `title`, `owner`, `priority`, `status`, `due`, `nextStep`, `acceptanceCriteria`, `evidenceIds` (array), `dependencies` (action ID array) |
| Milestone | `id`, `title`, `owner`, `status`, `due`, `gate`, `actionIds` (array), optional `dependencies` (milestone ID array) |
| Evidence | `id`, `source`, `observedAt`, `summary`, `confidence` |
| Activity | `id`, `timestamp`, `actor`, `type`, `targetId`, `note`, `fromStatus`, `toStatus`, `evidenceIds` (array) |
| Risk | `id`, `title`, `priority`, `owner`, `status`, `mitigation` |
| Optional budget | `currency` (three uppercase letters), `hourlyRate` (number), `capHours` (number), `actualHours` (number or null), `acceptanceStatus` (text) |

Action and milestone statuses: `Reported`, `Not started`, `In progress`, `Blocked`, `Awaiting evidence`, `Awaiting approval`, `Complete`.

Priority values: `P0`, `P1`, `P2`, `P3`. Evidence confidence values: `Reported`, `Verified`, `Unverified`. Case status and risk status accept descriptive text. `reviewedAt` and activity `timestamp` are required. `due` and `observedAt` may be empty. Unknown properties are dropped on import.

For a status change to `Complete`, all action dependencies must already be complete; milestone completion requires all referenced actions and earlier milestone dependencies to be complete. Both dependency graphs reject cycles. Every interface update requires an actor and an explanatory note. Updates append an activity entry. The log is a useful operational record, not a tamper resistant audit trail.

The optional `workbookUrl` must be an HTTPS SharePoint, OneDrive or Microsoft Office address without embedded credentials. It is stored only in the imported private data. No link is fetched by this application, and no workbook changes are synchronised automatically.

`actualHours: null` means no verified hours have been recorded. The interface does not convert this to zero. Cap amounts are rate multiplied by cap hours. The acceptanceStatus text must accurately state whether the cap is proposed or accepted. Budget figures are operational calculations, not invoices.
