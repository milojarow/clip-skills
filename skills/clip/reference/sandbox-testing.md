# Sandbox / testing

## What has a sandbox — and what doesn't

The sandbox covers **only Transparent Checkout** — the `POST /card_tokens` → `POST /payments` flow (and the JS SDK that wraps tokenization). **PinPad, Transactions, Deposits, Refunds and Checkout links have no test environment** — they're exercised directly in production.

## How the environment is selected

There is **no separate base URL**. Create a **test credential** in the Panel de Desarrollador; its API key is prefixed **`test_`** (e.g. `test_a1b2c3d4-0000-0000-0000-000000000000`). The API detects that prefix and routes the call to sandbox automatically. A production credential (no prefix) hits production. You can hold up to **6 test + 6 production** credentials, each its own key/secret pair.

Same code, same endpoints (`api-secure.payclip.com/card_tokens`, `api.payclip.com/payments`) — only the credential changes between sandbox and production.

## Test cards

Use these only with `POST /card_tokens` (sandbox). Copy the PAN exactly; **CVV** can be any number you invent (4 digits for Amex), and **expiry** any date after today.

| PAN | Issuer / country | Type | Result |
|---|---|---|---|
| `377770358335399` | AEB Mexico (MX) | Amex Debit | **Paid** ✅ |
| `377770541774520` | AEB Mexico (MX) | Amex Debit | Rejected — not sufficient funds |
| `377770520127013` | AEB Mexico (MX) | Amex Debit | Rejected — do not honor |
| `377770887509613` | AEB Mexico (MX) | Amex Debit | Rejected — restricted card |
| `377770935123896` | AEB Mexico (MX) | Amex Debit | Rejected — exceeds withdrawal limit |
| `349028833584288` | American Express (US) | Amex Debit | **Paid** ✅ |
| `349028153670097` | American Express (US) | Amex Debit | Rejected — not sufficient funds |
| `379907880667372` | AMEXBANK (MX) | Amex Credit | **Paid** ✅ |
| `379907148479842` | AMEXBANK (MX) | Amex Credit | Rejected — not sufficient funds |

The live **Pruebas / Sandbox** page lists the full set (more issuers and the matching rejection reasons). International (US) test cards require **identity verification (KYC)** on the account.

## Verified end-to-end flow (sandbox)

```bash
TOKEN=$(printf '%s' "$CLIP_TEST_API_KEY:$CLIP_TEST_SECRET" | base64 -w0)

# 1) tokenize a "Paid" test card
CARD=$(curl -sS https://api-secure.payclip.com/card_tokens \
  -H "Authorization: Basic $TOKEN" -H 'Content-Type: application/json' \
  -d '{"cardholder_name":"Juan Perez","card_number":"377770358335399","card_exp_month":"12","card_exp_year":"30","cvv":"1234"}')
ID=$(printf '%s' "$CARD" | python3 -c "import sys,json;print(json.load(sys.stdin)['id'])")

# 2) charge it -> status "approved", status_detail.code "AP-PAI01", a receipt_no is returned
curl -sS https://api.payclip.com/payments \
  -H "Authorization: Basic $TOKEN" -H 'Content-Type: application/json' \
  -d "{\"amount\":15.50,\"currency\":\"MXN\",\"description\":\"sandbox test\",\"payment_method\":{\"token\":\"$ID\"},\"customer\":{\"email\":\"test@example.com\",\"phone\":\"5555555555\"}}"
```

A "Rejected" test card returns a declined `status` with the matching `status_detail`. Card tokens expire in 15 minutes — re-tokenize if the charge step is delayed.

## Going to production

Swap the `test_…` credential for a production one (same code). Store the production key/secret in your secrets layer — **never in this repo or any committed file**.
