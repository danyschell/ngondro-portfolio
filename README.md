
# Ngondro — Software Development & QA Engineering Portfolio

## Project Overview

Ngondro is an offline-first Progressive Web Application (PWA) designed to help users record, manage and preserve their personal practice history across devices.

The project combines AI-assisted software development, software architecture, security, data integrity, and comprehensive quality assurance.

**Status:** Active development and integration testing.

## My Role

- Product requirements and functional design
- AI-assisted development and technical collaboration
- Test strategy and scenario design
- Functional, integration and exploratory testing
- API and database testing
- Defect investigation and root cause analysis
- Automated test validation
- Version control and release management

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Progressive Web Application, JavaScript |
| Local storage | IndexedDB |
| Backend | Supabase, PostgreSQL |
| API integration | REST, PostgREST |
| Personal backup | Google Sheets API, OAuth 2.0 |
| Offline capabilities | Service Workers, Cache Storage |
| Testing | JavaScript, Node.js, Python, SQL |
| Version control | Git, GitHub |

## QA Engineering Focus

The project emphasizes preventing data loss, inconsistent state, duplicate records, unauthorized access and failures during synchronization.

Key testing areas include:

- Offline operation and reconnection
- Data integrity and idempotency
- Atomic transactions and rollback
- Disaster recovery and device replacement
- User isolation and authorization
- API validation and error handling
- Capacity and performance testing
- Automated browser-based UI testing
- Service worker updates and offline reopening
- Regression testing

## Selected Engineering Achievements

| Scenario | Validated result |
|---|---|
| Remote history retrieval | 10,000 operations retrieved and verified against real Supabase infrastructure |
| Data recovery | Atomic restoration of 10,000 operations into browser IndexedDB |
| Interrupted recovery | Complete rollback with no partial installation |
| Incremental synchronization | Synthetic validation of one-operation readback without downloading the complete history |
| History integrity | Detection of modified historical operations through cryptographic commitments |
| SQL optimization | Approximately 47.5% reduction in measured full-prefix commitment calculation time |

All capacity tests use synthetic laboratory data. Results are not production performance guarantees.

## AI-Assisted Development Workflow

AI is used as a technical collaborator throughout the development lifecycle, including architecture analysis, implementation, automated test generation and defect investigation.

Every deliverable is reviewed and validated through controlled test execution, evidence collection, regression testing and Git commits.

## Privacy and Security

This public repository contains selected project documentation and sanitized QA evidence.

The operational source code, production configuration, credentials and personal user data are not publicly available.

## Author

**Daniel Schell**

Senior QA Engineer | QA Lead | AI-Assisted Software Development
