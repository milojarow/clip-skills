---
name: clip
description: Clip (payclip.com) is Mexico's card-payment platform. Use when working with the Clip REST API — charging cards in Mexico via a Clip terminal or payment link, generating payment links (Checkout), tokenizing cards and charging on-site (Transparent Checkout), charging by SPEI transfer or cash, pulling transaction or deposit/settlement reports, issuing refunds, driving a Clip PinPad reader, handling Clip webhooks, building the Base64 auth token, or troubleshooting Clip 401 / PINPAD / CL-code errors. Covers Clip readers (Pro 2, Total, Ultra, Plus, Stand) and the api.payclip.com / api.payclip.io / api-gw.payclip.com endpoints. Not for clipboard/cliphist managers, video-clip editing, or other payment processors (Stripe, MercadoPago, Conekta, PayPal).
---

# Clip — payments API operating manual

> **💳 ACTIVE-SKILL MARKER:** Prefix your reply with 💳 **only on turns where the work touches the `clip` domain** — the Clip/payclip payments API (auth, transactions, deposits, refunds, checkout, transparent checkout, pinpad, webhooks) — regardless of layer/project. On turns that do NOT touch it (typecheck, build, git ops, work in other domains), **omit 💳** even if the skill loaded earlier. If other active skills also apply, **stack their emojis**.

Clip is a Mexican card-payment company (terminals + online). This skill is how you drive its REST API without re-discovering its quirks. All amounts are MXN by default; the API is documented at developer.clip.mx.

## Auth model — one token, two headers (the #1 gotcha)

Token = `base64("<API_KEY>:<SECRET>")`. The **header name changes per API**:

- `Authorization: Basic <token>` → Transactions, Refunds, Transparent Checkout, Checkout-v2, PinPad
- `x-api-key: <token>` (no `Basic ` prefix) → **Deposits** and **Checkout-v1** only

Same Base64 value, different header. Wrong header → `401`. Test credentials are prefixed `test_` and auto-route to sandbox. Full detail + how to mint credentials: [reference/authentication.md](reference/authentication.md).

## Pick the right path by what you're charging (decision tree)

| You want to… | Use | Notes |
|---|---|---|
| Charge a **present card** on a **Pro 2 / Total 2 / Plus 2** | the on-device **SDK Terminal** or the normal Clip app — **NOT** a REST call | Pro 2/Total 2 are Android readers (SDK Terminal); the Plus 2 pairs by Bluetooth to the phone's Clip app. None are driven by the backend PinPad API. Their sales still show up in Transactions/Deposits/Refunds. |
| Charge a **present card** on a **Total 3 / Ultra / Clip PinPad / Stand 2** | **PinPad API** | Backend wakes the reader by serial. [reference/pinpad-api.md](reference/pinpad-api.md) |
| Charge a card **remotely / card-not-present** | **Checkout link** | Hosted page; send URL/QR. [reference/checkout-links.md](reference/checkout-links.md) |
| Charge a card **on your own site/app** (on-site) | **Transparent Checkout** | `card_tokens` → `payments`; needs PCI or the JS SDK. [reference/checkout-transparente.md](reference/checkout-transparente.md) |
| Charge **without a card** — SPEI transfer or cash | **Transparent Checkout** (SPEI) · **Checkout link** (cash) | SPEI: `payment_method:{id:"spei"}` → CLABE ([checkout-transparente.md](reference/checkout-transparente.md)). Cash / `bank_transfer` on a link ([checkout-links.md](reference/checkout-links.md)). |
| **Report / reconcile / refund** (any reader, incl. Pro 2) | **Transactions / Deposits / Refunds** | Account-level, always available. |

## API surface map

