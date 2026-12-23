# Legacy Tool Assessment

**Status:** Initial evidence only; executable-level validation remains outstanding.

## Known software evidence

Previous native-machine discovery reported:
- SQL Anywhere 10.0.1.
- SQL Anywhere 16.00.2614.
- Three matching installed-software entries.
- One matching Windows service.
- Eight candidate installation/configuration paths.

A separate collection archive contains many executable, library, configuration, SQL, and data files. The presence of an executable in the archive does not prove that it is a SQL Anywhere client, a compatible server, or a usable installer.

## Existing SQL scripts and unload artifacts

The collection includes a legacy SQL rebuild directory with:
- A database initialization script.
- A database unload script.
- A reload SQL script.
- A numbered set of unload data files.

These should be inspected as text and classified before execution. In particular, determine:
- Which SQL Anywhere version the scripts target.
- Whether the scripts contain database creation, schema DDL, or data unload/load operations.
- Whether they reference absolute paths, local services, or hard-coded credentials.
- Whether the numbered data files represent table exports and how table mappings are recorded.
- Whether the scripts can be used against a copy or an isolated test database.

Do not run these scripts against the production POS database.

## Compatibility checks still required

1. Windows OS version and 32/64-bit architecture.
2. Installed SQL Anywhere client and server binaries, including exact paths and file versions.
3. ODBC driver names, versions, and bitness.
4. Available command-line utilities and their supported options.
5. Service executable path and command-line arguments.
6. Database file version and compatibility with installed engines.
7. Whether a read-only connection can be established without changing database state.

## Decision rule

Do not replace legacy tooling simply because it is old. First establish whether the installed software already performs the required read-only operations reliably. Build a modern wrapper around proven components where practical; replace only components that are unavailable, incompatible, unsupported, or demonstrably unreliable.
