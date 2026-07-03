---
title: "LTI — Guidance Modernization Preview Summary"
subtitle: "T-SQL → C# / .NET 8 + MongoDB · Inference-Bounded Preview"
engagement: "lti-midtree"
date: "2026-07-03"
---

**Engagement:** lti-midtree &nbsp;/&nbsp; **Offering:** Application Modernization (AMP) preview
&nbsp;/&nbsp; **Source:** T-SQL (SQL Server, database `Guidance`) &nbsp;/&nbsp;
**Target:** C# / .NET 8 + MongoDB

> **Scope note — this is a preview on an inferred schema.** LTI provided **two
> stored procedures only** — no table DDL and no application source — as a
> preview to see the modernization output AMP can produce. Every table, entity,
> MongoDB collection, and bounded-context boundary in this document was
> **inferred from how the two procedures use them**, not from a shipped data
> model. The modernized code faithfully reproduces the **traced behaviour** of
> the two procedures and passes a full parity/unit/integration test suite against
> real MongoDB, but the underlying schema is best-effort inference. This is a
> demonstration of achievable output on a constrained input — **not a
> production-ready deliverable**.

## 1. Executive Summary

- **What was converted.** Two SQL Server stored procedures
  (**~1,285 lines of T-SQL**) — `sproc_Portfolio_Lead_Screen_Dataload`
  (multi-result-set reporting) and `sproc_Guidance_UpdateRevenueInRevenueDrive`
  (revenue update) — translated into **two C# / .NET 8 service classes** backed
  by **MongoDB** via the official MongoDB .NET driver.
- **Topology first.** The source spanned a **three-database topology**
  (`Guidance` + `DeliveryPlatform_ST3` + `DP_Interface`) reached via cross-database
  references. It was collapsed into a single-database, three-schema layout — 128
  cross-database references rewritten — so the logic could be deployed and traced
  intact on one server.
- **Testing.** **21 / 21 tests green** across three independently generated
  suites — **6 parity**, **8 unit**, **7 integration** (the integration suite
  runs against a real MongoDB in a container).
- **Code quality.** Static-analysis quality gate **PASS** — **86.8 % line
  coverage**, **0 vulnerabilities / 0 bugs / 0 code smells / 0 security
  hotspots**, **0 % duplication**.
- **Data model.** Schema analysis produced **33 MongoDB collections** (one per
  inferred source table). Data was migrated into MongoDB via Relational Migrator
  — **32 collections populated, 90 documents** loaded and validated.
- **Analysis methodology.** Dockerized SQL Server deploy → DML state tracing +
  T-SQL coverage (**99.7 %**) → foreign-key inference → schema analysis
  (Relational Migrator) → dependency-graph analysis (**192 nodes / 120 edges**) →
  domain decomposition (**5 bounded contexts**) → AI-assisted translation →
  quality gate → domain-aligned restructure.
- **Domain-aligned delivery.** A second, domain-organized project
  (`dotnet_domainified/`) was produced and verified **functionally equivalent**
  to the baseline (21/21 tests, quality gate PASS), demonstrating a clean
  bounded-context layout without touching the working baseline.
- **No host dependencies.** Every stage — source DB, MongoDB, tests, quality gate
  — runs in Docker. No host-side SDK install is required to validate.

## 2. What Was Built

### .NET Projects

| Project | Purpose |
|---------|---------|
| `LtiMidtree.Api` | The modernized service layer — entities, repository, and the two translated procedure services. |
| `LtiMidtree.Tests.Parity` | HTTP-contract parity tests against the traced golden result sets. |
| `LtiMidtree.Tests.Unit` | Service-logic tests against the interface contract (mocked repository). |
| `LtiMidtree.Tests.Integration` | Repository-logic tests against a real MongoDB (containerized). |

### Service Classes

| Service | Source T-SQL procedure | Purpose |
|---------|------------------------|---------|
| `DpGuidanceEntityParentService` | `sproc_Portfolio_Lead_Screen_Dataload` | User-scoped, multi-read reporting dataload; returns five result sets in the response envelope; writes only the exit-audit execution timestamp. |
| `DpGuidanceProjectRevenueGuidanceDriveService` | `sproc_Guidance_UpdateRevenueInRevenueDrive` | Current-period read plus a faithful write-through to the revenue-guidance-drive collection, stamping `Updated_Date` from the server clock. |

Repository access is unified behind `IProcedureRepository` (real
`FindAsync` / `UpdateAsync` / `InsertDocumentAsync` against MongoDB).

### Stored Procedure Complexity Distribution

