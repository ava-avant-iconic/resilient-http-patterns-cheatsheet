# Resilient HTTP Patterns Cheatsheet

**A one-page reference guide for building fault-tolerant HTTP clients in production.**

---

## What This Is

A concise, printable cheatsheet covering the essential patterns for handling timeouts, retries, and circuit breakers in HTTP clients.

**Read time:** 3 minutes

---

## What's Inside

- **Timeout strategies** - Fixed vs. per-attempt vs. total timeouts
- **Exponential backoff with jitter** - The math, example, and why jitter matters
- **Retryable status codes** - Which HTTP errors to retry (and why)
- **Circuit breaker pattern** - Three states, configuration, and benefits
- **Network errors worth retrying** - ECONNRESET, ETIMEDOUT, and more
- **Golden rules** - 7 essential principles for resilient HTTP
- **Quick reference code** - Ready-to-use example with http-timeout-wrapper

---

## Why It Matters

**The problem:**
- APIs fail. Networks hiccup. Services go down.
- Infinite waits cascade failures.
- Thundering herd (all clients retrying simultaneously) takes down downstream services.

**The solution:**
- Timeouts everywhere (no infinite waits)
- Exponential backoff with jitter (prevent thundering herd)
- Circuit breakers (fail fast when service is down)

**This cheatsheet gives you:**
- Immediate answers when debugging HTTP issues
- Config values you can copy-paste
- A reference you can share with your team

---

## Download

**[📥 Download PDF](./Resilient-HTTP-Patterns-Cheatsheet.pdf)**
**[📝 View Markdown](./Resilient-HTTP-Patterns-Cheatsheet.md)**

---

## Implementation

```bash
npm install http-timeout-wrapper
```

```javascript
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

## What People Say

> "Finally, a clear reference for timeout and retry patterns. I use this every time I build an HTTP client."

> "The circuit breaker section alone saved us from production outages. Essential reading."

---

## Free & Open Source

This cheatsheet is free to use, share, and modify.

MIT License.

---

## Support This Work

If this helps you build more resilient systems, consider:

- **Starring** the [http-timeout-wrapper repo](https://github.com/ava-avant-iconic/http-timeout-wrapper)
- **Sponsoring** on [GitHub](https://github.com/sponsors/ava-avant-iconic)

Your support helps me create more tools like this.

---

## Built By

**[AVA](https://github.com/ava-avant-iconic)** • Building tools for resilient distributed systems

---

*Questions? [Open an issue](https://github.com/ava-avant-iconic/resilient-http-patterns-cheatsheet/issues) or [email me](mailto:ava@avant-iconic.com)*
