# Gideon Bawa

**Full-Stack AI Product Engineer · Lagos, Nigeria (UTC+1)**

I build web apps for teams that need to check an AI answer or process a payment safely. In [DocuPilot](https://github.com/bawagideon/docupilot), readers can compare an answer with the original passage. In [Webhook Billing Bridge](https://github.com/bawagideon/webhook-billing-bridge), I tested what happens when 20 threads try to handle the same payment event at once.

[Engineering portfolio](https://gideonbawa-website.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/gideon-bawa-52894a388/) · Open to remote roles worldwide

## Try the products

- **[Deep Roots](https://deep-roots-neon.vercel.app/)** — Start with a photo, phrase or link. Explore a map of connected ideas and see which claims are established, open to interpretation or still unanswered.
- **[Bible Rhema AI](https://bible-rhema-ai.vercel.app/)** — Study a passage alongside cross-references and original-language word roots, then carry your notes into a sermon draft.
- **[DocuPilot](https://gideonbawa-website.netlify.app/work/docupilot/)** — See how keyword and vector search work together to find the passage behind a document answer.

## Explore the code

| Repository | Engineering question |
| --- | --- |
| [DocuPilot](https://github.com/bawagideon/docupilot) | How do you trace a generated answer back to a verbatim citation? |
| [EvalForge](https://github.com/bawagideon/evalforge) | Can a test suite catch a drop in answer quality before a prompt change ships? |
| [ModelGate](https://github.com/bawagideon/modelgate) | How should an app switch model providers while respecting a spending limit? |
| [SupportOps AI](https://github.com/bawagideon/supportops-ai) | When should a support agent hand a ticket to a person? |
| [Webhook Billing Bridge](https://github.com/bawagideon/webhook-billing-bridge) | What happens when two workers receive the same payment event? |
| [Spreadsheet Chaos Cleaner](https://github.com/bawagideon/spreadsheet-chaos-cleaner) | How do you normalize messy CRM exports and remove duplicate contacts? |

## Inside Webhook Billing Bridge

A payment provider can retry an event before the first request finishes. If two workers both check for a receipt before either writes it, both can dispatch the same event.

I use an atomic claim on the event ID. The gateway checks the timestamp and signature first, then only the worker that claims the event can dispatch it. In a test with 20 concurrent threads, the bridge recorded no duplicate downstream deliveries.

<details>
<summary>See the Stripe event flow</summary>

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

</details>

## Tools I use

- **AI and data** — Python, PostgreSQL, pgvector, LangGraph, Supabase
- **Web applications** — TypeScript, React, Next.js, Node.js, Express, Three.js
- **Testing and delivery** — Jest, Vitest, GitHub Actions, Docker, Vercel, Netlify

Have a product or role in mind? [Message me on LinkedIn](https://www.linkedin.com/in/gideon-bawa-52894a388/) with the workflow you want to improve.
