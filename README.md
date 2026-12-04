# BS Asistan — a Turkish voice assistant, sold and delivered end to end

<div align="center">
  <img src="assets/landing.png" alt="BS Asistan landing page" width="100%">
</div>

**Live:** [asistan.bsdijital.com.tr](https://asistan.bsdijital.com.tr)

A small business can buy a Turkish-speaking voice assistant for its website and have it answering calls the same day. Not a demo, not a chatbot widget with a "contact sales" button — the whole commercial chain is in the product: the sales site, the order form, the payment, the automatic agent setup, the invoice, and the customer's own panel.

Source is **private**. This repository is the case study: what the product does, how the chain is put together, and the decisions behind it.

## The four assistants

| Role | What it does on the site |
|---|---|
| **Sekreter** | Answers, takes messages, routes callers, books appointments |
| **Müşteri Temsilcisi** | Order status, product questions, complaint intake |
| **Satış Danışmanı** | Qualifies visitors, recommends a package, pushes to checkout |
| **Bilgi Asistanı** | Answers from the company's own knowledge base, no sales pressure |

Three packages, monthly. Voice in, voice out, with the site owner able to edit the prompt, the greeting and the knowledge base from their panel.

## The chain, end to end

```mermaid
flowchart TD
  A["Visitor lands on<br/>asistan.bsdijital.com.tr"] --> B["Picks a role + package"]
  B --> C["Order form<br/>validation · KDV split · order no (BS-2026-0001)"]
  C --> D{"Payment"}
  D -->|"live: havale / EFT<br/>order no in the description"| E["Order marked paid<br/>manual confirmation"]
  D -->|"ready, disabled:<br/>PayTR 3D Secure"| F["/api/paytr/callback<br/>hash verified server-side"]
  E --> G["Automatic provisioning<br/>agent created on the provider API"]
  F --> G
  G --> H["Customer panel<br/>prompt · greeting · knowledge base · usage"]
  G --> I["Invoice created"]
  I --> J["Usage metering<br/>minutes per period"]
```

Payment defaults to bank transfer so the product could be sold before the payment institution approved the merchant — the PayTR adapter was written first and stays behind a flag (`paytr_enabled=false`) until approval lands. Nothing in the UI shows a card option that would fail.

## How it is built

```mermaid
flowchart LR
  subgraph App["One folder · one process"]
    HTTP["Python http.server<br/>routing + templates"]
    SESS["Session cookie<br/>12h · admin key"]
  end
  DB[("SQLite<br/>orders · customers · usage")]
  LLM["ElevenLabs<br/>voice agents"]
  PAY["PayTR<br/>3DS adapter"]
  MAIL["Invoice / mail"]

  HTTP --> DB
  HTTP --> LLM
  HTTP --> PAY
  HTTP --> MAIL
```

- **Python standard library + SQLite.** No framework, no ORM, no build step. Deploys as a folder, runs on a €5 box, and one person can read the entire codebase in an evening.
- **Hash-verified payment callbacks.** The PayTR callback validates the hash server-side before an order is allowed to change state; the browser is never trusted.
- **Provisioning separated from payment.** An order reaching "paid" is what triggers agent creation, so a manual transfer and a card payment take the identical path.
- **`main` is the stable branch.** Changes arrive by branch and PR, deployment is deliberate, never automatic.

## What this taught me

The hard part of a voice-assistant product is not the voice model — it is the ninety seconds after a customer pays. If the agent is not live with their text by then, the sale turns into a support ticket. Provisioning, invoicing and the customer panel were worth more than any prompt engineering.

---

BS Digital Teknoloji A.Ş., İstanbul · [bsdijital.com.tr](https://bsdijital.com.tr)
