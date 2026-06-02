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

*Verified in production (2026-06-02): a completed payment auto-redirected to the bare `success` URL with no query string.*

## Other payment methods on a link
- **Cash (v1):** `override_settings.payment_method` includes `"CASH"` → the link shows a barcode/cash-pay option.
- **Bank transfer (SPEI):** add `bank_transfer` to `payment_method_types`.
- **USD:** `currency: "USD"` + `custom_payment_options.international_enabled: true`.

## Errors
`400` invalid input (codes 001–005) · `401` bad token (code 011) · `403` request blocked — **site hosted outside MX/US** must contact Customer Happiness · `412` rate limit (031) · `500` internal (101).
