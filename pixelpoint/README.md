# PixelPoint Data Discovery and Analytics

This project documents and develops a read-only, portable workflow for inspecting a legacy PixelPoint POS environment, extracting approved data, and analyzing it outside the POS machine.

## Operating principles

1. Treat the native POS machine as a source system, not an analysis server.
2. Keep discovery and extraction read-only. Never alter the live database, POS configuration, or installed applications.
3. Prefer installed, known-good database utilities and drivers before introducing replacements.
4. Use USB as the portable execution and transfer medium when network transfer is unavailable.
5. Keep code, sanitized metadata, schemas, and reproducible analysis in Git.
6. Keep raw database files, transaction exports, credentials, payment data, and other sensitive records out of Git.
7. Validate every export with row counts, date ranges, file sizes, and cryptographic checksums before using it elsewhere.

## Current evidence

The initial collection archive has been inventoried at the file-metadata level. It contains a substantial mix of database files, transaction logs, SQL scripts, executables, configuration files, reports, and legacy unload artifacts. See [source inventory](docs/source-inventory.md).

The native environment has previously reported SQL Anywhere 10.0.1 and 16.00.2614. Installed components and usable client utilities still need to be verified against the actual files and registry/service evidence.

## Project status

**Phase 1 — documentation and evidence consolidation.** No live POS connection or database extraction is being performed in this phase.

Next work:
- Inspect the existing archive and its manifests without copying bulk database files into Git.
- Read and classify legacy unload/reload scripts.
- Identify actual SQL Anywhere executables, client libraries, ODBC drivers, and architecture compatibility.
- Design a portable Windows discovery tool.
- Prove read-only connectivity before implementing data extraction.
- Define sensitive-field exclusions and export validation.
