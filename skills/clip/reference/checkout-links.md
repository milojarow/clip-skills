# Checkout API — hosted payment links (card-not-present)

Generate a Clip-hosted payment link, hand it to your customer (WhatsApp, email, QR), they pay on Clip's page. No PCI, no terminal. This is the simplest way to charge a card remotely.

There are **two versions** — pick one and stick to it; they differ in base URL, auth header, and webhook shape.

| | **v2 (recommended)** | **v1** |
|---|---|---|
| Base URL | `https://api.payclip.com/v2` | `https://api-gw.payclip.com` |
| Auth header | `Authorization: Basic <token>` | `x-api-key: <token>` |
| Order ref field | `metadata.external_reference` | `metadata.me_reference_id` |
| Payment methods | card-centric + MSI/brand config | `["CARD","CASH"]` (supports cash) |
| Extras | `qr_image_url`, installments config | — |
| Webhook | thin `checkout-api` ping → GET status | rich payload (see [webhooks.md](webhooks.md)) |

## Create a payment link

`POST /checkout` (v2: `…/v2/checkout`)

Required body fields (both versions):

| Field | Type | Notes |
|---|---|---|
| `amount` | number | min 1, max 2 decimals |
| `currency` | string | ISO 4217, e.g. `MXN` (also `USD`, see below) |
| `purchase_description` | string | ≤250 chars, shown to customer |
| `redirection_url` | object | `{ success, error, default }` URLs to return the customer to |

Useful optional fields:
- `expires_at` — UTC `YYYY-MM-DDTHH:MM:SSZ`. Default **3 days** from creation.
- `metadata` — `{ external_reference` (v2) / `me_reference_id` (v1)`, customer_info:{name,email,phone}, billing_address, shipping_address }`. `customer_info` pre-fills the checkout.
- `webhook_url` — per-link notification endpoint.
- **v2** `custom_payment_options`: `{ international_enabled, installments_msi:[3,6,9,12,18,24], payment_method_brands:["visa","mastercard","amex","carnet","diners"], payment_method_types:["debit","credit","cash"] }` (MSI must be enabled in your dashboard first).
- **v2** `override_settings`: `{ locale:"es-MX"|"en-US", tip_enabled, merchant_info:{show_contact_info} }`.
- **v1** `override_settings`: `{ payment_method:["CARD","CASH"], enable_tip, locale, currency:{show_currency_code} }`.

```bash
# v2
curl --location 'https://api.payclip.com/v2/checkout' \
  --header "Authorization: Basic $CLIP_TOKEN" \
  --header 'Content-Type: application/json' \
  --data '{
    "amount": 500,
    "currency": "MXN",
    "purchase_description": "Solo crédito VISA a 9 MSI",
    "redirection_url": {
      "success": "https://mi-sitio.com/ok?external_reference=OID123",
      "error":   "https://mi-sitio.com/err?external_reference=OID123",
      "default": "https://mi-sitio.com"
    },
    "custom_payment_options": { "payment_method_types": ["credit"], "installments_msi": [9], "payment_method_brands": ["visa"] },
    "metadata": { "external_reference": "OID123", "customer_info": { "name": "Juan Lopez", "email": "juan@mail.com", "phone": 5512345678 } },
    "webhook_url": "https://mi-sitio.com/clip-webhook"
  }'
```

Response (`200`):
```json
{
  "payment_request_id": "c3effa5a-8ee8-47c6-b115-efcabf8a53f8",
  "object_type": "payment_link",
  "status": "CHECKOUT_CREATED",
  "last_status_message": "Payment Request created successfully",
  "created_at": "2024-09-18T23:10:15Z",
  "payment_request_url": "https://pago.clip.mx/c3effa5a-8ee8-47c6-b115-efcabf8a53f8",
  "modified_at": "2024-09-18T23:10:15Z",
  "expires_at": "2024-09-21T23:10:15Z",
  "qr_image_url": "https://qr.payclip.com/c3effa5a-8ee8-47c6-b115-efcabf8a53f8",
  "api_version": "2"
}
```

Send `payment_request_url` to the customer (or render `qr_image_url`). Save `payment_request_id` to reconcile later.

## Check a link's status

`GET /checkout/{payment_request_id}` (v2: `…/v2/checkout/{id}`, header `Authorization`; v1: `…/checkout/{id}`, header `x-api-key`).

`status` lifecycle: **CHECKOUT_CREATED → CHECKOUT_PENDING → CHECKOUT_COMPLETED** (or `CHECKOUT_CANCELLED` after 5 failed attempts, `CHECKOUT_EXPIRED` past `expires_at`). When `COMPLETED`, the response includes `receipt_no` (your reconciliation key — see [transactions-api.md](transactions-api.md)).