| Area | Endpoints | Base URL | Header | Reference |
|---|---|---|---|---|
| Auth | (token build) | — | — | [authentication.md](reference/authentication.md) |
| Transactions | `GET /payments`, `GET /payments/receipt-no/{receipt_no}` | `api-gw.payclip.com` | `Authorization` | [transactions-api.md](reference/transactions-api.md) |
| Deposits | `GET /settlements`, `GET /settlements/{id}` | `api-gw.payclip.com` | `x-api-key` | [deposits-api.md](reference/deposits-api.md) |
| Refunds | `POST /refunds`, `GET /refunds/{id}` | `api.payclip.com` | `Authorization` | [refunds-api.md](reference/refunds-api.md) |
| Checkout links | `POST /checkout`, `GET /checkout/{id}` | `api.payclip.com/v2` (v2) · `api-gw.payclip.com` (v1) | v2 `Authorization` · v1 `x-api-key` | [checkout-links.md](reference/checkout-links.md) |
| Transparent Checkout | `POST /card_tokens` (`api-secure`), `POST /payments`, `GET/PATCH /payments/{id}` (status, capture/void), `GET /payment_methods`, `…/installments` | `api-secure` / `api.payclip.com` | `Authorization` | [checkout-transparente.md](reference/checkout-transparente.md) |
| PinPad | `POST/GET/DELETE /payment`, `GET /devices/status` | `api.payclip.io/f2f/pinpad/v1` | `Authorization` | [pinpad-api.md](reference/pinpad-api.md) |
| Webhooks | (inbound to you) | — | — | [webhooks.md](reference/webhooks.md) |
| Sandbox | Transparent Checkout only | — | — | [sandbox-testing.md](reference/sandbox-testing.md) |
| Errors | codes & statuses | — | — | [common-errors.md](reference/common-errors.md) |

## Quick reference

- **Build token:** `printf '%s' "$KEY:$SECRET" | base64 -w0`.
- **List a day's sales:** `GET api-gw.payclip.com/payments?from=…Z&to=…Z` (range ≤30 days, ≤1 year old).
- **What got deposited:** `GET api-gw.payclip.com/settlements?from=YYYY-MM-DD&to=YYYY-MM-DD` (≤90 days, `x-api-key`).
- **Refund:** `POST api.payclip.com/refunds` `{amount, reason, reference:{type:"receipt"|"transaction", id}}`.
- **Charge remotely:** `POST api.payclip.com/v2/checkout` → send `payment_request_url`.
- **Charge on-site:** `POST api-secure.payclip.com/card_tokens` → `POST api.payclip.com/payments` (token lives 15 min).
- **Reconcile:** match `receipt_no` across webhooks and the Transactions/Deposits APIs.

## Walls already mapped (don't re-hit)

- Wrong auth header (`Basic` vs `x-api-key`) is the usual `401`.
- The **Pro 2 cannot be charged by the REST PinPad API** — it's an SDK-Terminal reader.
- **Sandbox exists only for Transparent Checkout**; everything else is tested in production.
- Card tokens **expire in 15 minutes** and are single-use.
- PinPad `GET /payment` takes a **query param `pinpadRequestId`** (camelCase), not a path segment.
- There are **two** `GET /payments` (Transactions on `api-gw`, Transparent-Checkout payment on `api.payclip.com`) — different gateways, different response shapes.
- Checkout `403` if your site is hosted outside MX/US.
- Deposits `/settlements` can return `500 {"message":null}` even with the correct `x-api-key` + `Accept` (observed on an account with no card sales in the window) — a wrong header gives `401`, so a `500` is **not** your auth.
- Checkout's success redirect carries **no** payment id — Clip returns to the bare `success` URL. Confirm via the webhook or the email receipt, not the return URL.
- The Clip **API key is a full-access credential** — via `Authorization: Bearer <key>` it charges, reads transaction PII, and reaches refunds (the `secret` adds nothing). So the Transparent-Checkout **SDK exposes a dangerous key** in the browser; for secure on-site payments use the **embedded Checkout** (only the `payment_request_id` reaches the client).
- Clip's **embedded checkout.js binds on `DOMContentLoaded`** → render its `<script>` in the **initial HTML**, never inject it from a `useEffect` / after load (else the init never runs and the button does nothing).
- Clip **does have recurring payments / subscriptions** — but as a **dashboard product** ("Pagos Recurrentes"), not in the public REST API (portal re-checked 2026-07: six APIs listed, none subscriptions). Plans are created in the dashboard and shared as subscription links; a programmatic API for plans/subscribers is **unconfirmed** — don't assume one exists. Detail: [checkout-links.md](reference/checkout-links.md).

## What this skill does NOT contain

This is the **generic Clip API manual**. It holds no real API keys, terminal serial numbers, merchant IDs, business names, or account-specific config. Operator-specific values (your key/secret, your reader's serial, which business the account belongs to, prod vs test) live in your secrets layer and memory — never in this repo. The skill stays copyable to any Clip merchant.

## When to update this skill

After any session that discovers a new endpoint, a new error code, or a reader/integration nuance. Keep entries generic — patterns and examples, never real credentials or IDs. The git log of this repo is the diary.
