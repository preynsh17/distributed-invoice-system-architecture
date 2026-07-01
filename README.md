# Distributed Invoice Retrieval System — Engineering Case Study

> *"I can't show you the proprietary code, but I can show you exactly how I navigated the feature, problems i faced."*

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Existing Operational Workflow](#3-existing-operational-workflow)
4. [Why This Was Technically Difficult](#4-why-this-was-technically-difficult)
5. [System Architecture](#5-system-architecture)
6. [Design Decisions](#6-design-decisions)
7. [Tradeoffs Considered](#7-tradeoffs-considered)
8. [Failure Handling](#8-failure-handling)
9. [Production Incident (P0)](#9-production-incident-p0)
10. [Lessons Learned](#10-lessons-learned)
11. [Phase 2 — Query-Based Search](#11-phase-2--query-based-search)

---

## 1. Executive Summary

This repository documents the engineering design and decision-making behind a **distributed invoice retrieval system** I designed and implemented for a production coworking platform serving **100,000+ members across India**.

The system powers a billing chatbot that automatically resolves invoice queries without human intervention — deflecting **~1,000 support tickets per month** and saving **192+ hours of Finance team bandwidth** every month, equivalent to one full-time support resource.

The core technical challenge was not the happy path. It was the fundamental asymmetry between two classes of users whose invoice data lives in entirely different systems, is accessed through entirely different mechanisms, and arrives in entirely different formats — yet must be surfaced to the chatbot through a **single, uniform API contract**.

One user class had invoice URLs sitting in a relational database. The other class had invoices locked behind a third-party billing system that returned **raw binary PDF bytes** with no shareable link. The chatbot needed a clickable link. I had to engineer one from scratch.

**Key outcomes:**
- `70–75%` auto-resolution rate for billing queries
- `192+ hrs/month` saved across Finance operations
- `1,500+ tickets/month` deflected to self-service
- Single `GET /invoices` endpoint abstracting 7+ backend interactions
- P0 recovery in `< 4 hours` after a third-party contract break with zero downstream changes required

---

## 2. Problem Statement

### The Business Problem

Finance received approximately **1,500 billing and payment support tickets per month**. Roughly **67% (≈1,000)** were information-only queries — users asking for their invoice PDFs, dates, amounts, or links. Each consumed ~10 minutes of a Finance team member's time.

| Ticket Type | Volume | Avg. Time | Hours Saved |
|---|---|---|---|
| Information-only queries | ~1,000 | 10 min | **~167 hrs/month** |
| Bot-guided resolution (30% of remainder) | ~150 | 10 min | **~25 hrs/month** |
| **Total** | | | **~192 hrs/month** |

The solution: a billing chatbot that answers invoice queries autonomously, without Finance involvement.

### The Engineering Problem

Building the chatbot UI was straightforward. The hard part was the backend API it needed to call. The platform served two fundamentally different types of members:

| Dimension | On-Demand Members | Managed-Membership Members |
|---|---|---|
| Invoice source | Internal order database | Third-party billing system (external SaaS) |
| Invoice format | Direct URL stored in DB | Binary PDF buffer — no URL |
| Identity model | `account_id` maps directly to orders | Requires a separate `member_id` from external system |
| Access control | Open to all | Admins only for certain membership types |

The chatbot needed one clean endpoint. The backend had to hide all of this complexity.

---

## 3. Existing Operational Workflow

### Before

![Before vs After Architecture](diagrams/before-after.png)

```
User submits support ticket
  → Finance team member picks it up
  → Manually navigates to either:
     (a) Internal admin dashboard → finds order → copies invoice URL, or
     (b) External billing portal → navigates to member → downloads PDF → emails it
  → Replies to user
  → Closes ticket
```

Average handling time: **~10 minutes per ticket**. Volume: **~1,000 info-only queries/month**. Result: **~167 hours/month** of Finance bandwidth consumed by copy-paste work.

There was no programmatic invoice access layer. The two data sources had never been unified behind a single API.

---

## 4. Why This Was Technically Difficult

### 4.1 The Binary Buffer Problem

This was the hardest constraint. The external billing system's PDF download endpoint returns a **raw binary buffer** — `application/pdf` bytes — with no redirect, no URL, no storage reference. There is no API call that gives you a shareable link. You get bytes or you get nothing.

The chatbot cannot display PDF bytes. A chatbot message needs a URL. So the question was: **how do you manufacture a shareable URL for a PDF that lives inside a third-party system that has no concept of URLs?**

The answer I designed:

1. At invoice list time, generate a UUID token per invoice and store metadata in Redis (`invoiceNumber`, `memberId`, `propertyId`) with a 24-hour TTL.
2. Return the UUID as an `invoice_url` short-link in the API response.
3. When the user clicks "View Invoice", the chatbot client calls a redirect endpoint with the UUID.
4. The redirect endpoint resolves the UUID from Redis, checks S3 for a cached PDF. If present, presign and redirect. If not, download from the third-party system, push to S3, presign, redirect.

This meant **introducing both Redis and S3 infrastructure into a service that had neither** — designing the caching contract, key schema, TTLs, error handling, and the entire redirect flow from scratch.

### 4.2 The Identity Bridge Problem

On-demand members are identified by an `account_id`. Their orders are stored with that `account_id` as the owner. But a member can also appear on orders placed by *other people* — a colleague books a day pass and adds them as a seat holder. Those orders belong to the colleague's `account_id`, not theirs.

The internal database does not index attendee-side orders by `account_id`. They are indexed by `contact_id` — a separate identity token tied to the user's email/phone. To surface attendee invoices, the system must bridge two identity spaces: `account_id → email/phone → contact_ids[]` via the Identity Service, then query using those contact IDs.

Without this bridge, an entire class of valid invoices would silently disappear from the results.

![Identity Resolution Flow](diagrams/identity-resolution.png)

### 4.3 The Unified Response Contract

The chatbot renders both invoice types identically — a card with a date, property name, and a "View Invoice" button that always has a URL. This meant the API response shape had to be identical regardless of which backend the invoice came from. The routing complexity is entirely encapsulated inside the service layer.

### 4.4 The Access Control Asymmetry

For certain managed-membership types (Private Office), invoice access is restricted to account admins. The third-party system enforces this itself — returning a `4xx` error for non-admin access. But that error propagates as a `500` through the integration layer. The system intercepts this specific pattern and re-throws it as a user-friendly `403`: *"Only admins can see invoices, please contact your admin."*

### 4.5 The Invoice URL Staleness Problem

On-demand invoice URLs are not populated at order creation time — they are written by a downstream billing processor asynchronously after payment confirms. Very recent orders may have a null URL. A naive `SELECT ... LIMIT 5` could return 5 rows all with null URLs. The query scans up to 100 candidates in batches of 10, stopping as soon as 5 valid URLs are found.

---

## 5. System Architecture

### High-Level Component Map

![System Architecture Overview](diagrams/overview.png)

### OD vs Non-OD Paths

![OD vs Non-OD Architecture](diagrams/od-vs-nonod.png)

### Full Request Sequence

![Invoice Retrieval Sequence](diagrams/invoice-sequence.png)

### Two-Endpoint Design

**Endpoint 1:** `GET /invoices` — authenticated, called by the bot backend. Returns invoice metadata including short-link URLs for non-OD users.

**Endpoint 2:** `GET /invoices/:token` — public, no auth. Called by the chatbot *client* (user's device) when they tap "View Invoice". Token IS the credential.

This split keeps the list endpoint fast — PDF downloads only happen on user clicks, not at list time.

---

## 6. Design Decisions

### Why Redis, not a database table, for token storage?

The token context is ephemeral by design — it needs to exist for 24 hours and then disappear. A database row requires explicit cleanup (cron job, soft delete). Redis TTLs are atomic and self-managed. The access pattern is a single key lookup — no joins, no range queries, no aggregation. A relational database would be the wrong tool.

### Why presigned URLs, not a proxy endpoint?

An alternative would stream PDF bytes directly through the service. The problem: the Node.js service becomes the bottleneck for every concurrent PDF download. Multi-megabyte binary blobs streamed through the application tier create memory pressure and saturate network buffers under load. Presigned S3 URLs offload byte transfer entirely to S3 — the application handles only the redirect, not the data.

### Why a unified API contract?

The chatbot team should not implement conditional rendering logic based on membership type. That concern belongs in the backend. A uniform `invoice_url` field means the chatbot renders every invoice identically regardless of the underlying delivery mechanism.

### Why UUID tokens, not encoded invoice identifiers?

An alternative: `invoice_url = base64("{invoiceNumber}:{memberId}")`. Rejected because it is decodable (reveals internal IDs), guessable (invoice numbers are often sequential), and permanent (no expiry). UUID v4 tokens have 122 bits of entropy, reveal nothing, cannot be guessed, and expire in 24 hours via Redis TTL.

### Why the adapter-layer fix for the P0?

When the third-party system changed its response format, the fix lived in the Billing Adapter — the integration boundary. The invariant the Invoice Service relies on is "I get a PDF buffer back." By normalising inside the Adapter, everything upstream required zero changes. This is the adapter pattern used defensively.

---

## 7. Tradeoffs Considered

### Eager vs Lazy PDF caching

**Eager:** Download all 5 PDFs at list time, cache upfront.
**Lazy (chosen):** Download only on user click.

Users often request the invoice list and never click through to the PDF — they just needed the date or amount. Eager caching downloads 5 PDFs on every list call regardless of whether any PDF is actually viewed. Lazy caching pays the download cost only when the PDF is accessed.

### Short-link TTL: 24 hours vs session-scoped

Chatbot sessions on this platform don't have a clean lifecycle the backend can hook into. A fixed 24-hour TTL is long enough for a user to return the next day and still open the invoice, and short enough to limit blast radius if a token leaks.

### Redis writes: fail-fast vs best-effort

`Promise.allSettled` — best-effort. A Redis failure on one invoice excludes that invoice from the response but does not fail the entire list. A partial invoice list is a degraded experience; a failed invoice list is a broken one. Observability covers the gap: each settlement outcome is logged so the failure is visible to engineers without impacting the user.

### Access control: enforce in OMS or trust the third-party?

The third-party system's enforcement is authoritative. Replicating the check in OMS using membership metadata would create a dual source of truth that can diverge. OMS translates the error into a user-friendly 403 but does not second-guess the access decision.

---

## 8. Failure Handling

### Invoice List Endpoint

| Failure | Handling |
|---|---|
| JWT missing / invalid | 401 — immediate rejection at auth guard |
| Identity Service unreachable | 401 — account context missing; request cannot proceed |
| Non-admin membership member | 403 with user-friendly message |
| Third-party billing system timeout | 5xx — chatbot falls back to "Try again" guidance |
| Redis write failure on one invoice | That invoice excluded; others returned (`Promise.allSettled`) |
| `invoice_url` null on OD order | Row silently skipped; scanner continues to next batch |

### Token Redirect Endpoint

| Failure | Handling |
|---|---|
| Token not a valid UUID v4 | 400 Bad Request |
| Token not in Redis (expired or never existed) | 410 Gone — "link expired, please refresh your invoice list" |
| Redis context found but invoice number empty | 400 — corrupt context |
| S3 bucket env var not configured | 503 Service Unavailable |
| Third-party PDF download fails | 5xx — user retries |

---

## 9. Production Incident (P0)

### What Happened

The third-party billing system silently changed the response format of its PDF download endpoint. Instead of returning raw PDF bytes (`application/pdf`), it began returning a ZIP archive containing the PDF. No versioning. No changelog. No notice.

**Impact:** All redirect requests for managed-membership invoices began failing. Users clicking "View Invoice" received a corrupt file. The feature was effectively broken for the entire non-OD user segment.

### Diagnosis

![P0 Incident Sequence](diagrams/p0-fix-sequence.png)

```
Error spike on redirect endpoint
  ↓
S3 stored object: corrupt — browser cannot render
  ↓
Inspect S3 object bytes: magic bytes = PK 03 04 (ZIP header, not PDF)
  ↓
Reproduce live: raw Kube response is a ZIP archive
  ↓
Root cause confirmed: silent third-party contract change
```

### Fix

Applied in the **Billing Adapter only**:

1. Read first 4 bytes of the response buffer.
2. If ZIP magic bytes (`PK\x03\x04`) are detected: decompress archive, extract the first `.pdf` entry, return PDF bytes.
3. Otherwise: return buffer unchanged (backward compatible).

Zero changes in the Invoice Service, Redirect Controller, S3 Service, or any other caller.

### Recovery

| Milestone | Time |
|---|---|
| Detection | T + 15 min |
| Root cause | T + 45 min |
| Fix deployed | T + 180 min |
| Full recovery | T + 240 min |

### Why Recovery Was Fast

1. Structured logging — error was visible in monitoring immediately; no manual log-grepping.
2. Adapter isolation — the fix was a single, contained change at the integration boundary.
3. S3 caching — users who had previously opened an invoice were unaffected (cached PDF was valid).

---

## 10. Lessons Learned

**Third-party systems are not contracts — they are moving targets.** The right response is not to trust external APIs more; it is to isolate them more aggressively behind adapter layers that absorb instability.

**Redis and S3 are not added complexity — they are the right tool at the right layer.** Using PostgreSQL for ephemeral token storage and streaming binary blobs through the application tier would have been over-engineering in the wrong direction.

**Identity resolution is infrastructure, not a one-off query.** The `account_id → contact_id` bridge encodes a fundamental fact about the system's identity model. Treating it as infrastructure — a named service call — means it is reusable, testable, and changeable in one place.

**Best-effort over all-or-nothing for non-critical sub-operations.** For operations that enhance a response rather than constitute it, prefer best-effort semantics. A partial invoice list is a degraded experience. A failed invoice list is a broken one.

**The adapter pattern is operational resilience, not just code structure.** Fixing the P0 inside the Adapter rather than the service layer was about minimising blast radius under production pressure — not clean code.

---

## 11. Phase 2 — Query-Based Search

Phase 1 always returns the latest 5 invoices. Phase 2 (planned) extends the same endpoint with optional search parameters — no new endpoint, no breaking changes.

| Call | Behavior |
|---|---|
| `GET /invoices` | Latest 5 (existing — unchanged) |
| `GET /invoices?invoice_number=XXX` | Exact match — Non-OD only |
| `GET /invoices?order_number=XXX` | Exact match — OD only |
| `GET /invoices?from=YYYY-MM-DD&to=YYYY-MM-DD` | Latest 5 in date range |
| `GET /invoices?month=YYYY-MM` | Latest 5 in month |
| `GET /invoices?year=YYYY` | Latest 5 in year |

Key rules carried forward: only one search method per request, empty results return `200 { invoices: [], count: 0 }` not a 404, OD date searches reject periods older than 4 months (stored URLs expire).

---

## Redis Short-Link Pattern

![Redis Short-Link Pattern](diagrams/redis-shortlink.png)

## S3 Caching Flow

![S3 PDF Caching Flow](diagrams/s3-caching.png)

---

## Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js + NestJS (TypeScript) |
| API style | REST |
| Database | PostgreSQL |
| Cache / Token store | Redis |
| Object storage | AWS S3 |
| Auth | JWT (Identity Service) |
| External billing | Third-party SaaS via HTTP |
| Deployment | Kubernetes |

---

*This repository contains no proprietary code, no confidential endpoint names, no credentials, and no internal identifiers. It is a public engineering case study demonstrating systems design and engineering judgment.*
