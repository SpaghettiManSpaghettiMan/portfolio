# Target Architecture

## Roles

### Native POS machine
- Source of truth for PixelPoint and SQL Anywhere.
- Used only for bounded, read-only discovery and approved extraction.
- No analysis workloads, staging databases, or persistent project output.
- No installation, service changes, configuration changes, or writes to POS data.

### Portable USB toolkit
- Runs on the native Windows machine where possible.
- Detects Windows version, architecture, installed SQL Anywhere versions, ODBC drivers, services, executables, and database locations.
- Uses existing utilities first.
- Writes reports and approved extracts directly to the USB.
- Supports interrupted/resumed exports and generates SHA-256 manifests.
- Works offline; no Git or network access is required at the POS.

### External analysis environment
- Receives only approved exports and metadata.
- Loads approved structured data into PostgreSQL.
- Holds transformation code, schemas, tests, and analysis.
- Does not require persistent storage on the POS machine.

### Git
- Stores source code, documentation, sanitized schema inventories, data dictionaries, export specifications, and reproducible tests.
- Does not store database backups, transaction logs, raw production exports, credentials, cardholder data, or identifiable employee/customer data.

## Data flow

1. Discover the environment without connecting to the database.
2. Confirm the installed database engine/client version and architecture.
3. Establish a read-only database connection using an existing supported client.
4. Inventory schemas, tables, columns, indexes, relationships, and row counts.
5. Apply explicit sensitive-column exclusions.
6. Extract approved tables or date-bounded batches to USB.
7. Write a manifest containing source table, selected columns, row count, date range, export timestamp, file size, and SHA-256.
8. Validate exports before transfer.
9. Load approved data into the external PostgreSQL warehouse.
10. Run reconciliation checks before analysis.

## Safety gates

- Discovery must not write to the source database.
- Extraction credentials must be read-only and must not be administrator credentials.
- No writes to POS database files, logs, registry, configuration, or application directories.
- No schema changes, stored procedure execution, or vendor maintenance utilities against the live system.
- Sensitive fields are excluded by default until explicitly reviewed.
- Never assume a field is safe based only on its name.
- Every export is bounded, logged, checksummed, and resumable.
- Raw exports remain outside Git.

## Portability strategy

Prefer, in order:
1. Existing SQL Anywhere command-line tools and drivers already installed.
2. Existing ODBC connectivity from a portable script or executable.
3. A separately packaged compatible client, only after license and architecture compatibility are confirmed.
4. A purpose-built portable extractor that invokes a supported client library.

A self-contained application may still depend on native Windows components or a compatible SQL Anywhere client library. Portability must be demonstrated on the actual target machine rather than assumed.
