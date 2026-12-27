# Risk-based QA strategy

[Back to portfolio](../README.md)

## What quality means here

A lost or duplicated practice record can undermine a practitioner's trust in a diary built over years. The primary acceptance criteria are therefore correctness, isolation, durability and transparent backup status, followed by usability and performance.

| Risk | Validation approach | Expected observable outcome |
| --- | --- | --- |
| Interrupted multi-record save | Inject failure inside the transaction | Neither partial record nor inconsistent snapshot survives |
| Duplicate after retry | Repeat the same immutable operation ID | No duplicate; conflicting payload is refused |
| Corrupted or incomplete recovery | Omit, reorder or modify records in synthetic sources | Recovery is blocked instead of silently accepting an incorrect diary |
| Loss of connectivity | Real browser offline mode and a fresh database handle | Previously saved records remain usable |
| Incomplete update | Fault injection during service worker installation | Existing complete shell and diary remain available |
| Cross-account exposure | Real read-only HTTP checks with two identities and anonymous access | Foreign records and anonymous ledger access are denied |
| Growing history | Deterministic 1k, 5k and 10k operation datasets | Exact totals and all history remain accessible |
| Expensive repeated synchronization | Synthetic commitment protocol plus rollback-only SQL | Unchanged history needs no data pages; modified prefixes are rejected |

## Validation layers

1. **Pure logic:** deterministic fixtures, immutable operation replay, pagination boundaries and integrity checks.
2. **Synthetic integration:** simulated HTTP/provider behavior, retries, network loss, fault injection and independent expected results.
3. **Real local browser:** UI interaction, IndexedDB transaction behavior and service worker lifecycle with synthetic data.
4. **Real database / HTTP:** controlled PostgreSQL/Supabase test environment, authenticated read-only requests and rollback-only SQL checks where appropriate.
5. **Release and pilot:** separate deployment, real-device, provider, access-control and operational acceptance gates. This stage is not complete.

The tests deliberately distinguish real infrastructure from simulated dependencies. For example, a browser test can use real IndexedDB while using a synthetic remote recovery source.

## Selected acceptance evidence

| Suite | Environment | Outcome |
| --- | --- | --- |
| Functional diary | Real Chrome and IndexedDB | 39/39 |
| Large history and pagination | Real Chrome and IndexedDB, synthetic records | 15/15 |
| Service worker update | Real browser, simulated interrupted delivery | 10/10 on retry |
| Owner isolation and pagination | Real authenticated database HTTP interface, test users | 20/20 |
| Remote capacity | Real test database, 10,000 synthetic operations | 10/10 |
| Large recovery source | Real read-only database | 8/8 |
| Large recovery installation | Real Chrome and IndexedDB | 12/12 |
| Incremental ledger commitment candidate | Synthetic JavaScript oracle | 28/28 |
| Optimized commitment SQL candidate | Real PostgreSQL, rollback-only | 15 checks, no SQL error reported |

These are selected suites, not an aggregate test count. Some exercises overlap or depend on earlier validations.

## Human-in-the-loop development

Daniel defines requirements and priorities, reviews failure scenarios and acceptance criteria, and validates deliverables independently:

1. Design a bounded change and explicit acceptance criteria.
2. Ask the AI coding agent to implement it and prepare deterministic checks.
3. Run isolated tests before allowing real-service validation.
4. Execute Windows, browser and database scenarios; retain structured evidence.
5. When results differ from expectations, investigate, correct and repeat the relevant tests.
6. Review the Git diff before committing and pushing the change.

The AI agent contributes implementation and test automation. The human reviewer remains responsible for acceptance and integration. A passing automated check is evidence about its defined scenario, not proof of absence of defects.

## Failure evidence retained

A real Windows run exposed an implicit file-encoding assumption in an SQL preparation script: a UTF-8 file was read using the Windows default code page, causing a UnicodeDecodeError. The initial workaround was an explicit UTF-8 interpreter mode; the script was subsequently corrected to use explicit UTF-8 decoding. The updated preparation suite passed 13/13 in Windows.

A service worker lifecycle run also stopped after an activation timeout. The first attempt was recorded as failed, and a later complete run passed 10/10. The timeout's root cause was not established by that retry alone.

See [structured evidence](../evidence/selected-results.json) and [case studies](case-studies.md).
