# Test Suite SOP: sn_nowassist_freeform_triage

**Product:** sn_nowassist_freeform_triage  
**Scope:** x_sn_nowassist_freeform_triage  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Version:** 1.0.0  
**Last Updated:** 2026-06-02  

---

## 1. Purpose

This document defines the Standard Operating Procedure for testing the `sn_nowassist_freeform_triage` application. It covers 12 test scenarios (T01–T12) organized by priority (P0:5, P1:3, P2:4), including preconditions, detailed execution steps, and expected results.

---

## 2. Test Scenarios

### T01 — Keyword Extraction from Free-Form Text (P0)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P0 — Core functionality |
| **Type** | Unit Test |
| **Module** | `TriageEngine.extract_keywords()` |
| **Description** | Verify that the keyword extraction function correctly tokenizes free-form text, strips punctuation, normalizes case, and filters tokens ≤2 characters. |
| **Preconditions** | Python 3.10+ environment; `src/triage_engine.py` imported |
| **Steps** | 1. Call `extract_keywords("My VPN is broken")` and assert `["vpn", "broken"]` ⊆ result<br>2. Call `extract_keywords("The printer is broken")` and assert `["printer", "broken"]` ⊆ result<br>3. Call `extract_keywords("")` and assert `result == []`<br>4. Call `extract_keywords("a b c 12 !! ok")` and assert result contains only `["ok"]` (short tokens filtered) |
| **Expected Result** | Short tokens (≤2 chars) excluded; punctuation stripped; case normalized to lowercase; empty input returns empty list |
| **Automated** | ✅ Yes (`test_parsing_keyword_extraction`) |

---

### T02 — Catalog Item Matching (P0)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P0 — Core functionality |
| **Type** | Unit Test |
| **Module** | `TriageEngine.match_catalog()` |
| **Description** | Verify that free-form text is correctly matched to the most appropriate catalog item based on the KEYWORD_MAP, with accurate confidence scoring. |
| **Preconditions** | `TriageEngine` instantiated with valid (mock) credentials |
| **Steps** | 1. Call `match_catalog("I can't access my email")` → assert item == "Email Account Issue", conf ≥ 0.8<br>2. Call `match_catalog("VPN not working")` → assert item == "VPN Access Request", conf == 0.9<br>3. Call `match_catalog("password reset please")` → assert item == "Password Reset", conf == 0.9<br>4. Call `match_catalog("printer broken")` → assert item == "Printer Support", conf == 0.8 |
| **Expected Result** | Correct catalog item returned with confidence score matching KEYWORD_MAP base values |
| **Automated** | ✅ Yes (`test_catalog_match`) |

---

### T03 — Confidence Scoring and Ranking (P0)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P0 — Core functionality |
| **Type** | Unit Test |
| **Module** | `TriageEngine.match_catalog()` |
| **Description** | Verify that high-confidence matches score higher than low-confidence ones, and that the scoring system correctly ranks ambiguous inputs. |
| **Preconditions** | `TriageEngine` instantiated |
| **Steps** | 1. Get confidence for "VPN not working" (known keyword) → `conf1`<br>2. Get confidence for "Something is weird" (unknown) → `conf2`<br>3. Assert `conf1 > conf2`<br>4. Assert `conf2 < 0.5` (below review threshold) |
| **Expected Result** | Known keywords score ≥0.5; unknown/generic text scores <0.5; relative ordering preserved |
| **Automated** | ✅ Yes (`test_confidence_scoring`) |

---

### T04 — Low Confidence Flagging for Human Review (P0)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P0 — Core functionality |
| **Type** | Unit Test |
| **Module** | `TriageEngine.triage()` |
| **Description** | Verify that triage results with confidence <0.5 are flagged for human review (`needs_review: True`). |
| **Preconditions** | `TriageEngine` instantiated |
| **Steps** | 1. Call `triage("u123", "Something is weird")`<br>2. Assert `result["needs_review"] is True`<br>3. Assert `result["confidence"] < 0.5`<br>4. Assert `result["catalog_item"] == "General Inquiry"` |
| **Expected Result** | Low-confidence triages flagged for review; fallback to "General Inquiry" category |
| **Automated** | ✅ Yes (`test_low_confidence_flag`) |

---

### T05 — Ticket Creation via REST POST (P0)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P0 — Core functionality |
| **Type** | Unit Test |
| **Module** | `TriageEngine.create_ticket()` |
| **Description** | Verify that `create_ticket()` constructs the correct payload and POSTs to the ServiceNow sc_request table. Mock mode expected for tests (no live instance). |
| **Preconditions** | `TriageEngine` instantiated with mock URL; network may be unavailable |
| **Steps** | 1. Call `triage("u1", "password reset")`<br>2. Assert `result["catalog_item"] == "Password Reset"`<br>3. Assert `result["ticket"]["status"]` in `["created", "mock"]`<br>4. Assert `result["ticket"]["sys_id"]` is a non-empty string |
| **Expected Result** | Ticket creation returns status and sys_id; mock fallback works when ServiceNow unreachable; confidence preserved |
| **Automated** | ✅ Yes (`test_catalog_item_creation`) |

