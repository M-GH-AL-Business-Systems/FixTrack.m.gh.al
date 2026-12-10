# FixTrack — Technical and Research Study

**Product name:** FixTrack  
**Repository:** https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al  
**Owner-confirmed lifecycle status:** Under active development  
**Development context:** Development is undertaken under a paid development arrangement, as confirmed by the project owner. This does not by itself determine source-code ownership or transfer copyright.  
**Application package version in reviewed manifest:** `1.0.4+14`  
**Primary technologies:** Flutter / Dart, SQLite, Shelf HTTP server, Riverpod, Firebase integration.

> This study distinguishes the owner-confirmed development status from source-visible implementation. It does not describe FixTrack as complete or generally released. It does not make legal conclusions about ownership or contract rights.

---

## 1. Project definition, identity, and classification

FixTrack is a phone-repair shop and point-of-sale management application. The README describes Windows and Android clients, local-first operation, repair tickets, cashier/POS, inventory, phone IMEI tracking, service and wallet operations, reports, branch coordination, and licensing.

The application package is named `fixtrack` and its description identifies it as a phone-repair shop management system. The product identity remains **FixTrack**, independent of M.GH.AL Business Systems.

**Status:** under active development, as confirmed by the owner. The manifest version is `1.0.4+14`; a version number does not establish release readiness.

## 2. Background and context

Phone-repair businesses coordinate device intake, customer details, fault descriptions, repair stages, parts, technician assignments, deposits, customer approvals, delivery, and warranty follow-up. The same business may also sell accessories and phones, receive purchases, manage stock, and handle payment or wallet services.

FixTrack's architecture places a local server and SQLite database on the shop's Windows computer, with Android devices connecting over the local network. Firebase integration is used for selected customer-facing tracking and branch-related cloud synchronization, according to the README and server source.

## 3. Research problem, causes, impacts, and gap

**Engineering problem:** repair workflows and retail transactions can become fragmented when repair intake, status tracking, inventory, cashier operations, and customer communication are managed separately.

The project addresses this through a shared local application and server, a common database, and role-aware APIs for desktop and mobile clients.

This is a software problem framing based on the repository's stated domain. The repository does not provide a field survey or quantified evidence of business impact, so no claim about market-wide losses or productivity gains is made.

## 4. Scientific, technical, and practical significance

- Local-first desktop/server architecture for a small-business LAN.
- Shared API for multiple client devices.
- Transactional SQLite persistence and schema migrations.
- Repair-ticket lifecycle and controlled role-based actions.
- Inventory, POS, payments, and audit history in one local data model.
- Offline continuity with optional cloud synchronization.
- Historical load-testing artifacts that document performance work and limitations.

Practical benefits require validation on the actual shop network, devices, printer models, and operational data. No production SLA or independent security certification is claimed.

## 5. General and specific objectives

**General objective:** develop an integrated repair-shop and retail management application.

**Specific objectives evidenced by the source layout and README:**
1. Register shops and branches.
2. Manage users and roles.
3. Register repair tickets and customer details.
4. Track repair status and technician assignment.
5. Record deposits, payments, and delivery checks.
6. Manage product inventory and stock movements.
7. Support POS sales and cash operations.
8. Track phones using IMEI-related data.
9. Support purchasing and supplier records.
10. Produce reports and export artifacts.
11. Provide receipts and customer tracking links.
12. Support local backup and restore operations.
13. Provide selected Firebase tracking and branch synchronization.
14. Provide an offline activation/license mechanism.

These are code and README scope indicators. The implementation and completeness of each scenario must be verified with tests and deployment evidence.

## 6. Research questions and hypotheses

**Engineering questions:**
- Can multiple Android clients use the Windows-hosted local API reliably over a shop LAN?
- Are repair status transitions and technician permissions enforced server-side?
- Are stock and cash movements committed transactionally?
- Can the local database recover after an interrupted write or application restart?
- Does cloud synchronization resume safely after an internet outage?
- Are backup archives restorable and integrity-checked?
- What concurrency and throughput limits exist under representative shop workloads?

No statistical hypotheses are asserted; the available load-test reports are historical repository artifacts, not a controlled external study.

## 7. Scope, boundaries, and target users

**Documented scope:** repair tickets, POS, inventory, phones/IMEI, purchases, services, reports, branch linking, user roles, receipts, licensing, backups, and cloud tracking/sync.

**Intended users:** shop owner, reception/cashier staff, technicians, and branch operators.

**Technical boundaries:**
- Windows computer is described as the local shop server.
- Android devices connect to the local server over Wi-Fi/LAN.
- SQLite is the local persistence store.
- Firebase is used for selected cloud features; local core operation is intended to continue without internet.
- The license-maker tool is separated from the main application and requires private signing material that is not included in the repository.

## 8. Functional and non-functional requirements

### 8.1 Functional requirements

