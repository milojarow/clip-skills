# Webhooks — five flavors, and reconciliation

Clip pushes asynchronous payment results to a URL you control. There are **five different webhook payload shapes** depending on which product fired it. Three are thin "ping" notifications (you then GET the resource); two carry data directly (Checkout v1 rich, Postback/POS).

Set the webhook URL either per request (the `webhook_url` field on create) or globally in the **Panel de Desarrollador → Postback Webhook** section.

## 1. Transparent Checkout webhook (`payments-api`)
Thin ping. Fired when a `POST /payments` transaction changes state.
```json
{ "id": "cfd8760c-9eae-47dc-8a83-ec643bb39034", "origin": "payments-api", "event_type": "INSERT" }
```
→ Then `GET https://api.payclip.com/payments/{id}` for the result. See [checkout-transparente.md](checkout-transparente.md).

## 2. Checkout-links v2 webhook (`checkout-api`)
Thin ping for payment links created with **v2** (`api.payclip.com/v2`).
```json
{ "id": "1960c5eb-d9ed-4a55-8d65-a377b5", "origin": "checkout-api", "event_type": "INSERT" }
```
→ Then `GET /v2/checkout/{payment_request_id}`.

## 3. PinPad webhook (`pinpad-payments-api`)
Thin ping for the present-card PinPad API.
```json
{ "id": "pinpad-51bf57ad-a186-4ac4-8a88-22133s8829", "origin": "pinpad-payments-api", "event_type": "PINPAD_INTENT_STATUS_CHANGED" }
```
→ Then `GET https://api.payclip.io/f2f/pinpad/v1/payment?pinpadRequestId={id}` — ⚠️ query param, camelCase (a path segment returns `404 PAYMENT_NOT_FOUND`). See [pinpad-api.md](pinpad-api.md).

## 4. Checkout-links v1 webhook — RICH payload
Payment links created with **v1** (`api-gw.payclip.com`) get the full object directly (no follow-up GET needed):
```json
{
  "id": "bc631b13-bda7-4473-9181-bc43e04dfa28",
  "api_version": "1.0",
  "payment_request_id": "e1961597-eccd-4bf5-94f3-c343d529caaa",
  "transaction_id": "d9fc7f11-bcf4-44ea-af49-dbb946911fa8",
  "resource": "CHECKOUT",
  "resource_status": "CREATED",
  "detail_type": "Payment Request Created",
  "attempts": 1,
  "sent_date": "2023-02-22T20:28:27Z",
  "created_at": "2023-02-22T20:28:25Z",
  "completed_at": null, "expires_at": "2023-02-25T20:28:25Z",
  "cancelled_at": null, "expired_at": null, "declined_at": null, "payment_date": null,
  "me_reference_id": "TDP03",
  "receipt_no": null,
  "payment_type": null, "barcode": null, "customer_email": null
}
```
`resource_status`: **CREATED · PENDING · COMPLETED · CANCELLED · EXPIRED · DECLINED**. On `COMPLETED`, `receipt_no` is populated.

## 5. Postback webhook (Punto de Venta / present-card via the Clip app)
Configured in the dashboard's **Postback Webhook** section. Used to reconcile present-card sales (the kind a Clip terminal rings up through the normal app). Key fields:
- `status_description`: **COMPLETED · CANCELLED · DECLINED**
- `receipt_no`
- `payment_request_code` (the POS-side reconciliation key, analogous to Checkout's `payment_request_id`)

Save the `receipt_no` from the notification whose `status_description` is `COMPLETED`.

## Reconciliation keys
The universal join key is **`receipt_no`** — it shows up in the confirmation email, dashboard, downloadable reports, the app (`eVoucher #`), and every webhook + the [Transactions](transactions-api.md) / [Deposits](deposits-api.md) APIs. Per product you also correlate with:

| Created with | Correlate the webhook by | + the universal |
|---|---|---|
| Checkout API (link, card-not-present) | `payment_request_id` | `receipt_no` |
| Punto de Venta / Postback (present card) | `payment_request_code` | `receipt_no` |

## Handling notes
- The thin pings carry **no signature** — treat the `id` as a lookup key and fetch the authoritative state via the API; don't trust the ping body alone for money decisions.
- Respond `2xx` quickly; Clip retries (`attempts` increments).
