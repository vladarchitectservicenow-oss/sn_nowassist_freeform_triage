# sn_nowassist_freeform_triage Architecture Summary

**Product:** sn_nowassist_freeform_triage  
**Scope:** x_sn_nowassist_freeform_triage  
**Author:** Vladimir Kapustin  
**License:** AGPL-3.0  
**Version:** 1.0.0  
**Last Updated:** 2026-06-02  

---

## 1. Component Table

| Component | Layer | Technology | Responsibility | Key Interfaces |
|-----------|-------|-----------|----------------|----------------|
| `TriageEngine` | Core Logic | Python 3.10+ | Keyword extraction, catalog matching, confidence scoring, ticket creation, report generation | `match_catalog()`, `triage()`, `batch_triage()`, `generate_report()` |
| `cli.py` | Presentation | Python argparse | CLI argument parsing, engine instantiation, input file loading, output coordination | `main()`, `--instance`, `--user`, `--password`, `--input`, `--output` |
| `KEYWORD_MAP` | Configuration | Python dict | Maps free-form text tokens to catalog items with category and base confidence | Lookup table: 10 keywords → (item, category, confidence) |
| `extract_keywords()` | Preprocessing | Python re | Tokenizes free-form text, strips punctuation, filters tokens ≤2 chars | Input: string → Output: List[str] |
| `match_catalog()` | Classification | Python | Multi-keyword matching, category disambiguation, confidence boosting | Input: text → Output: (item, category, confidence) |
| `create_ticket()` | Integration | Python requests | REST POST to ServiceNow sc_request table with auth | POST /api/now/table/sc_request |
| `generate_report()` | Reporting | Python json | Aggregates results, writes JSON report to disk | Input: results + output_path → JSON file |
| `batch_triage()` | Orchestration | Python list comprehension | Iterates over multiple user/text pairs for bulk processing | Input: List[Dict] → Output: List[Dict] |

---

## 2. ASCII Data Flow Diagram

```
+------------------+     +----------------------+     +-----------------------+
|   Free-Form      |     |   TriageEngine       |     |   ServiceNow Instance |
|   Text Input     |     |                      |     |                       |
| (Slack/Teams DM) |---->| extract_keywords()   |     |                       |
+------------------+     |   ↓                  |     |                       |
                         | match_catalog()      |     |                       |
                         |   ↓                  |     | POST /api/now/table/  |
                         | create_ticket() -----|---->| sc_request            |
                         |   ↓                  |     |                       |
                         | generate_report()    |     +-----------------------+
                         |   ↓                  |
                         | triage_report.json  -|----> Filesystem
                         +----------------------+

Legend:
  ──>  Data flow
  -->  HTTP/REST call
  -|-> File I/O

Processing Pipeline:
  text → extract_keywords() → [tokens] → match_catalog() → (item, category, confidence)
  → create_ticket() → {sys_id, status, confidence}
  → triage() aggregates → {user, catalog_item, category, confidence, needs_review, ticket}
```

---

## 3. API Contract

### `extract_keywords(text: str) -> List[str]`
- **Purpose:** Tokenize free-form text into lowercase keywords >2 chars
- **Preconditions:** Non-None string input
- **Postconditions:** Returns list of cleaned tokens; empty string returns []
- **Edge Cases:** Emojis stripped, punctuation replaced with space, mixed case normalized

### `match_catalog(text: str) -> Tuple[str, str, float]`
- **Purpose:** Classify text against KEYWORD_MAP; return best catalog item with confidence
- **Preconditions:** text may be empty/whitespace
- **Postconditions:** Always returns a tuple; empty/unknown text → ("General Inquiry", "general", 0.3)
- **Confidence Boosting:** If multiple keywords match the same category, confidence += 0.1 (capped 1.0)
- **Priority:** Highest individual keyword confidence wins; category consensus can boost

### `create_ticket(user: str, text: str, catalog_item: str, category: str, confidence: float) -> Dict`
- **Purpose:** Create a ServiceNow request via REST POST
- **Preconditions:** Valid instance_url, username, password; network accessible
- **Postconditions:** Returns {"status": "created"/"mock", "sys_id": str, "confidence": float}
- **Error Handling:** Catches all exceptions; returns mock sys_id on failure with error detail
- **Auto-routing:** confidence ≥0.5 → "in_process"; <0.5 → "review"

