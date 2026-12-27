# Architecture and data flow

[Back to portfolio](../README.md)

## Product requirements

The diary must support multiple daily sessions, corrections, sequential practices, an independent parallel practice, retained historical rounds and offline registration. Loss of connectivity must not block a locally valid registration. A successful local save must never be confused with a verified remote backup.

## High-level design

```mermaid
flowchart TD
    U["Practitioner"] --> P["PWA interface"]
    P --> V["Validate and record operation"]
    V --> L[("IndexedDB: local journal")]
    L --> R["Replay and project diary"]
    R --> P
    S["Versioned service worker"] --> P
    L --> Q["Pending backup work"]
    Q --> A["Authenticated synchronization"]
    A --> B[("Supabase / PostgreSQL")]
    Q -. intended personal backup .-> G[("Personal Google Sheet")]
    B --> C["Verified recovery preview"]
    C --> T["Explicit confirmation"]
    T --> L
```

Solid arrows summarize the design exercised through separate local and remote laboratory components. The diagram is conceptual, not a claim that every path is already integrated into a production-ready application. The Google Sheets path remains disabled in the integrated laboratory pilot.

## Data integrity

The local diary is represented as an ordered journal rather than a single mutable total. Each operation has an immutable identifier. A correction is a separate operation, preserving the original history. Replay reconstructs the effective totals and verifies the ordering and canonical hashes.

A registration involving multiple practices must either commit all intended operations or none. Remote retries must preserve operation identity. A response that is lost after a remote write is ambiguous; a retry must therefore verify the original operation instead of generating a replacement ID.

Local, database and spreadsheet backup confirmations are separate. A failure in one provider must not produce a false success message for that provider.

## Recovery sequence

```mermaid
sequenceDiagram
    actor User
    participant Client as Recovery client
    participant Remote as Test database
    participant Local as IndexedDB
    User->>Client: Request recovery
    Client->>Remote: Authenticate and read owned history in pages
    Remote-->>Client: Ledger and verification metadata
    Client->>Client: Validate history, hashes and replay totals
    Client-->>User: Show preview and backup limitations
    User->>Client: Explicitly confirm
    Client->>Local: Install verified history atomically
    alt Interrupted transaction
        Local-->>Client: Rollback; keep prior local state
    else Committed
        Local-->>Client: Complete installation
        Client->>Local: Reopen and verify exact records
        Client-->>User: Display recovered diary
    end
```

The restoration lab exercised a real read-only database snapshot followed by a browser import over loopback into a disposable IndexedDB database. It then reopened the database and UI offline. It was not a live production-device migration.

## Security boundaries

- Authentication establishes the caller's identity; authorization determines which owner's records can be read.
- Database row-level security is verified with separate laboratory identities and an anonymous client.
- Trusted recovery requires independent verification, a stable remote head and explicit confirmation.
- Unit and fault-injection tests use isolated fixtures and do not silently fall back to real services.
- The public portfolio includes no implementation, tokens, account mappings, operational URLs or live database configuration.

## Current development boundary

Local integrity, browser behavior, real database reads and large-history recovery have substantial laboratory coverage. Incremental remote verification with cryptographic commitments is a candidate, not a production dependency. SQL validation of that candidate was rollback-only. Closed-pilot enrollment, privacy notices, feedback, storage alerts and production monitoring still require implementation or verification before release.

See [QA strategy](qa-strategy.md) for the validation approach and [case studies](case-studies.md) for concrete outcomes.