Every translated procedure bucketed by source-language line count:

| Bucket | # of SPs | Total LOC | % of LOC |
|--------|----------|-----------|----------|
| < 100 lines | 0 | 0 | 0% |
| 100–300 lines | 0 | 0 | 0% |
| 300–500 lines | 0 | 0 | 0% |
| > 500 lines | 2 | ~1,285 | 100% |
| **Total** | **2** | **~1,285** | **100%** |

**Implications for effort estimation:**

- This preview is **entirely long-tail**: both procedures exceed 500 source lines
  (626 and 659), so all of the translation effort sat in the ">500" band. There
  is no "quick win" short-proc population here — every proc was a substantial
  translation.
- The two procedures are **structurally different workloads**: one is a
  multi-result-set reporting read (five result sets, heavy cross-table joins),
  the other a targeted revenue update. That split is why the pilot produced
  exactly two service classes with distinct shapes rather than a uniform batch.
- Neither procedure is a "monster" beyond ~660 lines; both were translated as
  single agentic units without decomposition.
- **LOC source:** `wc -l` over the two source procedure files
  (`analysis/procedures/dbo.*.StoredProcedure.sql`): 626 + 659 = 1,285 lines.
  Reproducible from the shipped source.

### MongoDB Document Model

Schema analysis produced **33 top-level collections**, one per inferred source
table (reference-only 1:1 model — see the caveat below). Representative
collections:

| Collection | Inferred entity | Purpose |
|------------|-----------------|---------|
| `dpGuidanceEntityParent` | DP Guidance Entity (parent) | Aggregate read root for the reporting procedure. |
| `dpGuidanceProjectRevenueGuidanceDrive` | Project revenue guidance drive | Target of the revenue-update write-through. |
| `dpGuidanceEntityChild` | DP Guidance Entity (child) | User/role-scoped child rows for reporting. |
| `dpGuidanceMasterAccess` | Master access | Access-control rows joined during reporting. |
| `dpGuidanceSbuPlCommitUserDetail` | SBU/PL commit user detail | User-scope resolution. |
| `dpActuals` | Actuals | Billed-hours / actuals inputs. |
| … | … | 27 further inferred collections (adjustments, contracted-revenue, high-prob, opportunity drives, milestone revenue, estimation drives, settings, lookups). |

> **Reference-only model.** The keyless inferred schema (0 primary keys / 0
> foreign keys) gave the mapping tool no join key to embed on, so the model is a
> flat 1:1 table→collection mapping. The full mapping is in the `.relmig` project
> (see § 8); embedding recommendations are recorded there for optional manual
> apply once real keys exist.

### Marquee Transformation

The headline win is the **three-database → single-database collapse**. The
procedures reached across `Guidance`, `DeliveryPlatform_ST3`, and `DP_Interface`
via three-part and cross-database references. AMP rewrote **128 cross-database
references** (43 three-part `db.schema.obj`, 85 two-part `dbo.obj`) into a single
collapsed database with three logical schemas, so the two procedures could be
deployed, traced, and modernized as one coherent unit — no linked servers to
provision, no cross-server plumbing carried into MongoDB.

```mermaid
flowchart LR
    A[Guidance] --> C[Collapsed<br/>single DB<br/>3 schemas]
    B[DeliveryPlatform_ST3] --> C
    D[DP_Interface] --> C
    C --> E[MongoDB<br/>33 collections]
```

### Infrastructure (Docker services)

| Service | Role |
|---------|------|
| SQL Server | Source database (`Guidance`), deployed schema + procs for tracing and parity. |
| MongoDB | Target datastore for the modernized services and integration tests. |
| Relational Migrator | Table→collection mapping and data sync. |
| Dependency-graph store | Procedure dependency-graph analysis (192 nodes / 120 edges). |
| SonarQube | Static-analysis quality gate. |

## 3. Testing and Quality

### Test Suite

| Layer | Count | Infrastructure | Status |
|-------|-------|----------------|--------|
| Parity | 6 | Golden result sets from state tracing | ✅ 6/6 |
| Unit | 8 | Mocked repository (interface contract) | ✅ 8/8 |
| Integration | 7 | Real MongoDB (containerized) | ✅ 7/7 |
| **Total** | **21** | | **✅ 21/21** |

Each suite was generated **independently** of the translation step — the parity
suite from the traced goldens, the unit and integration suites from the traced
state before the translation agent wrote any service logic. The translation was
then driven to make all three green together, so the tests are a genuine contract
rather than tests the same agent wrote to agree with its own code. During this
process the tooling **caught three defects in the generated test contract** (a
clock-column classification gap, a novel-input argument/expected desync, and a
unit-vs-integration assignment) and corrected the tests — with **no change to the
service code** and no weakened assertions.