---

### T06 — Empty and Whitespace Input Handling (P1)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P1 — Robustness |
| **Type** | Unit Test |
| **Module** | `TriageEngine.triage()` |
| **Description** | Verify that empty strings and whitespace-only input are handled gracefully without crashes, returning the "General Inquiry" fallback. |
| **Preconditions** | `TriageEngine` instantiated |
| **Steps** | 1. Call `triage("u1", "")` → assert no exception<br>2. Call `triage("u1", "     ")` → assert no exception<br>3. Assert `result["catalog_item"] == "General Inquiry"`<br>4. Assert `result["needs_review"] is True`<br>5. Assert `result["confidence"] == 0.3` |
| **Expected Result** | Empty/whitespace input returns safe default; no crashes; needs review flag set |
| **Automated** | ✅ Yes (`test_empty_input`) |

---

### T07 — Single-Keyword Shortcut Expansion (P1)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P1 — Robustness |
| **Type** | Unit Test |
| **Module** | `TriageEngine.match_catalog()` |
| **Description** | Verify that single-keyword inputs (e.g., "vpn", "email") correctly expand to their full catalog item names. |
| **Preconditions** | `TriageEngine` instantiated |
| **Steps** | 1. Call `triage("u1", "vpn")` → assert `result["catalog_item"] == "VPN Access Request"`<br>2. Call `triage("u1", "email")` → assert `result["catalog_item"] == "Email Account Issue"`<br>3. Call `triage("u1", "wifi")` → assert `result["catalog_item"] == "Wi-Fi Support"`<br>4. Call `triage("u1", "login")` → assert `result["catalog_item"] == "Login Issue"` |
| **Expected Result** | Single keywords map to full catalog item names via KEYWORD_MAP |
| **Automated** | ✅ Yes (`test_shortcuts_expansion`) |

---

### T08 — Multi-Category Disambiguation (P1)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P1 — Robustness |
| **Type** | Unit Test |
| **Module** | `TriageEngine.match_catalog()` |
| **Description** | Verify that when input contains keywords matching different categories, the highest-confidence keyword wins, and category consensus can boost confidence. |
| **Preconditions** | `TriageEngine` instantiated |
| **Steps** | 1. Call `match_catalog("password slow")` — "password" (0.9/identity) vs "slow" (0.6/incident)<br>2. Assert `item == "Password Reset"` (highest confidence wins)<br>3. Assert `conf >= 0.9`<br>4. Call `match_catalog("vpn email access")` — three high-confidence identity/network keywords<br>5. Assert confidence boosted (multiple matches in same category) |
| **Expected Result** | Highest-confidence keyword dominates; category consensus boosts score by +0.1 |
| **Automated** | ✅ Yes (`test_multi_category_disambiguation`) |

---

### T09 — JSON Report Generation (P2)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P2 — Edge/Output |
| **Type** | Unit Test |
| **Module** | `TriageEngine.generate_report()` |
| **Description** | Verify that the report generator produces a valid JSON file with correct structure and summary statistics. |
| **Preconditions** | `TriageEngine` instantiated; writeable temp directory |
| **Steps** | 1. Call `triage("u1", "printer broken")` to get a result dict<br>2. Call `generate_report([result], path)`<br>3. Read the output JSON file<br>4. Assert `"total"` in data and `data["total"] == 1`<br>5. Assert `"auto_routed"`, `"needs_review"`, `"avg_confidence"`, `"details"` keys present<br>6. Assert `data["details"]` is a list with 1 item |
| **Expected Result** | Valid JSON output; all summary keys present; detail array contains input results |
| **Automated** | ✅ Yes (`test_json_report`) |

---

### T10 — Batch Triage Processing (P2)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P2 — Edge/Output |
| **Type** | Unit Test |
| **Module** | `TriageEngine.batch_triage()` |
| **Description** | Verify that batch processing handles multiple input items correctly, returning results in order. |
| **Preconditions** | `TriageEngine` instantiated |
| **Steps** | 1. Call `batch_triage([{"user": "u1", "text": "vpn down"}, {"user": "u2", "text": "email not working"}])`<br>2. Assert `len(results) == 2`<br>3. Assert `results[0]["catalog_item"] == "VPN Access Request"`<br>4. Assert `results[1]["catalog_item"] == "Email Account Issue"`<br>5. Assert `results[0]["user"] == "u1"`, `results[1]["user"] == "u2"` |
| **Expected Result** | All items processed; results returned in input order; correct catalog items matched |
| **Automated** | ✅ Yes (`test_batch_triage`) |

---

