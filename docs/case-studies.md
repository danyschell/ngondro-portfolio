# Engineering case studies

[Back to portfolio](../README.md)

## 1. Recovering a large diary after an interrupted installation

**Challenge.** A practitioner can lose a phone after years of recordings. A recovery must install the complete history, including corrections, without allowing a partially copied journal to look valid.

**Test design.** Create a deterministic laboratory dataset of 10,000 operations with 1,999 corrections. Read it from the real test database in pages. Compare against an independently derived expected history, preview it without writing, require explicit confirmation, interrupt an IndexedDB transaction at operation 5,000, and verify complete rollback. Retry, reopen and verify all records and totals. Confirm the same recovery a second time and reopen offline.

**Observed result.** The read-only source passed 8/8 checks; actual browser recovery passed 12/12. The committed installation took 1,187.9 ms in the measured desktop run. Offline database reopening took 757.7 ms. The screenshot shows the actual restored synthetic totals: 40,977 and 38,999.

![Actual synthetic diary after verified recovery](../assets/diary-restored-test.webp)

**Boundary.** This is a laboratory restoration with a verified snapshot and actual IndexedDB, not a production migration or a full cold PWA reload.

## 2. Keeping long histories usable

**Challenge.** Rendering an entire history in the UI creates unnecessary DOM work, especially as years of daily records accumulate.

**Change.** Introduce bounded pagination for daily groups, nested sessions and archived counts. Preserve the complete journal, immutable IDs, totals, corrections and access to older records.

**Validation.** Compare browser measurements on the same 10,000-operation deterministic fixture. Traverse every page and assert that no day group is omitted or repeated. Exercise corrections on older session pages and read-only access to archived records.

| Metric | Prior full history | Paginated history |
| --- | ---: | ---: |
| Initial history DOM nodes | 27,999 | 139 |
| Initial day groups | 2,000 | 30 |
| Total reachable day groups | 2,000 | 2,000 |
| Measured history rendering | 32.9 ms | 5.1 ms |
| Measured history paint interval | 133.0 ms | 33.0 ms |

The DOM reduction was approximately **99.50%**. All 2,000 day groups were reachable across 67 pages. The large-history suite passed 15/15 and real functional UI regression passed 39/39.

**Boundary.** Timings are individual Chrome/Windows observations, not controlled statistical benchmarks. Actual memory and timing behavior on older mobile devices remains to be evaluated.

## 3. Protecting an offline diary during a software update

**Challenge.** An incomplete update must not replace a working offline shell. A successful update must not discard a pending draft or a locally committed operation.

**Test design.** Use a real service worker, Cache Storage and IndexedDB. Deliberately interrupt installation, check that the previous complete shell remains usable, open a draft, deliver a complete update, verify that activation waits until the old client closes, and then reopen offline. Register and reopen again to confirm exactly-once local persistence.

**Observed result.** The first run timed out during activation and was recorded as failed. The later complete run passed 10/10: the incomplete update did not claim a complete shell, the draft remained usable, and the new shell reopened with the original saved diary.

**Boundary.** A bounded browser lifecycle exercise is not a guarantee for all OS/browser combinations or future updates. The first timeout remains part of the record.

## 4. Reducing repeated remote data transfer without trusting an unverified prefix

**Challenge.** Full remote reads are appropriate for bootstrap and explicit recovery, but downloading the entire ledger on each verification becomes expensive. A simple revision counter is insufficient to detect unexpected changes to old records.

**Experiment.** A candidate protocol combines an explicitly verified checkpoint, paginated suffix reads and a server-side commitment to logical ledger contents. Mutation of an old payload or receipt, a missing row, a mismatched identity, or a moving head must block acceptance. A separate SQL experiment checks compatibility between the JavaScript and PostgreSQL commitment calculations.

**Observed result.** Synthetic tests passed 28/28. At 10,000 operations, an unchanged synthetic ledger requested zero data rows; a single new operation required one data row. The real PostgreSQL optimized dry run reported exact reference parity. Its measured 9,998-operation prefix call took 1,867.5 ms; the reference aggregate in that run took 3,586.9 ms.

**Trade-off.** The server still recomputes over the prefix/history. Network volume improves in the synthetic model, but server computation is not constant time. The protocol is a candidate only, validated with rollback-only SQL; it has not been deployed as an active production synchronization component.

See [measurement notes](../evidence/README.md) and [selected results](../evidence/selected-results.json).