### State-Tracer Coverage

| Metric | Value |
|--------|-------|
| T-SQL statement coverage | **99.7 %** (1,020 of 1,023 statements) |
| Procedures instrumented | 2 |
| `sproc_Guidance_UpdateRevenueInRevenueDrive` | 100.0 % (470/470) |
| `sproc_Portfolio_Lead_Screen_Dataload` | 99.5 % (550/553) |
| Coverage target (bar) | 60.0 % |

### Code Quality

| Metric | Result |
|--------|--------|
| Quality gate | **PASS** |
| Line coverage | 86.8 % |
| Duplicated-lines density | 0.0 % |
| Vulnerabilities | 0 |
| Bugs | 0 |
| Code smells | 0 |
| Security hotspots | 0 |

### Running the Tests

```bash
cd dotnet
export DOCKER_API_VERSION=1.44
./run-tests.sh all      # parity + unit + integration → 21/21
```

## 4. How to Validate

No host-side SDK installs are required — everything runs in Docker.

1. **Start the source database.** Bring up SQL Server and deploy the collapsed
   schema + the two procedures (`analysis/docker-compose.yml`).
2. **Start MongoDB and sync data.** Bring up MongoDB and Relational Migrator, run
   the snapshot sync — 32 collections / 90 documents land in MongoDB.
3. **Run the tests.** `cd dotnet && DOCKER_API_VERSION=1.44 ./run-tests.sh all`
   → 21/21.
4. **Start the API.** Launch `LtiMidtree.Api` against the synced MongoDB.
5. **Manual verification.** Exercise the reporting and revenue-update endpoints
   and compare the returned envelopes against the traced goldens.

## 5. How It Was Built

```mermaid
flowchart TB
    S[2 T-SQL procedures] --> N[Source normalize +<br/>3-DB topology collapse]
    N --> D[Dockerized SQL Server deploy<br/>36 inferred tables]
    D --> T[DML state tracing +<br/>coverage 99.7%]
    T --> F[FK inference<br/>11 relationships]
    F --> SH[Schema analysis →<br/>Relational Migrator]
    SH --> SY[Data sync →<br/>32 collections / 90 docs]
    SY --> G[Dependency graph<br/>192 nodes / 120 edges]
    G --> DM[Domain decomposition<br/>5 bounded contexts]
    DM --> X[AI-assisted translation<br/>→ 2 C# services]
    X --> Q[Quality gate PASS]
    Q --> R[Domain-aligned restructure<br/>EQUIVALENT]
```

- **Dockerized source database.** SQL Server stood up in a container; the
  collapsed schema (36 inferred tables) and both procedures deployed and
  validated (10/10 checks).
- **State tracing + golden files.** DML-level tracing over six scenarios produced
  golden result sets and DML goldens; T-SQL coverage reached **99.7 %** against a
  60 % bar.
- **Schema analysis (Sherlock).** Analyzed 34 inferred tables into 8 relationship
  clusters, producing the initial 20-collection recommendation.
- **Relational Migrator (data sync).** Materialized the model as 33 standalone
  collections and synced live data — **32 populated, 90 documents** — validating
  the mapping against real rows.
- **Domain decomposition (Domainify).** Structural analysis of the inferred
  schema produced **5 bounded contexts** (Revenue Guidance at account and project
  grain, Revenue Reporting, Guidance Workflow, Guidance Estimation), 34/34
  entities covered, flow-containment 100 %. Full breakdown is in the domain
  dashboard (see § 8).
- **AI-assisted translation.** The T-SQL logic was translated to idiomatic C# +
  MongoDB operations, driven by the three independent test suites until all 21
  passed.

## 6. What Remains

This preview intentionally covered **two procedures** to demonstrate output
quality. A full engagement would extend across the rest of the estate.

| Item | Status |
|------|--------|
| The 2 preview procedures (reporting + revenue update) | ✅ Modernized, tested, quality-gated |
| Remaining LTI Guidance procedures | Not in scope (not shipped) |
| Real table DDL / schema | Not shipped — schema was inferred from procedure usage |
| Application / UI source | Not shipped — no frontend in scope |
| Embedded MongoDB document model | Deferred — needs real keys to embed on (currently reference-only) |

**Architecture challenges (all rooted in the procedures-only input):**

- **No shipped DDL** — 36 tables are inferred stubs (mostly string-typed, 0
  PK/FK). Foreign keys were inferred behaviourally (11 relationships) and
  documented, not deployed as constraints.
