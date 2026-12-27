# Ngöndro App — Engineering & QA Portfolio

An AI-assisted, offline-first Progressive Web App (PWA) for recording Buddhist preliminary practices. The project is designed for practitioners who need a simple daily diary, even without an internet connection, and a reliable way to recover their records when changing devices.

**Author:** Daniel Schell | Senior QA Engineer / former Head of QA  
**Status:** Active development and controlled laboratory validation.

## A real application, not just a test exercise

![Diary after recovering 10,000 synthetic operations, with exact restored practice totals](assets/diary-restored-test.webp)

*Actual application interface after a laboratory recovery. All displayed practice counts are generated test data, not a practitioner's personal records.*

## Selected engineering outcomes

| Risk or challenge | Evidence |
| --- | --- |
| Recover a large diary without losing or duplicating records | 10,000 operations, including 1,999 corrections, restored to real IndexedDB; 12/12 browser checks passed |
| Read a large remote ledger safely | 10,000 operations read from a real PostgreSQL/Supabase test database; 10/10 checks passed |
| Prevent cross-account access | 20/20 read-only integration checks passed using two separate laboratory identities |
| Keep a large history responsive | Initial history DOM reduced from 27,999 to 139 nodes; every one of 2,000 day groups remained accessible |
| Preserve data through an interrupted software update | 10/10 service worker lifecycle checks passed on retry, including offline reopening and retaining an unsaved draft |

Results are from isolated laboratory scenarios with synthetic data. They are not production reliability claims or mobile-device performance certification.

## Technical approach

- Local-first persistence with IndexedDB and atomic transactions.
- Immutable operation IDs, canonical hashes, replay and explicit corrections.
- Versioned service worker shell for offline access and controlled updates.
- PostgreSQL / Supabase with row-level security, authenticated ownership and paginated reads.
- Personal Google Sheets backup as part of the intended architecture; disabled in the integrated laboratory pilot pending further validation.
- Risk-based automation and regression testing across pure logic, browser, database and HTTP layers.

## My contribution

I lead requirements, product decisions, risk analysis, acceptance criteria and the QA strategy. I collaborate iteratively with an AI coding agent to design and implement components, generate automated checks, investigate failures and refine the architecture.

I execute independent validation in my Windows and Chrome environment, review actual evidence, challenge assumptions and control the Git integration workflow. Failed checks and limitations are retained rather than silently discarded.

My focus is not merely getting tests to pass: it is proving that a practitioner's records remain correct and recoverable during realistic failures.

## Explore the portfolio

- [Architecture and data flow](docs/architecture.md)
- [Risk-based QA strategy](docs/qa-strategy.md)
- [Engineering case studies](docs/case-studies.md)
- [Evidence and measurement methodology](evidence/README.md)
- [Selected structured results](evidence/selected-results.json)

## Privacy and access

This public repository is a documentation portfolio, not a distributable application. The operational implementation, deployment configuration, credentials, private test fixtures and practitioner data are excluded. The original development repository is private. Production access controls remain a separate requirement from repository visibility.

No public application installation or access is offered here.
