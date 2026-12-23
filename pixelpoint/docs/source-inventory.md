# Source Collection Inventory

**Status:** Preliminary metadata inventory; not a verified database inventory.  
**Collection:** December 14, 2026.  
**Evidence source:** Existing collection report and file metadata.

## Collection scale

| Measure | Reported result |
|---|---:|
| Files inventoried | 16,772 |
| Directories inventoried | 3,043 |
| Aggregate file size | 27.25 GB |
| Metadata errors | 0 |
| Potentially sensitive filenames withheld by collector | 5 |

The inventory is a broad file collection, not a guarantee that every file belongs to PixelPoint. It includes operating-system, hardware, vendor, and other application files.

## File types of interest

| Extension | Count | Reported aggregate size |
|---|---:|---:|
| `.db` | 117 | 14.16 GB |
| `.log` | 4,371 | 9.45 GB |
| `.dat` | 1,860 | 1.77 GB |
| `.sql` | 279 | 0.02 GB |
| `.exe` | 65 | 0.27 GB |
| `.zip` | 92 | 0.25 GB |
| `.bak` | 10 | 0.02 GB |
| `.csv` | 27 | 0.02 GB |
| `.xml` | 2,785 | 0.07 GB |
| `.ini` | 414 | 0.01 GB |
| `.config` | 155 | 0.00 GB |

Rounded sizes in the source report may not sum exactly.

## Database and recovery artifacts observed

The file report identifies:
- A primary SQL Anywhere database file and associated transaction log.
- A legacy/older database copy and associated transaction log.
- Multiple dated database backup sets with corresponding log files.
- A quick-backup database and log.
- A rebuild directory containing database initialization, unload, and reload scripts.
- A large numbered `.dat` output set under the rebuild/unload directory.

These are promising artifacts for understanding the existing data model and recovery workflow. They are not yet validated as consistent, complete, or safely restorable backups. Do not attempt a restore or run the legacy scripts against the live POS system.

## Important size and handling observations

The largest files include multi-gigabyte transaction logs and database backups. The full collection is approximately 27 GB, so it should not be copied into Git or casually duplicated on the analysis VM.

Recommended handling:
- Keep the original archive immutable.
- Work from copies of individual scripts and metadata where needed.
- Do not upload database, transaction-log, backup, or unload data files to Git.
- When a database sample is eventually needed, extract a narrowly scoped, approved dataset to USB and validate it before transfer.
- Use SHA-256 manifests to prove that copied files are complete and unchanged.

## Evidence gaps

The file inventory alone does not establish:
- Which database file is currently active.
- Whether database and log files are paired and consistent.
- Whether dated backups are complete and restorable.
- Which numbered unload files correspond to which tables.
- Whether the unload script is compatible with the installed SQL Anywhere version.
- Whether the collection includes the complete application installation or only selected directories.
- The contents, sensitivity, and retention period of the underlying records.

These questions require targeted inspection of the existing archive and script contents, not modifications to the POS machine.
