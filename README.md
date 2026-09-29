<div align="center">

# Gideon Bawa

### Frontend & AI-Enhanced Developer building reliable software systems, AI agent workflows, and production-oriented web applications.

[![Live Portfolio](https://img.shields.io/badge/Live_Portfolio-gideonbawa--website.netlify.app-00cea8?style=for-the-badge&logo=netlify&logoColor=white)](https://gideonbawa-website.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gideon-bawa-76226922a/)
[![GitHub](https://img.shields.io/badge/GitHub-bawagideon-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/bawagideon)

---

</div>

## 📌 Executive Engineering Overview

I architect and deliver production-grade software systems with an uncompromising focus on **resilience, determinism, and verified invariants**. My work bridges modern, high-performance web frontends with fault-tolerant backend architectures, multi-tenant billing infrastructures, and autonomous agent orchestration loops.

Every deliverable in my public portfolio is built against automated adversarial verification suites, ensuring **0% simulated metrics and 100% verified execution truth**.

---

## ⚡ Core Engineering Competencies

| Domain | Architectural Focus & Invariants |
| :--- | :--- |
| **High-Concurrency Systems** | Atomic memory locking, race-condition mitigation, idempotent deduplication, zero-duplicate downstream dispatch. |
| **Defensive Security & Cryptography** | Timing-safe HMAC-SHA256 signature verification, replay attack prevention (TTL timestamp windows), raw payload quarantine. |
| **Frontend & 3D Interactive Web** | React 18, Next.js 15, TypeScript, Tailwind CSS, Three.js, WebGL, responsive glassmorphism, performance budgeting. |
| **Autonomous AI Workflows** | Governed agent orchestration (Gideon AI HQ), deterministic state machines, human-in-the-loop authority gates, durable event queues. |
| **Double-Entry Financial Ledgers** | Atomic spend pre-allocation holds, provider webhook reconciliation, immutable event-sourced transaction ledgers. |

---

## 🏆 Featured Flagship Deliverable

### [⚡ Webhook Billing Bridge](https://github.com/bawagideon/webhook-billing-bridge)
> **High-reliability payment webhook gateway with timing-safe HMAC-SHA256 verification, atomic event deduplication, and isolated sandbox simulation.**

* **Category:** Distributed Systems & Payment Infrastructure
* **Repository:** [bawagideon/webhook-billing-bridge](https://github.com/bawagideon/webhook-billing-bridge)
* **Interactive Simulator:** [Live Client-Side Sandbox](https://github.com/bawagideon/webhook-billing-bridge/blob/main/public/index.html)
* **Automated CI:** [![CI](https://github.com/bawagideon/webhook-billing-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/bawagideon/webhook-billing-bridge/actions)

#### Verified Benchmark Evidence (Dynamic Sentinel QA)
* **Test Suite:** 11 passing automated integration tests (0 failures).
* **Concurrency Proof:** **0 duplicate downstream deliveries across 20 concurrent threads** under parallel load assault.
* **Side-Channel Protection:** Timing-safe buffer comparison eliminating timing attack vulnerabilities.
* **Replay Attack Window:** Strict $\le 300\text{s}$ timestamp decay enforcement.
* **Audit Seal:** `ev-qa-contract-1790547094069-41f1e2d3`

#### System Architecture & Event Flow
```mermaid
sequenceDiagram
    autonumber
    participant Provider as Payment Provider (Stripe)
    participant Gateway as Webhook Gateway
    participant Verifier as Timing-Safe Verifier
    participant Idempotency as Atomic Event Store
    participant Dispatcher as Reconciliation Plane

    Provider->>Gateway: POST /api/v1/webhooks (Stripe-Signature header)
    Gateway->>Verifier: Validate timestamp (|now - t| <= 300s)
    alt Timestamp Expired
        Verifier-->>Gateway: 400 Bad Request (Replay Guard)
    end
    Gateway->>Verifier: Verify HMAC-SHA256 (Timing-Safe)
    alt Signature Mismatch
        Verifier-->>Gateway: 401 Unauthorized
    end
    Gateway->>Idempotency: Atomic Lock & Claim (event_id)
    alt Duplicate Event
        Idempotency-->>Gateway: Intercepted (Duplicate Ignored, 200 OK)
    end
    Gateway->>Dispatcher: Deliver to Downstream Consumers
    Dispatcher-->>Gateway: 200 OK Accepted
```

---

## 🛠️ Tech Stack & Ecosystem

```text
Languages:       TypeScript, JavaScript (ESNext), Python, SQL
Frontend:        React, Next.js, Tailwind CSS, Three.js, Framer Motion, HTML5/CSS3
Backend:         Node.js, Express, REST APIs, Webhooks, Serverless Functions
Databases & ORM: PostgreSQL, Supabase, SQLite, Redis / In-Memory KV
Security & QA:   HMAC-SHA256, Timing-Safe Buffers, Jest, Vitest, GitHub Actions CI/CD
DevOps & Cloud:  Git, Docker, Netlify, Vercel, Supabase Cloud
```

---

## 🌐 Live Projects & Interactive Demos

* 🌐 **[3D Interactive Portfolio](https://gideonbawa-website.netlify.app/):** Explore 17 production projects, WebGL 3D canvas animations, interactive category filtering, and verified deliverable cards.
* 🛡️ **[Gideon AI HQ](https://github.com/bawagideon):** Autonomous AI workforce control plane orchestrating distributed digital employees with human-in-the-loop governance.

---

## 📬 Let's Connect

* **Email:** [bawagideon98@gmail.com](mailto:bawagideon98@gmail.com)
* **LinkedIn:** [linkedin.com/in/gideon-bawa-76226922a](https://www.linkedin.com/in/gideon-bawa-76226922a/)
* **Portfolio:** [gideonbawa-website.netlify.app](https://gideonbawa-website.netlify.app)

<div align="center">
  <sub>Engineered with deterministic verification and continuous architectural governance.</sub>
</div>