| ID | Requirement | Source evidence |
|---|---|---|
| FR-01 | Shop setup and branch configuration | `routes_shop.dart`, setup screens |
| FR-02 | User login, roles, and sessions | `api_server.dart`, `passwords.dart`, auth screens |
| FR-03 | Repair intake and ticket management | `routes_tickets.dart`, ticket screens |
| FR-04 | Repair status and approval actions | `routes_approval.dart`, approval tests |
| FR-05 | POS and sales | `routes_pos.dart`, POS screens/tests |
| FR-06 | Inventory and stock movements | `routes_stock.dart`, stock tests |
| FR-07 | Phone and IMEI-related workflows | phone feature screens and related routes |
| FR-08 | Reports and export | `routes_reports.dart`, reports screens/tests |
| FR-09 | Receipts and print/PDF | receipt and print services |
| FR-10 | Backup and restore | `backup_service.dart`, backup screen |
| FR-11 | Cloud tracking and branch synchronization | `firebase_sync.dart`, Firestore rules |
| FR-12 | License activation | license routes and license-maker tool |

### 8.2 Non-functional requirements

- **Offline operation:** local API and SQLite must continue core shop operations when internet access is unavailable.
- **Data integrity:** SQLite transactions and versioned migrations.
- **Security:** password hashing, session tokens, role checks, and protected repair secrets.
- **Recoverability:** database integrity checks and backup/restore.
- **Performance:** bounded queries and prepared statement caching; load testing is required for concurrency limits.
- **Compatibility:** Windows desktop and Android client builds.
- **Privacy:** avoid exposing lock secrets, customer data, credentials, and private signing keys.
- **Maintainability:** separate feature screens, core services, server routes, and data layer.

## 9. Research and development methodology

This study uses repository inspection:
1. Review README and package manifest.
2. Inspect the application server and database layer.
3. Inspect Firebase sync code and Firestore security rules.
4. Inspect feature directories and server route modules.
5. Inspect representative tests.
6. Review load-test scripts and historical report notes.
7. Review installer and CI workflow files.
8. Distinguish current source evidence from owner status and historical performance claims.

No new Flutter test, Windows build, Android build, Firebase deployment, or load test was executed for this documentation change.

## 10. Architecture and internal design

### 10.1 Source-visible architecture

```mermaid
flowchart TD
    Win[Windows FixTrack desktop] --> UI[Flutter UI]
    Win --> Server[Shelf HTTP server]
    Android[Android client devices] -->|Wi-Fi / LAN| Server
    Server --> DB[(Local SQLite)]
    Server --> Backup[Local backup and restore]
    Server -. selected cloud features .-> Firebase[Firebase Auth / Firestore / Hosting]
    Firebase --> Tracking[Customer tracking page]
```

The diagram summarizes the README and source-visible server, database, and Firebase integration boundaries. It does not imply that all cloud functions are required for local operation.

### 10.2 Server and database behavior

The server source defines a Shelf-based HTTP server, uses a local `fixtrack.db` SQLite file, performs database integrity checks on startup, applies migrations, and configures a connection backlog. The database layer enables WAL mode, foreign keys, a busy timeout, and prepared statement caching. Its transaction helper uses `BEGIN IMMEDIATE`, `COMMIT`, and `ROLLBACK`.

### 10.3 Repair workflow sequence

```mermaid
sequenceDiagram
    actor Reception
    participant Client as Flutter client
    participant API as Local Shelf API
    participant DB as SQLite
    participant Tech as Technician client
    Reception->>Client: Register customer and device
    Client->>API: Create repair ticket
    API->>DB: Transaction: customer, ticket, deposit, audit
    DB-->>API: Persisted ticket
    API-->>Client: Ticket number and status
    Tech->>API: Update permitted repair status
    API->>DB: Validate role and update status/event
    DB-->>API: Updated ticket
    API-->>Tech: Current ticket state
```

This is a representative flow consistent with the route and test structure; exact transaction boundaries should be checked for each route.

## 11. Technologies, tools, libraries, and dependencies

| Layer | Technology | Evidence |
|---|---|---|
| UI framework | Flutter | `source/pubspec.yaml` |
| Language | Dart | source files and Dart manifest |
| State management | Riverpod 3 | package dependency |
| Local database | SQLite | `sqlite3` dependency and `server/db.dart` |
| HTTP server | Shelf / shelf_router | package dependencies and `api_server.dart` |
| Realtime | WebSocket | `shelf_web_socket`, `web_socket_channel` |
| Cloud | Firebase / Firestore | Firebase configuration, sync code, rules |
| Cryptography | crypto / cryptography | package dependencies and secret/license modules |
| Documents | pdf / printing | package dependencies |
| Scanner | mobile_scanner | package dependency |
| Spreadsheet | internal spreadsheet utilities | `core/spreadsheet.dart` |
| Testing | flutter_test / integration_test | package manifest and `source/test` |
| Windows installer | Inno Setup | `source/installer/fixtrack.iss` |
| Load testing | k6 and Grafana artifacts | `load-test/` |

The reviewed manifest declares application version `1.0.4+14`. It does not pin a Flutter SDK version in the manifest; use the build environment and lockfile for release-specific versions.

## 12. Implementation, tests, results, and limitations

### 12.1 Implementation evidence

The repository contains feature modules for authentication, branches, customers, inventory, messages, phones, POS, purchases, receipts, reports, services, settings, setup, tickets, and users. Server modules include API hosting, database, backup, Firebase sync, licensing, approvals, POS, reports, stock, shop, and ticket routes.

