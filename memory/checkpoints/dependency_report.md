# sn_nowassist_freeform_triage Dependency Report

**Product:** sn_nowassist_freeform_triage  
**Scope:** x_sn_nowassist_freeform_triage  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Last Updated:** 2026-06-02  

---

## 1. ServiceNow Platform Dependencies

### 1.1 Required Plugins

| Plugin ID | Plugin Name | Version | Criticality | Purpose |
|-----------|-------------|---------|-------------|---------|
| `com.glide.rest.api` | REST API Plugin | Activated by default | P0-Critical | Enables REST endpoints for ticket creation |
| `com.snc.app_store` | Application Repository | Activated by default | P1-High | Required for scoped app installation |
| `com.glide.scripting` | Server-side Scripting | Core platform | P0-Critical | Script Includes and Business Rules runtime |

### 1.2 Required Tables

| Table | Type | Purpose | Access Level |
|-------|------|---------|-------------|
| `sc_request` | Service Catalog | Target table for triage ticket creation | Write (POST) |
| `sys_properties` | System | Application configuration storage | Read/Write |
| `sys_log` | System | Audit and debug logging | Write |
| `sys_user` | System | User identity verification | Read |
| `sys_audit` | System | Audit trail queries | Read |

### 1.3 Required Roles

| Role | Scope | Purpose | Assignment |
|------|-------|---------|------------|
| `x_sn_nowassist_freeform_triage.admin` | Application | Full access: config, deploy, reports | ServiceNow admins |
| `x_sn_nowassist_freeform_triage.user` | Application | Read-only: view reports, health check | End users, managers |
| `x_sn_nowassist_freeform_triage.api` | Application | Service account: CI/CD pipeline access | Automation accounts |
| `snc_internal` | Platform | Base platform access (inherited) | All authenticated users |

---

## 2. Python Runtime Dependencies

### 2.1 Core Dependencies (Runtime)

| Package | Version | Purpose | Required | License |
|---------|---------|---------|----------|---------|
| `requests` | >=2.28.0 | HTTP client for ServiceNow REST API | ✅ Required | Apache-2.0 |
| `json` | stdlib | JSON serialization for reports | ✅ Built-in | PSF |
| `re` | stdlib | Regular expressions for keyword extraction | ✅ Built-in | PSF |
| `argparse` | stdlib | CLI argument parsing | ✅ Built-in | PSF |
| `typing` | stdlib | Type hints (List, Dict, Tuple, Optional) | ✅ Built-in | PSF |
| `os` | stdlib | Filesystem operations, path handling | ✅ Built-in | PSF |
| `sys` | stdlib | Path manipulation, exit codes | ✅ Built-in | PSF |
| `tempfile` | stdlib | Temporary files for test fixtures | ✅ Built-in | PSF |

### 2.2 Test Dependencies

| Package | Version | Purpose | Required | License |
|---------|---------|---------|----------|---------|
| `pytest` | >=7.0.0 | Test framework | ✅ For testing | MIT |
| `pytest-cov` | >=4.0.0 | Coverage reporting | ⚪ Optional | MIT |

### 2.3 External Integrations

| Integration | Protocol | Authentication | Purpose | Status |
|-------------|----------|---------------|---------|--------|
| ServiceNow REST API | HTTPS | Basic Auth | Ticket creation, data queries | ✅ Active |
| ServiceNow Table API | HTTPS/REST | Basic Auth | Direct table access (`/api/now/table/`) | ✅ Active |
| BYOK Providers (optional) | HTTPS/REST | API Key / OAuth2 | Bring-your-own-key for custom AI triage | ⚪ Future (v2.0) |
| Slack/Teams (inbound) | Webhook | Not in scope | Free-form text source (external to this app) | ⚪ External |

---

## 3. Version Compatibility Matrix

### 3.1 Python Versions

| Python Version | Status | Notes |
|---------------|--------|-------|
| 3.10 | ✅ Supported | Minimum version; f-strings and type hints required |
| 3.11 | ✅ Supported | All tests pass |
| 3.12 | ✅ Tested | pytest 9.0.3 verified; __pycache__ present |
| 3.13 | ⚠️ Untested | Expected to work; no breaking changes anticipated |
| 3.9 | ❌ Unsupported | Missing `list[str]` type hint syntax (PEP 585) |

### 3.2 ServiceNow Releases

