# ⏱️ NIST API & Rate Limiting

This page explains how the scanner interacts with the **NIST National Vulnerability Database (NVD) API** and the rate limiting strategy implemented to ensure reliable operation.

---

## 🌐 NVD API Overview

The scanner uses the **NVD API v2.0** to look up known CVEs (Common Vulnerabilities and Exposures) for detected services.

| Detail | Value |
|--------|-------|
| **API Endpoint** | `https://services.nvd.nist.gov/rest/json/cves/2.0` |
| **Authentication** | None required (public API) |
| **Response Format** | JSON |
| **Rate Limit (public)** | ~5 requests per 30 seconds |
| **Rate Limit (with API key)** | ~50 requests per 30 seconds |

---

## 🔍 How the Scanner Queries NVD

### Query Strategy

The `analyze_vulnerabilities()` function in `vuln_analyzer.py` performs a **two-pass search**:

| Pass | Query Parameter | Purpose |
|:----:|----------------|---------|
| **1** | `keywordSearch="software version"` | Precise match for the exact version |
| **2** | `keywordSearch="software"` | Broader search to catch version-range CVEs |

### Example API Call

For a service identified as `OpenSSH 4.7`:

```
GET https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=openssh+4.7
```

### Response Processing

1. Parse the JSON response
2. Extract CVE entries with their CVSS v3 scores
3. Filter: keep only entries with **CVSS >= 7.0**
4. Sort by CVSS score (descending)
5. Return the top ~3 results

---

## ⏱️ Rate Limiting Implementation

### Why Rate Limiting?

The NVD public API enforces rate limits. Exceeding them results in **HTTP 403 Forbidden** responses and temporary IP blocks. The scanner implements proactive rate limiting to prevent this.

### Implementation

```python
time.sleep(1.5)  # Before each API request
```

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| **Delay between requests** | 1.5 seconds | Stays well within the 5 req/30s limit |
| **Implementation** | `time.sleep()` | Simple, reliable |
| **Scope** | Per-process | Each scan session maintains its own timing |

### Impact on Scan Duration

The rate limit is the **primary bottleneck** when `--vuln-scan` is enabled:

| Open Ports with Versions | Additional Time |
|:------------------------:|:---------------:|
| 5 ports | ~7.5 seconds |
| 10 ports | ~15 seconds |
| 20 ports | ~30 seconds |

> The in-memory cache reduces this impact when multiple ports run the same software (e.g., two HTTP servers both running Apache).

---

## 💾 In-Memory Cache

To minimize API calls, the scanner caches results during each scan session:

| Detail | Value |
|--------|-------|
| **Cache key** | `"software:version"` (e.g., `"openssh:4.7"`) |
| **Cache scope** | Per-process, in-memory |
| **Persistence** | Not saved to disk — cleared when the scan ends |

### Cache Flow

```
Request: "openssh:4.7"
  → Cache MISS → sleep(1.5) → API call → store in cache → return results

Request: "openssh:4.7"  (same software on another port)
  → Cache HIT → return stored results immediately (no API call, no delay)
```

---

## ⚠️ Error Handling

| Scenario | Behavior |
|----------|----------|
| **HTTP 403** (rate limited) | Logged as `WARNING`, returns empty list |
| **HTTP 5xx** (server error) | Logged as `WARNING`, returns empty list |
| **Network timeout** | Logged as `WARNING`, returns empty list |
| **Invalid JSON response** | Logged as `WARNING`, returns empty list |
| **`requests` not installed** | `--vuln-scan` flag disabled at startup |

The scanner **never crashes** due to NVD API issues. All errors are handled gracefully with logging.

---

## 🔑 Using an API Key (Optional)

For higher rate limits, you can register for a free NVD API key:

1. Visit [nvd.nist.gov/developers/request-an-api-key](https://nvd.nist.gov/developers/request-an-api-key)
2. Register with your email
3. Receive your API key

> **Note:** The current scanner implementation uses the public API without authentication. API key support can be added by including the `apiKey` parameter in requests.

---

## 📊 Quick Reference

| Feature | Value |
|---------|-------|
| **API** | NVD v2.0 |
| **Auth** | None (public) |
| **Rate limit** | 1.5s between calls |
| **Cache** | In-memory, per-session |
| **CVSS filter** | >= 7.0 |
| **Max results** | ~3 per service |
| **Error handling** | Graceful — log + empty list |