## Return URL — Clip appends nothing; embed your own ref

On success Clip redirects the customer to your `redirection_url.success` **exactly as you set it**. It does **not** append the `payment_request_id` or `receipt_no`. The docs' own examples embed a *merchant* id in the URL (e.g. `…/success?external_reference=OID123456789`), so if you need to know which order came back, **you** put your own id there at create time. You can't put the `payment_request_id` in it — you only get that in the create *response*, after the success URL has already been sent.

Consequence: a return / "thank-you" page **can't confirm a payment by reading the URL alone**. Confirm via one of:
- the **webhook** (`webhook_url` on the create call) — reconcile server-side (see [webhooks.md](webhooks.md));
- your own store mapping `your_ref → payment_request_id`, then `GET /v2/checkout/{id}`;
- the **email receipt** Clip sends the payer (carries the receipt number).

*Validated against production: a completed payment auto-redirects to the bare `success` URL with no query string.*

## Embedded checkout — pay on your own page (secure, no key exposed)

To let the customer pay **without leaving your site** while keeping `key`+`secret` server-side: create the link server-side (above), then load Clip's embedded SDK with the `payment_request_id`. Clip opens its checkout as an **overlay on your page** (no redirect). The browser only ever receives the `payment_request_id` (a single-payment token) — **never the API key**.

```html
<button class="clipCheckoutButton">Pagar</button>
<script id="checkoutClipPlugin" type="module"
        src="https://sdk.clip.mx/js/v1/checkout.js"
        payment_request_id="<PAYMENT_REQUEST_ID>"></script>
```

⚠️ **Gotcha (silent dead button):** `checkout.js` registers its click handler on the page's **`DOMContentLoaded`** event. So **both** the `<script>` **and** the `clipCheckoutButton` `<button>` MUST be present in the **initial, server-rendered HTML** — they have to exist before that event fires. If you inject either of them late (from a React `useEffect`, or any client-side code that runs after mount), `DOMContentLoaded` has already fired: the plugin never binds the button and you get a **dead button — no click handler, no console error, no clue**. This is the classic trap in an SPA / Next.js App Router page where the instinct is to append third-party scripts on the client.

**The fix:** emit the `<script>` + `<button>` from the **server** (a server component in the App Router) so they land in the first HTML payload. `type="module"` is deferred and runs after parse but before `DOMContentLoaded`, so the listener registers in time. Note **`next/script` with `strategy="afterInteractive"` is also too late** — it runs post-`DOMContentLoaded` for the same reason; the markup has to be in the SSR output, not script-injected.

**No sandbox to dry-run this:** Checkout links have **no sandbox** (only Transparent Checkout does — see [sandbox-testing.md](sandbox-testing.md)). The embedded `DOMContentLoaded` wiring can only be exercised against **production** — you hit it live or not at all.

This is the **secure on-site option** — vs the Transparent Checkout **SDK**, which renders an inline card form but **exposes the API key** (see [checkout-transparente.md](checkout-transparente.md)). Trade-off: embedded is Clip's overlay/modal, not an inline element you place in your own layout.

## Recurring payments / subscriptions

Clip **does** support recurring billing — "**Pagos Recurrentes**" in the dashboard: create a **plan** (price + frequency weekly/biweekly/monthly + duration); subscribers sign up through a **subscription payment link** (card, or cash at convenience stores), pay the first charge, and every charge after is automatic. Dashboard tabs: Planes / Suscriptores / Pagos.

⚠️ This is **not in the public REST API docs** (developer.clip.mx) — it looks **dashboard-managed**: create the plans in the dashboard, then embed each plan's subscription link on your site (e.g. one link per pricing tier). Whether plans/subscribers can be created **programmatically via an API is unconfirmed** — the public docs don't cover it. Don't assume one exists without checking the dashboard's developer panel or asking Clip.

## Other payment methods on a link
- **Cash (v1, verified path):** `override_settings.payment_method` includes `"CASH"` → the link shows a barcode/cash-pay option.
- **Cash / bank transfer on v2 (docs disagree, unverified by probe):** Clip's docs both enumerate v2 `payment_method_types` as `["debit","credit","cash"]` and elsewhere instruct adding `"bank_transfer"` to that same field — the two pages don't match. If a v2 link must carry cash/SPEI, test it; v1 cash is the confirmed route.
- **USD:** `currency: "USD"` + `custom_payment_options.international_enabled: true`.

## Errors
`400` invalid input (codes 001–005) · `401` bad token (code 011) · `403` request blocked — **site hosted outside MX/US** must contact Customer Happiness · `412` rate limit (031) · `500` internal (101).
