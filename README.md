# clip-skills

**Use the Clip (payclip.com) card-payment API in Mexico — straight from a Claude Code session.**

## What is this?

A Claude Code skill (operating manual) for driving Clip's REST API: authentication, Transactions, Deposits, Refunds, Checkout payment links, Transparent Checkout (card tokens + payments), the PinPad present-card API, the webhook flavors, and the sandbox. Built from the official docs at developer.clip.mx.

### Why this skill exists

- Clip's auth header is **not uniform**: some APIs want `Authorization: Basic <b64>`, others `x-api-key: <b64>` — same Base64 token, different header. Mixing them up returns 401.
- **The reader model matters.** The REST PinPad API (backend triggers a charge on a physical reader) supports only **Total 3 / Ultra / Clip PinPad / Stand 2**. The **Pro 2 / Total 2** charge through the on-device **Android SDK**, not a backend REST call — so "charge my Pro 2 from a script" is not what the REST API does.
- The **sandbox only covers Transparent Checkout** — Transactions, Deposits, Refunds and PinPad have no test environment.
- Reconciliation hinges on `receipt_no` / `payment_request_id` / `payment_request_code` matched across **five different webhook payloads** — three thin pings (Transparent Checkout, Checkout-v2, PinPad) plus two that carry data (Checkout-v1, Postback/POS).

## The skill

| Skill | Description |
|-------|-------------|
| **clip** | Clip payments REST API: auth, transactions, deposits, refunds, checkout links, transparent checkout, pinpad, webhooks, sandbox. |

## Installation

Add this marketplace in Claude Code:

```
/plugin → Marketplaces → Add Marketplace → milojarow/clip-skills
```

Then install:

```
/plugin → Discover → clip-skills → Install
```

## Requirements

- A Clip account with developer credentials (API key + secret), created in the developer panel at dashboard.clip.mx.
- Identity verification (KYC) for card-present and international-card flows.

## License

MIT