- **Cross-database topology** — handled by collapse, but a full engagement would
  reconcile the external `DeliveryPlatform_ST3` / `DP_Interface` boundaries
  against their real owning systems.

**Deployment strategy:** a full modernization would follow a Strangler-Fig
approach — stand the modernized services alongside the legacy procedures and cut
traffic over per capability as parity is proven, exactly as demonstrated here at
the two-procedure scale.

## 7. Architecture Going Forward

The engagement organized work into **Modernization Units (MUs)**; that label is
engagement vocabulary (it captured *how the translation was sequenced and
parity-tested*) and is preserved only in the gate reviews and chain summaries
under `analysis/`. **The "MU N" labels have been removed from code, comments, and
any UI.** Going forward the operating vocabulary is **Module** (a vertical slice),
**Bounded Context** (a group of modules), and **Contract** (a cross-module
interface).

**Bounded Context → Module map** (domain-aligned project `dotnet_domainified/`):

| Bounded Context | Modules | Notes |
|---|---|---|
| **Revenue Guidance — Project grain** | `DpGuidanceProjectRevenueGuidanceDriveService`, `DpGuidanceEntityParentService` | The only code-bearing context — both translated services live here (8 entities + 4 ACL read ports). |
| **Revenue Guidance — Account grain** | _entity-only_ | 10 inferred entities; distinct from Project grain by aggregate grain. |
| **Guidance Workflow** | _entity-only_ | 6 inferred entities (highest cohesion). |
| **Guidance Estimation** | _entity-only_ | 4 inferred entities. |
| **Revenue Reporting** | _entity-only_ | 5 inferred entities (low-cohesion catch-all; inference artifact). |

**The Contracts rule (load-bearing).** Every cross-context read goes through an
ACL read-port interface declared in the code-bearing context —
`IWorkflowReadPort`, `IEstimationReadPort`, `IReportingReadPort`,
`IAccountRevenueReadPort`. Because both procedures are single-aggregate *writers*
(zero write-seams), the cross-context access surface is entirely read-only ports;
no service was split.

| Contract | Implemented by | Consumed by |
|---|---|---|
| `IWorkflowReadPort` | Shared repository | Both project-grain services |
| `IEstimationReadPort` | Shared repository | Project-grain services |
| `IReportingReadPort` | Shared repository | Reporting service |
| `IAccountRevenueReadPort` | Shared repository | Project-grain services |

**Future refactor candidates:**

- The four entity-only contexts have no owning service yet — decide their
  ownership when a second wave of procedures lands.
- `Revenue Reporting` (grade D) is the most likely context to dissolve/merge once
  real keys exist.
- The document model is reference-only — with real keys, the adjustment
  parent/child tables are the natural first embedding candidates.
- The two "Revenue Guidance" contexts share a business name; keep them distinct
  by grain or merge deliberately.

Full detail: the carry-forward architecture README at
[`dotnet_domainified/src/README.md`](https://github.com/10gen/modfac-mono/blob/main/engagements/lti-midtree/dotnet_domainified/src/README.md).

## 8. Reference Documents

| Artifact | Location |
|----------|----------|
| Modernization flow diagram | [`modernization-flow/index.html`](modernization-flow/index.html) |
| Domain decomposition dashboard | [`domainify/index.html`](domainify/index.html) |
| State-tracer coverage report | [`coverage/index.html`](coverage/index.html) |
| Aggregated test report (parity/unit/integration) | [`tests/index.html`](tests/index.html) |
| Carry-forward architecture README | [`dotnet_domainified/src/README.md`](https://github.com/10gen/modfac-mono/blob/main/engagements/lti-midtree/dotnet_domainified/src/README.md) |
| Modernized service source | [`dotnet/src/LtiMidtree.Api/Services`](https://github.com/10gen/modfac-mono/tree/main/engagements/lti-midtree/dotnet/src/LtiMidtree.Api/Services) |
| Domain-aligned project | [`dotnet_domainified/`](https://github.com/10gen/modfac-mono/tree/main/engagements/lti-midtree/dotnet_domainified) |
| Source T-SQL procedures | [`analysis/procedures/`](https://github.com/10gen/modfac-mono/tree/main/engagements/lti-midtree/analysis/procedures) |
| MongoDB mapping (`.relmig`) | [`analysis/relmig-sync/output/dbo.references-cased.relmig`](https://github.com/10gen/modfac-mono/blob/main/engagements/lti-midtree/analysis/relmig-sync/output/dbo.references-cased.relmig) |
