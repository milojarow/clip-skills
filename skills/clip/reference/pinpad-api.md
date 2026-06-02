# PinPad API — backend-triggered present-card charges

Your backend creates a payment intent; a registered Clip reader wakes up, runs the card, and the result comes back via webhook. Good for unattended/kiosk flows, split payments, custom tips.

- **Base URL:** `https://api.payclip.io/f2f/pinpad/v1`
- **Auth header:** `Authorization: Basic <token>` (see [authentication.md](authentication.md))

## ⚠️ Reader compatibility — read this first

The REST PinPad API works **only** with these readers: **Clip Total 3, Clip Ultra, Clip PinPad, Clip Stand 2**.

It does **NOT** drive the **Clip Pro 2** or **Total 2**. Those are Android-OS readers whose present-card integration is the **on-device SDK Terminal** (a native Android app installed on the reader), not a backend REST call. So "trigger a charge on my Pro 2 from a server" is not possible via this API — use the Clip app on the device, the SDK Terminal, or charge card-not-present via [Checkout links](checkout-links.md). (The account's reporting/refunds still cover Pro 2 sales — see [transactions-api.md](transactions-api.md).)

**Setup (compatible readers):** the **Clip PinPad APK** must be installed on the reader — email `sdk@payclip.com` with the reader's serial number. Identity verification (KYC) required. Reader needs stable WiFi ≥10 MB/s.

## Create a payment intent

`POST /payment`

| Field | Req | Type | Notes |
|---|---|---|---|
| `amount` | yes | number | charge amount |
| `reference` | yes | string | your external id |
| `serial_number_pos` | yes | string | serial number of the target reader |
| `tip_amount` | no | number | |
| `webhook_url` | no | string | result notifications; defaults to the dashboard-configured URL |
| `preferences` | no | object | terminal UI toggles (below) |

`preferences` (all boolean unless noted): `is_auto_return_enabled`, `is_tip_enabled`, `is_msi_enabled`, `is_mci_enabled`, `is_dcc_enabled`, `is_retry_enabled`, `is_share_enabled`, `is_auto_print_receipt_enabled`, `is_split_payment_enabled`, `redirect_package_name` (string — app to open after), `tip_options` (array, 1–3 integers 1–100).

```bash
curl --location 'https://api.payclip.io/f2f/pinpad/v1/payment' \
  --header "Authorization: Basic $CLIP_TOKEN" \
  --header 'Content-Type: application/json' \
  --data '{
    "amount": "200.50",
    "tip_amount": "10",
    "reference": "venta-000211",
    "serial_number_pos": "P8220724000042",
    "webhook_url": "https://mi-sitio.com/clip-pinpad-webhook",
    "preferences": { "is_tip_enabled": false, "is_msi_enabled": true, "is_auto_print_receipt_enabled": false, "tip_options": [10,18] }
  }'
```

Response (`200`):
```json
{ "pinpad_request_id": "pinpad-6a405173-c661-414a-9a8f-ecc77a9afe3f", "reference": "venta-000211", "amount": "200.50", "serial_number_pos": "P8220724000042" }
```

`400` (`PINPAD_TERMINAL_TIMEOUT_EXCEPTION`): can't reach the terminal — check the reader's internet or the `serial_number_pos`.

## Get a payment intent's status

`GET /payment?pinpadRequestId={id}` — ⚠️ **query param, camelCase `pinpadRequestId`** (not a path segment, not the snake_case form). Optional header `Pinpad-Include-Detail: true` for the full transaction breakdown.

```bash
curl --location 'https://api.payclip.io/f2f/pinpad/v1/payment?pinpadRequestId=pinpad-0d08e174-...' \
  --header "Authorization: Basic $CLIP_TOKEN" \
  --header 'Pinpad-Include-Detail: true'
```

Response (`200`): `{ pinpad_request_id, reference, amount, amount_paid, tip_amount, create_date, status, detail{ pages, results[ { transaction_id, type:"pos", entry_mode:"qps", amount, status:"approved", approved_at, currency, payment_method{ card{ bin, issuer, last_digits } }, device{ id, type, manufacturer } } ] } }`. Top-level `status`: **COMPLETED · PENDING · FAILED**. `404` → `{ "code":"PAYMENT_NOT_FOUND" }`.

## Cancel a payment intent

- By id: `DELETE /payment/{pinpad_request_id}` → `200 { pinpad_request_id, reference, amount, serial_number_pos }`. `400 PAYMENT_REQUEST_ISSUE` = already removed or already taken by the POS.
- By reader serial: `DELETE /payment/serial-number/{serial_number_id}` → same shape. `400 PAYMENT_PENDING` = the device has a payment in progress.

## Device status / health check

`GET /devices/status` → array of `{ merchant_id, serial_number, status, expires_at, created_at, updated_at, version }`. `status`: **active · inactive · expired · unknown**. A reader that doesn't report in for **20 s** flips to `expired`; `unknown` means the feature is off for the merchant. `[]` = no readers registered. Check this before creating an intent. A device-unavailable condition surfaces as `ERR10_04 STORING PAYMENT - DEVICE UNAVAILABLE` ("terminal offline, powered off, or the PinPad app is closed").

## Webhook → GET pattern
The PinPad webhook is a thin ping: `{ "id":"pinpad-…", "origin":"pinpad-payments-api", "event_type":"PINPAD_INTENT_STATUS_CHANGED" }`. On receipt, GET the intent (above) for the real result. See [webhooks.md](webhooks.md).
