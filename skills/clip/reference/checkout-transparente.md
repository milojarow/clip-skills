# Transparent Checkout — charge a card on your own site

Keep the customer on your site the whole time. Two steps: **tokenize the card** (`card_tokens`), then **charge the token** (`payments`).

> **PCI gate.** Calling `POST /card_tokens` directly (you touch raw PAN) requires a **valid PCI AoC**. If you don't have it, use Clip's **JS SDK** — it renders Clip's card form, tokenizes client-side (you never see the PAN, no PCI needed), and returns a `card token id` you charge with the same `POST /payments`. Either way you still need identity verification (KYC).

This is also the **only** product with a sandbox — see [sandbox-testing.md](sandbox-testing.md).

> **🔑 SECURITY — the SDK exposes a full-access key.** The SDK authenticates with your **API key in the browser**, and that key is **not** a tokenize-only publishable key like Stripe's. Verified by probing: the API key alone (via `Authorization: Bearer <key>`) can **charge, read your transactions (customer PII), and reach the refunds endpoint** — the `secret` adds no protection (the key alone already does everything via `Bearer`). Putting it in client JS on a **public site is dangerous**. For on-site payments without exposing the key, use the **embedded Checkout** instead (link created server-side; only the `payment_request_id` reaches the browser — see [checkout-links.md](checkout-links.md)). Reserve the SDK for a non-public/internal page, or when you knowingly accept the exposure.

## 1. Tokenize the card

`POST https://api-secure.payclip.com/card_tokens` · `Authorization: Basic <token>`

```bash
curl --location 'https://api-secure.payclip.com/card_tokens' \
  --header "Authorization: Basic $CLIP_TOKEN" \
  --header 'Content-Type: application/json' \
  --data '{
    "cardholder_name": "John Doe",
    "card_number": "5555444433332222",
    "card_exp_month": "05",
    "card_exp_year": "28",
    "cvv": "111"
  }'
```

Response (`200`):
```json
{
  "id": "0915e7-f6f-862-89e-0c5d71ae6",
  "last_digits": "2222", "bin": "555544", "brand": "MASTERCARD", "card_type": "Credit",
  "created_at": "2024-02-11T09:52:39Z",
  "expires_at": "2024-02-11T10:07:39Z",
  "card_exp_year": "28", "card_exp_month": "05", "cardholder_name": "John Doe"
}
```

> ⚠️ The card token **expires in 15 minutes and is single-use.** Generate it right before the charge.

Errors: `CL1103` card expired · `CL2200` invalid card data · `CL2201` invalid card for token · `AI1300` BIN not found · `CL2290` decoder error.

## 2. Charge the token

`POST https://api.payclip.com/payments` · `Authorization: Basic <token>`

```bash
curl --location 'https://api.payclip.com/payments' \
  --header "Authorization: Basic $CLIP_TOKEN" \
  --header 'Content-Type: application/json' \
  --data '{
    "amount": 0.01,
    "currency": "MXN",
    "description": "Compra en mi tienda",
    "payment_method": { "token": "0915e7-f6f-862-89e-0c5d71ae6" },
    "customer": { "email": "cliente@ejemplo.com", "phone": "5555555555" }
  }'
```

Response (`200`, abridged):
```json
{
  "id": "3d62e0-57a8-d22-a90-d59e0d94f",
  "amount": 0.01, "net_amount": 0.01, "paid_amount": 0.01, "captured_amount": 0.01,
  "capture_method": "automatic", "installments": 1,
  "currency": "MXN", "country": "MX",
  "receipt_no": "SzWn",
  "payment_method": { "id": "master", "type": "credit_card", "card": { "bin": "555555", "issuer": "SANTANDER", "last_digits": "2222" }, "token": "0915e7-…" },
  "status": "approved",
  "status_detail": { "code": "AP-PAI01", "message": "paid" },
  "approved_at": "2024-02-27T04:14:50Z",
  "refunds": [], "amount_refunded": 0
}
```

Errors: `CL1307` card token not found · `CL1607` card token expired · `CL1310` installment invalid · `CL1136` transaction amount limit reached · `CL2200` input validation.

## Status codes (`status_detail.code`)
| code | status | meaning |
|---|---|---|
| `AP-PAI01` | approved | paid |
| `AU-CAP01` | authorized | pending capture (manual) |
| `PE-3DS01` | pending | waiting 3DS |
| `PE-BAT01` | pending | waiting bank transfer (SPEI) |
| `CA-MER01` | cancelled | cancelled by merchant |

## Authorize now, capture later (`capture_method: "manual"`)
Add `"capture_method": "manual"` to the charge → status `authorized` (`AU-CAP01`). Then:
- **Capture:** `PATCH /payments/{id}` with `{ "paid_amount": 1000, "status": "approved" }`.
- **Void:** `PATCH /payments/{id}` with `{ "status": "cancelled" }` (`CA-MER01`).

## 3DS (`PE-3DS01`)
A `pending` charge with `status_detail.code = PE-3DS01` returns a `pending_action`:
```json
"pending_action": { "type": "open_modal", "url": "https://3ds.payclip.com?transaction=1234" }
```
Render that `url` in an iframe and listen for the `postMessage` carrying `paymentId`; then `GET /payments/{id}` for the final status. (The webhook also fires — see [webhooks.md](webhooks.md).)

## SPEI / bank transfer
Charge with `"payment_method": { "id": "spei" }` → status `pending` (`PE-BAT01`) with a `pending_action`:
```json
"pending_action": { "concept": "SOFA4084", "id": "646180137004128151", "type": "clabe", "expires_at": "2024-11-07T20:36:14Z" }
```
Give the customer the CLABE (`id`) + `concept`; on payment the status flips to `approved` (`AP-PAI01`) and a webhook fires.

## Catalog helpers
- **Payment methods:** `GET https://api.payclip.com/payment_methods?country=MX` → array `{ id, name, type, status, validations[] }` (each method's `validations` give `bin` pattern, `card_number` luhn+length, `cvv` location/length, `accepted_amount` min/max — typically max **300000**).
- **Installments (MSI/MCI):** `GET https://api.payclip.com/payment_methods/installments?amount=50000&payment_method_id=master` (or `&bin=547046`) → array with `installments:[{ quantity, fee, amount, total_amount }]` per issuer. Use it to show the customer the months-without-interest options before charging.

All catalog + payment calls use `Authorization: Basic`.