| Release | Status | Notes |
|---------|--------|-------|
| Washington DC | ✅ Compatible | REST API unchanged |
| Xanadu | ✅ Target | Primary development target |
| ZURICH | ✅ Target | Developer instance baseline |
| Yokohama | ⚠️ Planned | Compatibility testing scheduled Q3 2026 |
| San Diego & earlier | ❌ Unsupported | REST API differences; use Table API fallback |

### 3.3 Operating Systems

| OS | Status | Notes |
|----|--------|-------|
| Linux (Ubuntu 22.04+) | ✅ Primary | Development and CI environment |
| macOS (14+) | ✅ Compatible | POSIX paths; BSD variants tested |
| Windows 10/11 | ⚠️ Untested | Expected to work with Python from python.org |

---

## 4. Integration Points

### 4.1 ServiceNow REST API

| Endpoint | Method | Purpose | Rate Limit |
|----------|--------|---------|------------|
| `/api/now/table/sc_request` | POST | Create service catalog request | Instance-configured |
| `/api/now/table/incident` | GET | Fetch incident data for analysis | Instance-configured |
| `/api/now/table/sys_properties` | GET | Read application configuration | Instance-configured |
| `/api/x_sn_nowassist_freeform_triage/scan` | POST | Trigger scoped scan (future) | N/A |
| `/api/x_sn_nowassist_freeform_triage/health` | GET | Health check endpoint (future) | N/A |

### 4.2 CI/CD Pipeline

| Component | Tool | Purpose |
|-----------|------|---------|
| Source Control | GitHub (`vladarchitectservicenow-oss/sn_nowassist_freeform_triage`) | Version control, code review |
| CI | GitHub Actions | Lint, test, license check |
| Test Runner | pytest | Unit + integration tests |
| Linter | flake8 / pylint | Code quality (planned) |
| Secret Scanner | truffleHog / git-secrets | Credential leak detection (planned) |

### 4.3 Monitoring & Observability

| Tool | Integration Point | Data |
|------|-------------------|------|
| ServiceNow sys_log | Script Includes | Execution logs, error traces |
| Health endpoint | GET /health | JSON: status, last_scan, records_processed, errors |
| GitHub Actions logs | CI pipeline | Test results, lint output |
| Splunk/Datadog | sys_log export | Structured JSON log ingestion (future) |

---

## 5. Dependency Risk Assessment

| Risk ID | Dependency | Risk | Severity | Mitigation |
|---------|------------|------|----------|------------|
| D01 | `requests` library | Version incompatibility | P2-Medium | Pin major version; test on upgrade |
| D02 | ServiceNow REST API | Rate limiting | P1-High | Implement exponential backoff; delta scanning |
| D03 | ServiceNow release upgrade | API breaking changes | P1-High | Regression test suite; multi-version CI matrix |
| D04 | `sc_request` table schema change | Field removal/rename | P2-Medium | Schema validation before POST; graceful fallback |
| D05 | Python 3.9 EOL | Cannot support older environments | P3-Low | Document minimum version clearly |
| D06 | Network connectivity | Instance unreachable | P1-High | Timeout handling; mock-mode fallback for testing |
| D07 | Basic Auth deprecation | ServiceNow may require OAuth2 | P2-Medium | OAuth2 support planned for v1.2 |
| D08 | Single-threaded batch | Scaling bottleneck | P2-Medium | Thread pool optional in v1.1 |

---

## 6. Dependency Graph (ASCII)

```
sn_nowassist_freeform_triage
│
├── Python 3.10+ Runtime
│   ├── requests >=2.28.0 (HTTP client)
│   ├── argparse (stdlib) ── CLI interface
│   ├── json (stdlib) ── Report serialization
│   ├── re (stdlib) ── Keyword extraction
│   └── typing (stdlib) ── Type annotations
│
├── ServiceNow Platform
│   ├── REST API Plugin (com.glide.rest.api)
│   ├── Table: sc_request
│   ├── Table: sys_properties
│   ├── Table: sys_log
│   └── Scoped Roles (admin/user/api)
│
├── Test Infrastructure
│   ├── pytest >=7.0.0
│   └── pytest-cov >=4.0.0 (optional)
│
└── CI/CD
    └── GitHub Actions
        ├── Python setup
        ├── pip install
        ├── pytest
        └── (planned) flake8, truffleHog
```

---

*Copyright (C) 2026 Vladimir Kapustin — SPDX-License-Identifier: AGPL-3.0*
