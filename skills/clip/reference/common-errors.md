# Common errors & status codes

## The #1 cause of 401: wrong auth header

`401 { "error_code":"011", "message":"Authorization error", "detail":"The authorization token is incorrect" }` is *usually not* a bad token — it's the **wrong header for that API**. Deposits and Checkout-v1 want `x-api-key: <b64>`; everything else wants `Authorization: Basic <b64>`. Same Base64 value, different header. See [authentication.md](authentication.md).

## Payment `status_detail.code` (Transparent Checkout / PinPad transactions)

| code | status | meaning |
|---|---|---|
| `AP-PAI01` | approved | paid ✅ |
| `AU-CAP01` | authorized | pending capture (`capture_method: manual`) |
| `PE-3DS01` | pending | waiting 3DS authentication |
| `PE-BAT01` | pending | waiting bank transfer (SPEI) |
| `CA-MER01` | cancelled | cancelled by merchant |

## Card Token errors (`POST /card_tokens`)
| code | meaning |
|---|---|
| `CL1103` | card is expired |
| `CL2200` | invalid card data |
| `CL2201` | invalid card for token |
| `AI1300` | BIN not found |
| `CL2290` | decoder error |

## Payment errors (`POST /payments`)
| code | meaning |
|---|---|
| `CL1307` | card token not found |
| `CL1607` | card token expired (>15 min or already used) |
| `CL1310` | installment not found / invalid |
| `CL1136` | transaction amount limit reached |
| `CL2221` | invalid cardholder verification method |
| `CL2200` | input validation |

## Refund errors
| code / status | meaning |
|---|---|
| `409` `AI1801` | refund amount greater than the original |
| `404` `AI4040` | refund id does not exist |
| `404` | payment not eligible (not Approved) |

## Transactions / Payments lookup
- `BR1301` `Not found` — `payment not found` (bad id/receipt).
- Transactions list `400` `payclip.bad.request` — range > **30 days** or dates older than **1 year**.
- Deposits list `400` — range > **90 days**.

## Checkout links
| code | meaning |
|---|---|
| `001`–`005` | bad request (empty body, format, content, link creation, payment method) |
| `011` | auth error (bad token / wrong header) |
| `403` | request blocked — **site hosted outside MX/US**, contact Customer Happiness |
| `412` (`031`) | rate limit reached |
| `021` | page not found |

## PinPad
| code | meaning |
|---|---|
| `PINPAD_TERMINAL_TIMEOUT_EXCEPTION` (400) | can't reach the reader — check its internet or `serial_number_pos` |
| `PAYMENT_NOT_FOUND` (404) | bad `pinpadRequestId` (remember: query param, camelCase) |
| `PAYMENT_REQUEST_ISSUE` (400) | intent already removed or already taken by the POS |
| `PAYMENT_PENDING` (400) | the device has a payment in progress (cancel-by-serial) |
| `ERR10_04` | device unavailable — terminal offline, powered off, or PinPad app closed |

## HTTP status quick read
`400` bad input · `401` bad token / **wrong header** · `403` forbidden (or geo-blocked site) · `404` not found / not eligible · `409` conflict (refund rules) · `412` rate limit · `500` internal.
