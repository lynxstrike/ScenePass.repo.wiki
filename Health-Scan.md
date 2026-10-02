# Health Scan

A **read-only** audit of drift between the four places an episode's boundaries live: the **source video**, the **database**, the **sidecar**, and the **gold ledger**.

## What it finds

- Orphan sidecars (file on disk, no DB row)
- Orphan DB rows (DB entry, no sidecar)
- Missing source files
- Value drift (DB and sidecar disagree)
- Ledger entries not reflected in live data
- Ledger entries matching no known file

## Running it

- 🩺 **Health Scan** in the toolbar, or **Run Health Scan** in the Health tab or Dashboard card: every library.
- Right-click a library, show or season → **Health Scan This Library / Show / Season**: narrower scope.

## Fixing issues

- Orphan sidecar, orphan DB row and missing source: **Apply** per row, or **Apply All (N)** per category.
- Value drift and ledger-unreflected: **Resolve…** opens a before/after diff. Pick *Keep DB*, *Keep Sidecar* or *Apply Ledger Value*.
- Orphan ledger entries are informational only.
- **Clean Results** clears the report, not any fixes already applied.
- A banner appears if the last scan is over 7 days old.

## Library Integrity

A live panel at the bottom of the Health tab, fed by Monitor's integrity check. It lists corrupted or empty files as they're flagged and hides when nothing is.

Related: [[Exporting and Sidecars]] for recovery tools.
