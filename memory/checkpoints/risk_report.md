# sn_nowassist_freeform_triage Risk Report

**Product:** sn_nowassist_freeform_triage  
**Scope:** x_sn_nowassist_freeform_triage  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Last Updated:** 2026-06-02  

---

## 1. Risk Register — 12 Risks (R01–R12)

### R01 — ServiceNow API Rate Limiting
| Attribute | Value |
|-----------|-------|
| **Severity** | P1-High |
| **Likelihood** | Medium (40%) |
| **Impact** | High — batch processing halts; tickets not created |
| **Category** | Infrastructure / Platform |
| **Mitigation** | Implement exponential backoff with jitter; use delta/incremental scanning to reduce API call volume; respect `Retry-After` headers; configurable batch sizes |
| **Status** | 🟡 Open — backoff not yet implemented |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Q3 2026 (v1.1) |

### R02 — Credential Leakage
| Attribute | Value |
|-----------|-------|
| **Severity** | P0-Critical |
| **Likelihood** | Low (10%) |
| **Impact** | Critical — full instance compromise; data breach; compliance violation |
| **Category** | Security |
| **Mitigation** | Credentials passed via CLI args only (never hardcoded); no `.env` file in repo; `.gitignore` excludes `.env`; planned: `git-secrets`/`truffleHog` in CI; planned: OAuth2 support to eliminate Basic Auth |
| **Status** | 🟢 Mitigated — no plaintext creds in source |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Immediate (done) |

### R03 — Scope Collision with Other Applications
| Attribute | Value |
|-----------|-------|
| **Severity** | P2-Medium |
| **Likelihood** | Low (5%) |
| **Impact** | Medium — naming conflicts; table name clashes; role collisions |
| **Category** | Platform / Architecture |
| **Mitigation** | Unique scope prefix `x_sn_nowassist_freeform_triage`; ServiceNow namespace isolation; validate before installation |
| **Status** | 🟢 Mitigated — unique scope prefix |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Immediate (done) |

### R04 — Large Table Scans Causing Timeouts
| Attribute | Value |
|-----------|-------|
| **Severity** | P1-High |
| **Likelihood** | Medium (35%) |
| **Impact** | High — 50k+ record tables cause 30s timeout; partial data loss; retry storms |
| **Category** | Performance / Scalability |
| **Mitigation** | Chunked pagination (`sysparm_limit` + `sysparm_offset`); configurable batch size (default 500); 30-second HTTP timeout per call; delta scanning to avoid full-table reads |
| **Status** | 🟡 Open — chunking not yet implemented in Python layer |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Q3 2026 (v1.1) |

### R05 — Incompatible Future ServiceNow Release
| Attribute | Value |
|-----------|-------|
| **Severity** | P2-Medium |
| **Likelihood** | Low (15%) |
| **Impact** | Medium — app breaks on upgrade; need emergency patch |
| **Category** | Platform / Compatibility |
| **Mitigation** | Pin supported releases (Xanadu+, ZURICH); multi-version CI matrix; regression test suite; compatibility testing before each major ServiceNow upgrade |
| **Status** | 🟡 Open — CI matrix not yet built |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Q4 2026 (v1.2) |

### R06 — No CI/CD Pipeline
| Attribute | Value |
|-----------|-------|
| **Severity** | P1-High |
| **Likelihood** | High (90%) — absent means no guardrails |
| **Impact** | High — untested code reaches production; regressions undetected |
| **Category** | DevOps / Quality |
| **Mitigation** | Add GitHub Actions workflow: lint (flake8), test (pytest), license check, secret scan; require passing CI before merge |
| **Status** | 🔴 Critical — no CI pipeline exists |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Q3 2026 (v1.1) |

### R07 — Incomplete Test Coverage
| Attribute | Value |
|-----------|-------|
| **Severity** | P1-High |
| **Likelihood** | High (85%) — current 10 tests cover happy paths only |
| **Impact** | High — edge cases untested; regressions possible |
| **Category** | Quality |
| **Mitigation** | Expand test suite to 15+ scenarios; add integration tests against mock ServiceNow; add edge case tests (empty input, null values, 50k records, special chars, timeout simulation) |
| **Status** | 🟡 Open — 10 tests pass; coverage incomplete |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Q3 2026 (v1.1) |

### R08 — Performance Untested at Scale
| Attribute | Value |
|-----------|-------|
| **Severity** | P2-Medium |
| **Likelihood** | Medium (50%) |
| **Impact** | Medium — slow response times under load; user dissatisfaction |
| **Category** | Performance |
| **Mitigation** | Run load tests: 100 concurrent triage calls, 50k+ record batches; benchmark and set SLAs; profile hot paths |
| **Status** | 🔴 Open — no performance benchmarks exist |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Q4 2026 (v1.2) |