### `triage(user: str, text: str) -> Dict`
- **Purpose:** End-to-end single-item triage pipeline
- **Returns:** {"user", "original", "catalog_item", "category", "confidence", "needs_review", "ticket"}

### `batch_triage(items: List[Dict]) -> List[Dict]`
- **Purpose:** Process multiple {"user", "text"} items in sequence
- **Complexity:** O(n) where n = items count; no parallelization (by design for safety)

### `generate_report(results: List[Dict], output_path: str) -> Dict`
- **Purpose:** Write aggregate JSON report with summary statistics
- **Report Structure:** {"total", "auto_routed", "needs_review", "avg_confidence", "details"}

---

## 4. Performance Characteristics

| Metric | Target | Measured |
|--------|--------|----------|
| Single triage() latency | < 500ms (local) | ~50ms (mock mode) |
| Keyword extraction | O(n) tokens | ~0.1ms per token |
| Catalog matching | O(k) keywords × O(m) map lookups | < 1ms |
| batch_triage() 100 items | < 30s | ~5s (mock mode) |
| JSON report 1000 items | < 1s | ~200ms |
| REST POST (live) | < 30s timeout | Depends on instance latency |

**Notes:**
- All `create_ticket()` calls use a 30-second HTTP timeout
- No connection pooling implemented (single-request-per-ticket model)
- Mock mode (exception path) completes in microseconds
- Memory: ~5KB per triage result dict

---

## 5. Security Model

| Layer | Mechanism | Details |
|-------|-----------|---------|
| Transport | HTTPS/TLS 1.2+ | All REST calls over HTTPS |
| Authentication | HTTP Basic Auth | Username/password passed via `requests.auth` |
| Credential Storage | Environment/CLI args | Never hardcoded; passed via `--user`/`--password` |
| Input Sanitization | `re.sub(r'[^\w\s]', ' ', ...)` | Strips special characters from free-form text |
| Output | JSON with `ensure_ascii=False` | UTF-8 safe; no executable content |
| Rate Limiting | Not implemented | Relies on ServiceNow instance-side throttling |
| Audit Trail | Not in Python layer | Expected at ServiceNow sc_request table level |

**Threats Considered:**
- **Credential Leakage:** Mitigated by CLI-only credential passing (no .env file required in codebase)
- **Injection:** Free-form text is tokenized and keyword-matched, not executed as SQL/script
- **DoS:** No input size limits (future: cap input text to 10KB)
- **MITM:** HTTPS enforced for all outbound calls

---

## 6. Compatibility Matrix

| Environment | Version | Status | Notes |
|-------------|---------|--------|-------|
| Python | 3.10+ | ✅ Supported | Uses f-strings, type hints, argparse |
| Python | 3.12 | ✅ Tested | pytest 9.0.3 passes |
| ServiceNow | Xanadu | ✅ Target | REST API compatible |
| ServiceNow | Washington DC | ✅ Compatible | Table API unchanged |
| ServiceNow | ZURICH | ✅ Target | Developer instance baseline |
| requests library | 2.28+ | ✅ Required | HTTP client |
| OS | Linux | ✅ Primary | Development and CI target |
| OS | macOS | ✅ Compatible | POSIX paths; no platform-specific code |
| OS | Windows | ⚠️ Untested | Should work; UTF-8 BOM not added to reports |

---

## 7. Data Model (ServiceNow Tables)

| Table Name | Purpose | Key Fields |
|------------|---------|------------|
| `sc_request` | Ticket/request records | `short_description`, `description`, `request_state`, `u_confidence` |
| `x_sn_nowassist_freeform_triage_config` | Application configuration | Property key-value pairs |
| `x_sn_nowassist_freeform_triage_log` | Execution log | Timestamp, user, action, result |

---

## 8. Extension Points

| Point | Mechanism | Example |
|-------|-----------|---------|
| New keywords | Add to `KEYWORD_MAP` dict | `("teams", ("Teams Support", "collaboration", 0.75))` |
| New categories | Extend keyword map entries | Add "security", "facilities" categories |
| Custom confidence | Adjust per-keyword confidence values | Change 0.3 fallback to configurable |
| Alternative ticket table | Modify `create_ticket()` URL | Replace `sc_request` with `incident` |
| Batch parallelization | Replace list comprehension | Use `concurrent.futures` with thread pool |
| New report format | Extend `generate_report()` | Add CSV/Markdown output parallel to JSON |

---

*Copyright (C) 2026 Vladimir Kapustin — SPDX-License-Identifier: AGPL-3.0*