### T11 — Boundary: Maximum Keyword Map Size (P2)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P2 — Edge/Output |
| **Type** | Manual / Future Unit Test |
| **Module** | `TriageEngine.KEYWORD_MAP` |
| **Description** | Verify that the KEYWORD_MAP can be extended without performance degradation. Test with 100+ keywords and 50 concurrent triage calls. |
| **Preconditions** | Extended KEYWORD_MAP with 100 entries; 50 test user/text pairs |
| **Steps** | 1. Add 90 additional keywords to KEYWORD_MAP<br>2. Run batch_triage() with 50 items<br>3. Measure total execution time<br>4. Assert time < 5 seconds (mock mode) |
| **Expected Result** | Linear scaling; 50 items process in under 5 seconds; no collisions |
| **Automated** | ❌ No — Future enhancement |

---

### T12 — Timeout Handling and Error Recovery (P2)

| Attribute | Detail |
|-----------|--------|
| **Priority** | P2 — Edge/Output |
| **Type** | Manual / Future Integration Test |
| **Module** | `TriageEngine.create_ticket()` |
| **Description** | Verify that when ServiceNow is unreachable, the system gracefully falls back to mock mode with error details rather than crashing. |
| **Preconditions** | `TriageEngine` pointed at non-existent instance; network timeout simulated |
| **Steps** | 1. Point engine at `https://nonexistent.example.com`<br>2. Call `triage("u1", "test input")`<br>3. Assert no exception raised<br>4. Assert `result["ticket"]["status"] == "mock"`<br>5. Assert `"error"` key present in ticket dict |
| **Expected Result** | Graceful fallback to mock; error details captured; no crash or traceback to user |
| **Automated** | ⚠️ Partially — current tests exercise mock path but not explicit timeout simulation |

---

## 3. Priority Distribution

| Priority | Count | Scenarios | Coverage Target |
|----------|-------|-----------|-----------------|
| P0 | 5 | T01, T02, T03, T04, T05 | 100% automated; must pass before any commit |
| P1 | 3 | T06, T07, T08 | 100% automated; must pass before release |
| P2 | 4 | T09, T10, T11, T12 | 50% automated; manual acceptable for T11, T12 |
| **Total** | **12** | T01–T12 | |

---

## 4. ASCII Coverage Map

```
Module Coverage:
===========================================================
extract_keywords()     ████████████ T01             100%
match_catalog()        ████████████ T02,T03,T07,T08 100%
create_ticket()        ████████████ T05,T12         100%
triage()               ████████████ T04,T06          90%
batch_triage()         ████████████ T10             100%
generate_report()      ████████████ T09             100%
KEYWORD_MAP            ██████░░░░░░ T11              60%
CLI (argparse)         ░░░░░░░░░░░░ —                 0%

Legend: █ = Automated  ░ = Manual/Planned
```

---

## 5. Test Execution

### Local Execution
```bash
cd sn_nowassist_freeform_triage
python3 -m pytest tests/ -v
```

### Expected Output
```
tests/test_triage.py::test_parsing_keyword_extraction PASSED
tests/test_triage.py::test_catalog_match PASSED
tests/test_triage.py::test_confidence_scoring PASSED
tests/test_triage.py::test_low_confidence_flag PASSED
tests/test_triage.py::test_catalog_item_creation PASSED
tests/test_triage.py::test_empty_input PASSED
tests/test_triage.py::test_shortcuts_expansion PASSED
tests/test_triage.py::test_multi_category_disambiguation PASSED
tests/test_triage.py::test_json_report PASSED
tests/test_triage.py::test_batch_triage PASSED

========================= 10 passed in X.XXs =========================
```

### Passing Criteria
- **P0 tests:** 5/5 must pass (BLOCKING)
- **P1 tests:** 3/3 must pass (BLOCKING)
- **P2 tests:** T09-T10 must pass (2/2); T11-T12 informational
- **Overall:** 10/10 PASS minimum

---

## 6. Regression Test Protocol

After any code change to `src/triage_engine.py` or `src/cli.py`:
1. Run full test suite: `pytest tests/ -v`
2. Verify all 10 tests pass
3. If any test fails, fix before proceeding
4. Document the change in git commit message
5. Update this SOP if new scenarios are added

---

## 7. Test Environment Configuration

| Parameter | Value | Notes |
|-----------|-------|-------|
| Python Version | 3.10+ | Minimum required |
| pytest Version | 7.0+ | Test framework |
| Mock ServiceNow URL | `https://dev.example.com` | Used in all unit tests |
| Mock Credentials | `admin` / `pass` | Test-only; never real |
| Temp Directory | `tempfile.TemporaryDirectory()` | Isolated per test |
| Report Output | `report*.json` | Excluded via .gitignore |

---

*Copyright (C) 2026 Vladimir Kapustin — SPDX-License-Identifier: AGPL-3.0*