### R09 — Hardcoded URLs in Source
| Attribute | Value |
|-----------|-------|
| **Severity** | P2-Medium |
| **Likelihood** | Low (10%) |
| **Impact** | Medium — dev URLs leak to production; environment confusion |
| **Category** | Configuration |
| **Mitigation** | All URLs passed via CLI args (`--instance`); no hardcoded endpoints; `instance_url` configurable per invocation |
| **Status** | 🟢 Mitigated — CLI-based configuration |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Immediate (done) |

### R10 — Single Point of Failure (Single-Threaded Batch)
| Attribute | Value |
|-----------|-------|
| **Severity** | P2-Medium |
| **Likelihood** | Medium (40%) |
| **Impact** | Medium — one failure stops entire batch; no partial progress tracking |
| **Category** | Architecture / Resilience |
| **Mitigation** | Add per-item error isolation; continue on failure mode; optional thread pool for parallel processing; progress checkpoints |
| **Status** | 🟡 Open — batch stops on first exception |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Q4 2026 (v1.2) |

### R11 — No Structured Logging or Observability
| Attribute | Value |
|-----------|-------|
| **Severity** | P2-Medium |
| **Likelihood** | High (70%) |
| **Impact** | Medium — difficult debugging; no production visibility |
| **Category** | Observability |
| **Mitigation** | Add Python `logging` module with structured output; correlation IDs per triage request; health-check endpoint metrics; log levels (DEBUG/INFO/WARN/ERROR) |
| **Status** | 🔴 Open — print() only; no logging framework |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Q3 2026 (v1.1) |

### R12 — Missing Input Validation on Free-Form Text
| Attribute | Value |
|-----------|-------|
| **Severity** | P3-Low |
| **Likelihood** | Medium (30%) |
| **Impact** | Low — oversized input could slow processing; no injection risk (keyword match only) |
| **Category** | Input Validation |
| **Mitigation** | Cap input text length (e.g., 10KB); validate input is string type; strip control characters; reject binary input |
| **Status** | 🟡 Open — no length limits |
| **Owner** | Vladimir Kapustin |
| **Target Resolution** | Q3 2026 (v1.1) |

---

## 2. Risk Summary by Severity

| Severity | Count | Risks |
|----------|-------|-------|
| P0-Critical | 1 | R02 (Credential Leakage) |
| P1-High | 4 | R01 (Rate Limiting), R04 (Timeouts), R06 (No CI/CD), R07 (Incomplete Tests) |
| P2-Medium | 6 | R03 (Scope Collision), R05 (Future Release), R08 (Performance), R09 (Hardcoded URLs), R10 (Single Point of Failure), R11 (Observability) |
| P3-Low | 1 | R12 (Input Validation) |

**Status Distribution:**
- 🟢 Mitigated: 3 (R02, R03, R09)
- 🟡 Open: 6 (R01, R04, R05, R07, R10, R12)
- 🔴 Critical/Action Required: 3 (R06, R08, R11)

---

## 3. Risk Trend Chart (ASCII)

```
Risk Severity Trend (2026 Quarters)
========================================
           Q1      Q2      Q3      Q4
P0-Crit    ██      █       _       _
P1-High    ████    ████    ██      █
P2-Med     ██████  ██████  ████    ███
P3-Low     ██      ██      ██      █

Legend: █ = active  _ = resolved
Target: All P0 resolved Q2; P1 reduced 50% by Q4; P2 reduced 33% by Q4
```

---

## 4. Quarterly Mitigation Roadmap

### Q3 2026 (v1.1)
| Risk | Action | Expected Outcome |
|------|--------|-----------------|
| R01 | Implement exponential backoff + delta scanning | API rate limit resilience |
| R04 | Chunked pagination (500/batch); configurable | No timeouts under 50k records |
| R06 | GitHub Actions CI: lint, test, license check | Automated quality gates |
| R07 | Expand test suite to 15+ scenarios | Improved coverage |
| R11 | Add Python logging module; correlation IDs | Production observability |
| R12 | Input length caps + validation | Safe input handling |

### Q4 2026 (v1.2)
| Risk | Action | Expected Outcome |
|------|--------|-----------------|
| R05 | Multi-version CI matrix for ServiceNow releases | Cross-version compatibility verified |
| R08 | Load tests: 100 concurrent, 50k records | Performance SLAs established |
| R10 | Per-item error isolation + optional thread pool | Resilient batch processing |

---

## 5. Risk Acceptance

The following risks are accepted as inherent to the current architecture and will not be actively mitigated:

| Risk | Rationale |
|------|-----------|
| Basic Auth vs OAuth2 | OAuth2 planned for v1.2; Basic Auth is the ServiceNow standard for REST API access and is acceptable for development |
| Single-user CLI | Multi-tenancy is out of scope; the CLI is designed for single-administrator use per invocation |

---

*Copyright (C) 2026 Vladimir Kapustin — SPDX-License-Identifier: AGPL-3.0*
