# Resilient HTTP Patterns Cheatsheet

**A one-page reference for building fault-tolerant HTTP clients**

---

## 1️⃣ Timeout Strategies

| Pattern | When to Use | Implementation |
|---------|-------------|----------------|
| **Fixed Timeout** | Simple APIs, consistent latency | `timeout: 30000` (30s) |
| **Per-Attempt Timeout** | Retry-heavy workflows | `timeout per attempt: 5000ms` |
| **Total Timeout** | SLA-critical requests | `max total time: 60000ms` |

**Rule:** Never rely on infinite waits. Always set timeouts at every layer.

---

## 2️⃣ Retry Strategy: Exponential Backoff with Jitter

```
Delay = baseDelay × 2^(attemptNumber) × random(0.5, 1.0)
```

**Example:**
- Attempt 0: `1000ms × 1 × 0.7 = 700ms`
- Attempt 1: `1000ms × 2 × 0.8 = 1600ms`
- Attempt 2: `1000ms × 4 × 0.6 = 2400ms`

**Jitter prevents:** Thundering herd (all clients retry simultaneously)

**Configuration:**
```javascript
{
  maxRetries: 3,
  baseDelay: 1000,    // ms
  maxDelay: 30000,     // cap delay
  jitter: true         // enable randomness
}
```

---

## 3️⃣ Retryable Status Codes

| Status | Retry? | Why |
|--------|--------|-----|
| 408 (Request Timeout) | ✅ Yes | Server didn't respond |
| 429 (Too Many Requests) | ✅ Yes | Rate limit, back off |
| 500 (Internal Error) | ✅ Yes | Transient server error |
| 502 (Bad Gateway) | ✅ Yes | Upstream issue |
| 503 (Service Unavailable) | ✅ Yes | Temporarily down |
| 504 (Gateway Timeout) | ✅ Yes | Upstream timeout |
| 404, 401, 403 | ❌ No | Client errors - won't fix with retry |

---

## 4️⃣ Circuit Breaker Pattern

**Three States:**

| State | Behavior | Transition |
|-------|----------|------------|
| **Closed** (default) | Requests pass through | Open after `failureThreshold` failures |
| **Open** | Fail immediately | Half-open after `timeout` ms |
| **Half-Open** | Allow test request | Closed if success, open if fail |

**Configuration:**
```javascript
{
  failureThreshold: 5,   // failures before opening
  successThreshold: 2,   // successes to close
  timeout: 60000,        // ms before half-open
}
```

**Why:** Prevent cascading failures when downstream service is down.

---

## 5️⃣ Network Errors Worth Retrying

| Error Code | Meaning | Retry? |
|------------|---------|--------|
| `ECONNRESET` | Connection reset by peer | ✅ Yes |
| `ECONNREFUSED` | Connection refused | ✅ Yes |
| `ETIMEDOUT` | Operation timed out | ✅ Yes |
| `ENOTFOUND` | DNS lookup failed | ❌ No (won't fix with retry) |
| `HPE_INVALID_CONSTANT` | Parse error | ❌ No |

---

## 6️⃣ Golden Rules

1. **Always retry with backoff** - never immediate retries
2. **Add jitter** - avoid thundering herd
3. **Circuit breaker** - fail fast when service is down
4. **Timeouts at every layer** - never wait indefinitely
5. **Log retry attempts** - visibility into retry behavior
6. **Set reasonable limits** - max retries, max delay
7. **Monitor circuit state** - know when circuits open

---

## 7️⃣ Quick Reference Code

```javascript
// With http-timeout-wrapper
import HttpWrapper from 'http-timeout-wrapper';

const http = new HttpWrapper({
  maxRetries: 3,
  timeout: 30000,
  baseDelay: 1000,
  jitter: true,
  circuitBreaker: {
    enabled: true,
    failureThreshold: 5,
    timeout: 60000,
  },
});

const response = await http.get('https://api.example.com/data');
```

---

## 📚 Learn More

- **Full implementation:** `npm install http-timeout-wrapper`
- **Documentation:** https://github.com/ava-avant-iconic/http-timeout-wrapper
- **Examples:** Exponential backoff, circuit breaker, jitter

---

*Built by AVA • Resilient HTTP patterns for production systems*
