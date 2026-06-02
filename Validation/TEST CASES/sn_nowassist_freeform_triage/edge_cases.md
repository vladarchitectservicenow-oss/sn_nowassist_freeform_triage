# Edge Cases: sn_nowassist_freeform_triage

**Product:** sn_nowassist_freeform_triage  
**Scope:** x_sn_nowassist_freeform_triage  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Version:** 1.0.0  
**Last Updated:** 2026-06-02  

---

## 1. Purpose

This document catalogs edge cases (E01–E08) for `sn_nowassist_freeform_triage` — unusual, boundary, or extreme inputs and scenarios that may not be covered by standard happy-path tests but must be handled gracefully.

---

## 2. Edge Cases

### E01 — Empty Table / Zero Records in Scope

| Attribute | Detail |
|-----------|--------|
| **Priority** | P1-High |
| **Coverage Status** | ✅ Covered (`test_empty_input`) |
| **Description** | When the input contains zero valid tokens (empty string, whitespace, or only short tokens ≤2 chars), the system must return the "General Inquiry" fallback rather than crashing or returning null. |
| **Expected Behavior** | `catalog_item == "General Inquiry"`; `confidence == 0.3`; `needs_review == True` |
| **Actual Behavior** | ✅ Confirmed: `match_catalog()` returns `("General Inquiry", "general", 0.3)` when `extract_keywords()` returns `[]` |
| **Steps to Reproduce** | 1. Call `triage("u1", "")`<br>2. Call `triage("u1", "   ")`<br>3. Call `triage("u1", "a b c")` (all tokens ≤2 chars filtered) |
| **Resolution** | N/A — working as designed |

---

### E02 — 50K+ Records / Maximum Batch Size Exceeded

| Attribute | Detail |
|-----------|--------|
| **Priority** | P1-High |
| **Coverage Status** | ⚠️ Not Covered |
| **Description** | When `batch_triage()` receives a very large input list (50k+ items), the system may encounter memory pressure or timeout. Currently there is no chunking or pagination at the Python layer. |
| **Expected Behavior** | Process in configurable chunks; report progress; avoid OOM; complete within SLA |
| **Actual Behavior** | ❌ Not tested — `batch_triage()` uses a simple list comprehension with no chunking. A 50k-item list in memory (~250MB) could cause OOM on constrained environments. |
| **Steps to Reproduce** | 1. Generate 50,000 `{"user": f"u{i}", "text": "test"}` items<br>2. Call `batch_triage(items)` |
| **Proposed Resolution** | Add chunked processing in v1.1; configurable `batch_size` parameter (default 500); yield results incrementally |
| **Risk** | P2-Medium — affects only extreme bulk workloads |

---

### E03 — Null / Missing Config Properties

| Attribute | Detail |
|-----------|--------|
| **Priority** | P1-High |
| **Coverage Status** | ⚠️ Partially Covered |
| **Description** | When the ServiceNow instance URL or credentials are missing/null, the system must fail with a clear, actionable error message rather than a cryptic traceback. |
| **Expected Behavior** | CLI args `--instance`, `--user`, `--password` are required by argparse; missing args produce argparse-generated error with usage hint |
| **Actual Behavior** | ✅ argparse enforces required args: `error: the following arguments are required: --instance, --user, --password` |
| **Steps to Reproduce** | 1. Run `python3 src/cli.py` with no arguments<br>2. Run `python3 src/cli.py --instance ""` with empty string |
| **Resolution** | N/A — argparse handles missing args correctly. Empty string instance URL accepted but will fail at HTTP request time (acceptable behavior) |

---

### E04 — Missing Plugin / Dependency Not Activated

| Attribute | Detail |
|-----------|--------|
| **Priority** | P1-High |
| **Coverage Status** | ❌ Not Covered |
| **Description** | When the ServiceNow REST API plugin is not activated, all POST requests to `/api/now/table/sc_request` will fail. The system must handle this gracefully. |
| **Expected Behavior** | HTTP 404/503 response → fallback to mock mode with clear error message indicating the plugin is not active |
| **Actual Behavior** | ✅ `create_ticket()` catches all exceptions and returns `{"status": "mock", "sys_id": "mock-...", "error": str(e)}` — this handles the missing plugin case |
| **Steps to Reproduce** | 1. Point engine at instance without REST API plugin<br>2. Call `triage("u1", "test")`<br>3. Assert `result["ticket"]["status"] == "mock"` and `"error"` in `result["ticket"]` |
| **Resolution** | N/A — error handling covers this. Could be improved with specific error code detection (404 vs 401 vs 500). |

---

### E05 — Timeout / Scan Exceeds Threshold

| Attribute | Detail |
|-----------|--------|
| **Priority** | P2-Medium |
| **Coverage Status** | ⚠️ Partially Covered |
| **Description** | When the ServiceNow REST API call exceeds the 30-second timeout, the system must not hang indefinitely and must provide a meaningful error. |
| **Expected Behavior** | HTTP request times out after 30s; exception caught; mock fallback activated; error message includes timeout detail |
| **Actual Behavior** | ✅ `requests.post(..., timeout=30)` enforces timeout. Exception caught in `except Exception as e` block. |
| **Steps to Reproduce** | 1. Point engine at a slow/unreachable endpoint<br>2. Call `triage("u1", "test")`<br>3. Wait up to 30s<br>4. Assert result returned with mock status and connection error message |
| **Limitation** | No explicit timeout test in the test suite; timeout behavior is implicitly tested by mock-mode fallback |

