# Transactions API — query your sales (reporting)

Read-only reporting of the payments your Clip account has received (terminal, links, online — all of them). This is what the "API de Transacciones" promotional video describes.

- **Base URL:** `https://api-gw.payclip.com`
- **Auth header:** `Authorization: Basic <BASE64>` (see [authentication.md](authentication.md))
- **Accept:** `application/vnd.com.payclip.v1+json` (detail) / `…v2+json` (list) — versioned media type

> Don't copy this `Authorization: Basic` header onto a `/settlements` (Deposits) call — Deposits wants `x-api-key`. Same host, different header. See [authentication.md](authentication.md).

> ⚠️ There is a **second**, overlapping `GET /payments` on `https://api.payclip.com` that belongs to Transparent Checkout (richer object: `customer`, `payment_method`, `installments`). That one is documented in [checkout-transparente.md](checkout-transparente.md). For plain sales reporting, use the `api-gw.payclip.com` endpoints below.

## List transactions by date range

`GET /payments`

| Query param | Req | Type | Notes |
|---|---|---|---|
| `from` | yes | date-time (ISO 8601, e.g. `2024-02-22T00:00:00Z`) | start, inclusive |
| `to` | yes | date-time | end, inclusive |
| `status` | no | enum `paid` \| `cancelled` | |
| `last4` | no | string | last 4 digits of the card |
| `limit` | no | integer | default 20, **max 100** |
| `pagination_token` | no | base64 string | from `meta.pagination_token` of the previous page |

```bash
curl --location 'https://api-gw.payclip.com/payments?from=2024-02-22T00:00:00Z&to=2024-02-22T23:59:59Z&limit=100' \
  --header "Authorization: Basic $CLIP_TOKEN" \
  --header 'Accept: application/vnd.com.payclip.v2+json'
```

Response (`200`):
```json
{
  "items": [
    {
      "receipt_no": "WpJi058",
      "created_at": "2022-07-30T18:52:42Z",
      "location": { "longitude": "-103.36", "latitude": "20.70" },
      "user_email": "cajero@example.com",
      "status": "Paid",
      "payment_method": "CREDIT",
      "sub_type": "EMV_SIGNATURE",
      "card": { "brand": "MC", "issuer": "BANAMEX", "last4": "4352" },
      "currency": "MXN",
      "terms": null,
      "amount": "150.00",
      "tip": "0.00",
      "total": "150.00",
      "merchant_invoice": ""
    }
  ],
  "query": { "from": "…", "to": "…", "limit": "1", "last4": "1234", "status": "Paid" },
  "meta": { "limit": "1", "pagination_token": "Mg==", "item_type": "Payment" },
  "response_messages": []
}
```

**Date-range limits (hard):** the window can span **at most 30 consecutive days**, and you cannot query dates **older than 1 year**. Exceeding either → `400` (`payclip.bad.request`).

## Get one transaction by receipt number

`GET /payments/receipt-no/{receipt_no}`

```bash
curl --location 'https://api-gw.payclip.com/payments/receipt-no/1iNzWOR' \
  --header "Authorization: Basic $CLIP_TOKEN" \
  --header 'Accept: application/vnd.com.payclip.v1+json'
```

Response (`200`):
```json
{
  "query": { "receipt_no": "1iNzWOR" },
  "meta": { "item_type": "payment" },
  "item": {
    "receipt_no": "1iNzWOR",
    "created_at": "2022-01-10T14:36:13.745Z",
    "location": { "latitude": -111.90, "longitude": 111.90 },
    "status": "Paid",
    "amount": 200, "currency": "MXN", "terms": null, "tip": 0, "total": 200,
    "payment_method": "Credit", "sub_type": "SWIPE",
    "card": { "brand": "MasterCard", "last4": "4352", "issuer": "BANAMEX" },
    "merchant_invoice": null,
    "user_email": "cajero@example.com"
  },
  "response_messages": []
}
```

`404` returns `response_messages: [{ "severity":"Error", "code":"payclip.not.found", "text":"Could not find the receipt no." }]`.

## Errors
`401` Unauthorized · `403` Forbidden · `404` Not found (bad path param) · `500` Internal.

## Reconciliation
`receipt_no` is the join key across the whole platform — it appears in the confirmation email, the Clip dashboard, downloadable reports, the app (as `eVoucher #`), and every webhook. Match a webhook's `receipt_no` against this API to confirm a sale. See [webhooks.md](webhooks.md).
