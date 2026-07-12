# Deposits API (Settlements) — money Clip pays into your bank

Reports of the deposits Clip makes to your bank account, built from your transactions. Two calls: a summary per period, then the breakdown of one report.

- **Base URL:** `https://api-gw.payclip.com`
- **Auth header:** `x-api-key: <BASE64>` — **NOT** `Authorization: Basic`. This is the one back-office API that uses `x-api-key`. Wrong header → `401`. See [authentication.md](authentication.md).
- **Accept:** `application/vnd.com.payclip.v2+json`

## Summary of deposits by period

`GET /settlements`

| Query param | Req | Type | Notes |
|---|---|---|---|
| `from` | yes | date `YYYY-MM-DD` | inclusive; **no older than 90 days** (today counts within the 90) |
| `to` | yes | date `YYYY-MM-DD` | inclusive; ≥ `from` |

```bash
curl --location 'https://api-gw.payclip.com/settlements?from=2025-03-01&to=2025-03-10' \
  --header "x-api-key: $CLIP_TOKEN" \
  --header 'Accept: application/vnd.com.payclip.v2+json'
```

Response (`200`):
```json
{
  "settlements": [
    {
      "disbursement_date": "2025-04-10",
      "settlement_report_id": "OVTWVWZ2B",
      "gross_amount": 1.85,
      "total_fee": 0.04,
      "total_tax": 0.01,
      "total_retention": 0.9,
      "disbursed_net_amount": 0.95,
      "total_transactions": 86,
      "links": { "self": { "href": "/settlements/OVTWVWZ2B", "method": "GET" } }
    }
  ]
}
```

Take `settlement_report_id` (or follow `links.self.href`) to get the breakdown.

## Breakdown of one deposit report

`GET /settlements/{settlement_report_id}`

| Query param | Req | Type | Notes |
|---|---|---|---|
| `page_size` | no | integer 1–100 | default 100 |
| `paging` | no | base64 string | token from `links.next.href` of the previous page |

```bash
curl --location 'https://api-gw.payclip.com/settlements/OVTWVWZ2B?page_size=100' \
  --header "x-api-key: $CLIP_TOKEN" \
  --header 'Accept: application/vnd.com.payclip.v2+json'
```

Response (`200`):
```json
{
  "settlement": {
    "settlement_report_id": "OVTWVWZ2B",
    "merchant_name": "Clip",
    "disbursement_date": "2025-04-10",
    "gross_amount": 1.85,
    "disbursed_net_amount": 0.95,
    "total_transactions": 86,
    "details": [
      {
        "date": "2025-03-30",
        "payments": [
          {
            "receipt_no": "S04Vnpf",
            "payment_date": "2025-03-30",
            "amount": 0.01,
            "terms": null,
            "charges": { "charge": { "fee": 0.0, "tax": 0.0 }, "surcharge": null },
            "tip": 0.0,
            "total_retention": 0.0,
            "settled_amount": 0.01,
            "payment_method": "OTHER",
            "card": { "brand": "MC", "last4": "1907", "issuer": "NU MEXICO FINANCIERA" },
            "merchant_invoice": null,
            "user_email": "cajero@example.com"
          }
        ]
      }
    ]
  },
  "links": { "next": { "href": "/settlements/OVTWVWZ2B?page_size=1&page=eyJ...=", "method": "GET" } }
}
```

**Pagination:** when more pages exist, `links.next.href` carries the next URL (with the `paging`/`page` token). Keep following `links.next` until it's `null`.

## Errors
`400` Bad request (range > 90 days) · `401` Unauthorized (often the wrong header — must be `x-api-key`) · `403` Forbidden · `500` Internal.

⚠️ **A `500 {"message":null}` is not an auth problem.** Observed (2026-07) on every range probed against an account with zero card sales in the window, with the correct `x-api-key` + `Accept` (`Authorization` on the same call correctly returns `401`). Cause unconfirmed — plausibly "no settlements in range" surfacing as a 500 instead of an empty list. Before debugging your request, check whether the account actually had sales in the period ([transactions-api.md](transactions-api.md)).

## Reconciliation
Each `payments[].receipt_no` here ties back to the [Transactions API](transactions-api.md) and the webhooks. `gross_amount = disbursed_net_amount + total_fee + total_tax + total_retention` per report.