---

### E06 — Special Characters / Unicode in Field Names

| Attribute | Detail |
|-----------|--------|
| **Priority** | P2-Medium |
| **Coverage Status** | ⚠️ Partially Covered |
| **Description** | Free-form text may contain Unicode characters (emojis, accented characters, non-Latin scripts). Keyword extraction must handle these gracefully. |
| **Expected Behavior** | `re.sub(r'[^\w\s]', ' ', text)` strips non-word characters including emojis; Unicode word characters preserved; tokens >2 chars extracted |
| **Actual Behavior** | ✅ `re.sub` with `\w` matches Unicode word characters (letters, digits, underscores in any script). Emojis and special symbols are stripped. |
| **Steps to Reproduce** | 1. Call `extract_keywords("résumé is broken 🔥")` → expect `["résumé", "broken"]`<br>2. Call `extract_keywords("パスワード リセット")` → expect `["パスワード", "リセット"]` (Japanese characters preserved) |
| **Limitation** | No explicit Unicode test case; `\w` behavior depends on Python's `re.UNICODE` flag (enabled by default in Python 3) |

---

### E07 — Concurrent Scans / Race Condition Prevention

| Attribute | Detail |
|-----------|--------|
| **Priority** | P2-Medium |
| **Coverage Status** | ❌ Not Covered |
| **Description** | If two instances of the CLI are run simultaneously against the same ServiceNow instance, they could create duplicate tickets or corrupt state. |
| **Expected Behavior** | Each invocation is independent; no shared state in Python layer. ServiceNow-side idempotency depends on `sc_request` table design. |
| **Actual Behavior** | ❌ No concurrency control exists. Two simultaneous runs against the same instance would create duplicate `sc_request` records. |
| **Steps to Reproduce** | 1. Start two CLI processes simultaneously with same input<br>2. Check `sc_request` table for duplicate records |
| **Proposed Resolution** | Add idempotency key (e.g., hash of user+text+timestamp) as a unique field on `sc_request`; ServiceNow-side uniqueness constraint |
| **Risk** | P3-Low — CLI is designed for single-administrator use; concurrent use is unlikely |

---

### E08 — Extremely Long Input Text

| Attribute | Detail |
|-----------|--------|
| **Priority** | P3-Low |
| **Coverage Status** | ❌ Not Covered |
| **Description** | Free-form text input could be extremely long (e.g., pasted log files, email threads). Processing must not degrade or crash. |
| **Expected Behavior** | Input should be capped (e.g., 10KB); exceeding limit should truncate or reject with clear message |
| **Actual Behavior** | ❌ No input length limit exists. A 10MB input string would be fully tokenized by `extract_keywords()`, potentially causing memory issues. `re.sub()` on very large strings is O(n) but could take noticeable time. |
| **Steps to Reproduce** | 1. Generate a 10MB random text string<br>2. Call `extract_keywords(large_text)`<br>3. Measure execution time and memory usage |
| **Proposed Resolution** | Add input length cap (10KB) with configurable override; reject or truncate with warning |
| **Risk** | P3-Low — users unlikely to submit multi-megabyte text to a triage system |

---

## 3. Edge Case Priority Summary

| ID | Edge Case | Priority | Covered | Status |
|----|-----------|----------|---------|--------|
| E01 | Empty table / zero records | P1 | ✅ Yes | 🟢 Covered |
| E02 | 50K+ records batch | P1 | ❌ No | 🔴 Needs chunking (v1.1) |
| E03 | Null config properties | P1 | ⚠️ Partial | 🟡 argparse covers required args |
| E04 | Missing plugin | P1 | ✅ Yes | 🟢 Error handling covers this |
| E05 | Timeout handling | P2 | ⚠️ Partial | 🟡 Implicit; no explicit test |
| E06 | Unicode / special chars | P2 | ⚠️ Partial | 🟡 Works; no explicit test |
| E07 | Concurrent scans | P2 | ❌ No | 🔴 Needs idempotency (v1.2) |
| E08 | Extremely long input | P3 | ❌ No | 🔴 Needs length cap (v1.1) |

---

## 4. Coverage Gap Analysis

| Gap | Severity | Plan |
|-----|----------|------|
| No chunking for large batches (E02) | P1-High | Add in v1.1 (Q3 2026) |
| No concurrency control (E07) | P2-Medium | Add idempotency in v1.2 (Q4 2026) |
| No input length limit (E08) | P3-Low | Add 10KB cap in v1.1 (Q3 2026) |
| No explicit timeout test (E05) | P2-Medium | Add integration test in Phase 3 |
| No Unicode test (E06) | P2-Medium | Add unit test for Unicode tokens |

---

*Copyright (C) 2026 Vladimir Kapustin — SPDX-License-Identifier: AGPL-3.0*
