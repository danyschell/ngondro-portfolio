# Selected QA evidence

[Back to portfolio](../README.md)

The [structured results](selected-results.json) are a curated, normalized summary of recorded laboratory outputs from December 2026. The public copy contains only selected counts, measurements, outcomes and limitations. It is not a raw test log or a reproducible test runner. The operational code and original detailed evidence are retained in the private development repository.

## How to interpret the results

- **Real browser:** actual Chrome on Windows, using real browser storage or service worker facilities; records and delivery faults are laboratory-generated.
- **Real database:** actual PostgreSQL/Supabase laboratory infrastructure with fictitious accounts and test records. Remote read suites did not perform business-table writes.
- **Synthetic:** deterministic JavaScript fixtures and independent expected results; no actual remote HTTP is implied.
- **Rollback-only SQL:** real database operations in a deliberately reverted experiment. The candidate was absent after the dry run.
- **Measurements:** observed values, not service-level objectives. Browser timings represent specific runs, not statistically controlled comparisons; mobile compatibility and performance are still open.
- **Logical bytes:** serialized row/metadata size, not total network traffic, browser memory, or physical database storage.

A laboratory dataset of 10,000 operations is not the same as 10,000 individual mantra recitations: an operation can register a quantity or represent a correction or other state change.

The recovery screenshot is an actual UI capture with generated records and no account identifiers. All selected evidence is included for technical review, not as a claim that production is released or fully certified.