### 12.2 Automated tests

The repository contains multiple Flutter test files covering areas such as approvals, diagnostics, licensing, messages, POS, repairs, reports, server behavior, spreadsheets, stock, and tickets.

The README previously displayed a "72 passing" badge. This documentation update removes the pass-count assertion from the badge because no fresh test run was performed here. A current test count and pass result must be taken from a CI run tied to a specific commit.

### 12.3 Historical load-test evidence

The `load-test/README.md` records a test date of **7 October 2026** and reports the following before/after observations:

| Metric | Before | After |
|---|---:|---:|
| Sequential benchmark throughput (30 devices, `bench.js`) | 188 operations/s | 315 operations/s |
| Failures in full test | 1,052 | 43 |
| Expense recording latency in the described normal-use scenario | about 6 s | 0.006 s |
| Server-to-device data volume | 1.2 GB | 96 MB |
| Peak memory | 540 MB | 136 MB |

These are values recorded in the repository's load-test documentation. They are not independently reproduced by this study and should always be accompanied by the exact scripts, report artifacts, environment, and test date.

The same load-test README records remaining constraints: a single server isolate/core and failures under a high concurrent-connection condition. The report describes the tested scenario as far beyond ordinary shop use, but production capacity still requires a current repeatable benchmark.

### 12.4 Limitations and risks

1. Firebase rules include public read access for selected tracking documents by token; token entropy, data minimization, expiry, and abuse protections require review.
2. Firestore rules and Firebase configuration must be checked against the deployed project and actual security posture.
3. Local server binding and Windows firewall rules require review for the shop's network threat model.
4. Backup integrity and restore behavior must be tested on real release builds.
5. The license-maker private key must remain outside the repository and be managed securely.
6. Multi-branch synchronization and offline recovery need repeatable conflict and idempotency tests.
7. The README feature list does not prove every workflow is complete.
8. No current CI/test run or independent penetration test was performed in this documentation pass.

## 13. Discussion, recommendations, and future development

1. Maintain an explicit release matrix for Windows and Android.
2. Automate tests for ticket lifecycle, payment, stock, returns, and permission boundaries.
3. Add repeatable backup/restore acceptance tests.
4. Test network isolation, local API exposure, and firewall behavior.
5. Review Firestore token-based access, expiry, and abuse limits.
6. Document branch synchronization conflict handling and idempotency guarantees.
7. Repeat k6 tests using versioned scripts, fixed environment, and stored raw results.
8. Keep licensing private keys outside source control and rotate signing material through a documented process.
9. Add dependency license inventory and provenance notices.
10. Separate the FixTrack product brand from third-party code and individual contributor rights.

## 14. References, appendices, diagrams, and links

### Primary sources

- [Repository](https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al)
- [Main README](https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al/blob/main/README.md)
- [Flutter manifest](https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al/blob/main/source/pubspec.yaml)
- [Local API server](https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al/blob/main/source/lib/src/server/api_server.dart)
- [SQLite database layer](https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al/blob/main/source/lib/src/server/db.dart)
- [Firebase synchronization](https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al/blob/main/source/lib/src/server/firebase_sync.dart)
- [Firestore rules](https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al/blob/main/source/firebase/firestore.rules)
- [Automated tests](https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al/tree/main/source/test)
- [Load-test reports](https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al/tree/main/load-test)
- [Windows installer](https://github.com/M-GH-AL-Business-Systems/FixTrack.m.gh.al/blob/main/source/installer/fixtrack.iss)

### Technical references

- [Flutter](https://docs.flutter.dev/)
- [Dart](https://dart.dev/guides)
- [SQLite](https://www.sqlite.org/docs.html)
- [Shelf](https://pub.dev/packages/shelf)
- [Firebase documentation](https://firebase.google.com/docs)
- [Firestore Security Rules](https://firebase.google.com/docs/firestore/security/get-started)
- [k6 documentation](https://grafana.com/docs/k6/latest/)

### M.GH.AL Technology Ecosystem

Part of the M.GH.AL Technology Ecosystem.

Developed and maintained by Mohammed Ghaleb Alaosimi.

- Portfolio: https://mghalaosimi-web.vercel.app
- GitHub: https://github.com/mghalaosimi-web
- LinkedIn: https://www.linkedin.com/in/mohammed-alaosimi-038155443/
- ORCID: https://orcid.org/0009-0000-6007-3170
- Credly: https://www.credly.com/users/mohammed-ghaleb-al-aosimi
- Instagram: https://www.instagram.com/q_v94/
- TikTok: https://www.tiktok.com/@m.gh.al.2006

### Owner-confirmed rights context

The owner confirms that FixTrack is being developed under a paid development arrangement. This statement is recorded as project context only. It does not establish whether the contract transfers copyright, grants a license, assigns ownership of deliverables, or preserves rights in pre-existing components. Those distinctions must be established from the applicable agreement. The repository's Git history and all third-party notices must remain intact.

---

*This study is a repository-based technical review. It is not a legal opinion, production acceptance report, or independent security certification.*
