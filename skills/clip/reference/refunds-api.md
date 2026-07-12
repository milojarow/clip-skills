# Refunds API — refund a previously approved payment

Total or partial refund of an **Approved** payment, plus status lookup.

- **Base URL:** `https://api.payclip.com`
- **Auth header:** `Authorization: Basic <BASE64>` (see [authentication.md](authentication.md))

## Request a refund

`POST /refunds`

Body:

| Field | Req | Type | Notes |
|---|---|---|---|
| `amount` | yes | number (float) | amount to refund; less than the original = partial refund |
| `reason` | yes | string | free text, e.g. `"Articulo defectuoso"` |
| `reference` | yes | object | which payment to refund |
| `reference.type` | yes | enum `transaction` \| `receipt` | identify by transaction id or by receipt number |
| `reference.id` | yes | string | the transaction id (UUID) or the `receipt_no` |

```bash
# By transaction id
curl --location 'https://api.payclip.com/refunds' \
  --header "Authorization: Basic $CLIP_TOKEN" \
  --header 'Content-Type: application/json' \
  --data '{
    "reference": { "type": "transaction", "id": "c4e4294d-3cfb-4c6d-bff1-a66edd15d1c8" },
    "amount": 0.01,
    "reason": "Articulo defectuoso"
  }'

# By receipt number
curl --location 'https://api.payclip.com/refunds' \
  --header "Authorization: Basic $CLIP_TOKEN" \
  --header 'Content-Type: application/json' \
  --data '{ "reference": { "type": "receipt", "id": "PigbE6lU" }, "amount": 80.5, "reason": "Articulo defectuoso" }'
```

Response (`200`) — same shape as the GET below.

## Look up a refund

`GET /refunds/{refund_id}`

```bash
curl --location 'https://api.payclip.com/refunds/af4e688f-95a3-44c1-a9d0-c11dcd35365d' \
  --header "Authorization: Basic $CLIP_TOKEN"
```

Response (`200`):
```json
{
  "id": "af4e688f-95a3-44c1-a9d0-c11dcd35365d",
  "transaction_id": "87a6a7f0-0488-4ed2-8d01-91d19a97057b",
  "status": "approved",
  "status_message": "Refunded",
  "amount": "0.01",
  "receipt_no": "RFrK3hJ2",
  "created_at": "2026-04-27T18:06:23.803Z",
  "currency": "MXN",
  "reference": { "type": "transaction", "id": "bf31e759-3990-42ed-9009-1fd1fbdc214e" },
  "reason": "Articulo defectuoso"
}
```

## Errors
- `400` — required fields missing.
- `403` — Forbidden (Clip's docs label it "unauthorized"; don't confuse it with the wrong-header `401` story).
- `404` — payment doesn't exist or isn't eligible for refund (e.g. not Approved). Refund-lookup 404 → `{ "message":"Not found", "code_message":"AI4040", "detail":"Refund ID does not exist" }`.
- `409` — conflict with refund validation rules, e.g. `{ "error_code":"AI1801", "message":"Conflict", "detail":["The refund amount is greater than the original"] }`.
- `500` — internal.

## Notes
- Only **Approved** payments are refundable. A partial refund reduces the original payment's `amount_refunded` (visible in the Transactions/Transparent-Checkout payment object).
- The refund's own `receipt_no` (e.g. `RFrK3hJ2`) is distinct from the original sale's `receipt_no`.
