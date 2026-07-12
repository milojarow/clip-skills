# Authentication — one token, two headers (the #1 gotcha)

Every Clip REST call is authenticated with **one Base64 token built from your API key + secret**. The trap: the **header name changes per API**. Same token value, different header — mixing them up returns `401`.

## Build the token

```
token = base64( "<API_KEY>:<SECRET_KEY>" )
```

```bash
# shell
TOKEN=$(printf '%s' "$CLIP_API_KEY:$CLIP_SECRET" | base64 -w0)
```
```javascript
// browser / Node
const token = btoa(`${api_key}:${api_secret}`);
```

The result is the `Basic` header value, e.g.:
```
Basic <base64 of "API_KEY:SECRET">
```

## Which header? (memorize this)

| Header | APIs that use it |
|---|---|
| `Authorization: Basic <token>` | Transactions, Refunds, **Transparent Checkout** (card_tokens, payments, payment_methods, installments), **Checkout links v2**, **PinPad** |
| `x-api-key: <token>` (no `Basic ` prefix) | **Deposits / Settlements**, **Checkout links v1** |

Rule of thumb: **everything is `Authorization: Basic` EXCEPT Deposits and Checkout-v1, which use `x-api-key`.** The value is the same Base64 string either way; `x-api-key` just omits the `Basic ` prefix.

> One outlier: a single 3DS example in Clip's docs shows `Authorization: Bearer <api-key>` for a `GET /payments/{id}`. `Basic` is the documented standard everywhere else — prefer it; only fall back to `Bearer` if a specific 3DS call rejects `Basic`.

## Get your API key + secret

1. **Panel de Clip → Panel de Desarrollador** (dashboard.clip.mx).
2. Credentials section → **Crear credencial** → name it → **Crear**.
3. Copy **both** the API key and the secret. ⚠️ **The secret is shown only once.** Lost secret → delete that credential and create a new one.

- Max **6 production + 6 test** credentials (apps). Each app has its own key/secret pair.
- KYC (identity verification) is required for card-present and international-card flows. See [sandbox-testing.md](sandbox-testing.md) and the live KYC page.

## Production vs sandbox — same URLs

There is **no separate sandbox base URL**. The API detects the environment from the credential: a **test credential** routes to sandbox automatically, a production credential hits production. Test credentials only work with **Transparent Checkout** — see [sandbox-testing.md](sandbox-testing.md).

## Base URLs (per API)

| API | Base URL |
|---|---|
| Transparent Checkout (payments, payment_methods, installments) | `https://api.payclip.com` |
| Refunds (account-wide, any reader's sale) | `https://api.payclip.com` |
| Card Token | `https://api-secure.payclip.com` |
| Checkout links **v2** | `https://api.payclip.com/v2` |
| Checkout links **v1**, Transactions, Deposits | `https://api-gw.payclip.com` |
| PinPad | `https://api.payclip.io/f2f/pinpad/v1` |

> Some endpoints also expect a versioned `Accept` header: `application/vnd.com.payclip.v1+json` or `…v2+json`. It's noted per endpoint in the area files.
