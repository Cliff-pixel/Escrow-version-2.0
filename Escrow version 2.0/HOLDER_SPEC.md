# Holder Spec (v2)

A **holder** is an external, regulated party that keeps the money while a deal runs. The app never touches money. It only trusts **signed receipts** from holders whose public keys are pinned in the code.

This is why fake escrow sites don't work here: a fake escrow can show any screenshot it likes, but it cannot sign a receipt that verifies against a pinned key.

## 1. Who can be a holder (Kenya)

Holding other people's money is regulated. Your project should **not** be the one holding it unless you are licensed. Facts checked on 2026-11-28:

- Payment service providers need CBK authorization under the National Payment System Act 2011. A **draft National Payment System Bill 2026** (announced 22 Sep 2026, comments closed 9 Oct 2026, *not yet law*) would replace it, require a CBK licence for payment services, and require wallet/e-money providers to keep client balances in **ring-fenced trust accounts at licensed banks**. ([Kenyans.co.ke summary](https://www.kenyans.co.ke/news/127253-cbk-proposes-new-rules-payment-providers-fintechs-and-digital-wallets), [CBK draft](https://www.centralbank.go.ke/wp-content/uploads/2026/09/National-Payment-System-Bill-2026.pdf))
- IntaSend offers wallets/sub-accounts that hold and settle funds per customer, but its page does **not** describe conditional release, and white-label access is limited to CBK-licensed entities. ([IntaSend](https://intasend.com/wallet-as-a-service/)) Paystack is also live in Kenya ([Paystack](https://paystack.com/blog/news-updates/kenya)); ask each provider whether they support holding and conditional settlement.

I am not a lawyer. Before taking any real money, get written advice from a Kenyan fintech lawyer. Three realistic routes:

| Route | What it means | Effort |
|---|---|---|
| **A. Licensed partner holds, you only instruct** | A CBK-licensed PSP or bank keeps the funds in a trust/sub-account. Your service signs receipts and sends release/refund *instructions* under the rules below. Confirm with the lawyer that instructing is not itself a licensable activity for you. | Medium |
| **B. Partner is the holder** | The licensed partner runs the holder service itself and signs the receipts with its own key. You only pin their public key. | Lowest for you |
| **C. Get licensed yourself** | Apply to CBK as a payment service provider. | Long |

## 2. Receipt format

A receipt is JSON: `{ "body": {...}, "sig": "<base64url>" }`.

```json
{
  "body": {
    "v": 2,
    "kind": "locked",            // "locked" | "released" | "refunded"
    "deal": "<64-hex deal hash>",
    "amount": 1500,              // must equal the deal price exactly
    "currency": "KES",           // must equal the deal currency exactly
    "holder": "acme",            // the holder id both parties signed into the deal
    "ref": "MPESA-QGH12ABC",     // holder's own payment/payout reference
    "ts": "2026-11-28T09:30:00.000Z"
  },
  "sig": "..."
}
```

- Signature: **ECDSA P-256, SHA-256**, over the UTF-8 string `"DEALSEAL|v2|receipt|" + canon(body)`, signature encoded base64url (IEEE P1363 raw r||s, as WebCrypto produces).
- `canon` = JSON with object keys sorted recursively, no whitespace (`canon` in the source, `30-protocol.js` and `00-helpers.js`).
- To hand a receipt to a user, give them a **receipt code**: `"z." + base64url(deflate-raw(JSON))`, or plain JSON. The app accepts both.

The app rejects a receipt unless: the signature verifies against the pinned key; `deal` matches; `holder` equals the holder in the signed deal; amount and currency match; there is a `locked` receipt before any `released`/`refunded`; and there is at most one payout receipt.

## 3. Registering a holder

Add to `REAL_HOLDERS` in `src/10-data.js`, then `node build.js`:

```js
{id:'acme', name:'Acme Escrow Ltd (CBK-licensed)', pub:{kty:'EC',crv:'P-256',x:'…',y:'…'}, url:'https://pay.acme.example'}
```

The `id` is part of every deal the parties sign, so it cannot be swapped later. Rotating a key means registering a new id.

## 4. Holder behaviour

**Lock.** The buyer pays the holder, quoting the deal ID (`AM-XXXX-XXXX-XXXX`, from the first 12 hex chars of the deal hash). The holder checks the payment **in its own books**, then issues a `locked` receipt.

**Decisions.** The holder receives the deal package (the `.dealseal` file / link), verifies it with the same code as the app, and applies these rules **using its own clock** (never the timestamps in the events, which are device-reported):

| Situation (checked in this order) | Action |
|---|---|
| Both parties recorded cancel | **refund** |
| Open dispute (`issue` or `mismatch` not resolved) | **wait** (human mediator decides) |
| Buyer recorded `confirm_ok` | **release** |
| Sealed delivery, key released, review window passed with no objection | **release** |
| Manual delivery, review window passed with no objection | **release** |
| Buyer approved the preview but no key within 24 h | **refund** |
| Sealed delivery, no approval and no key within review window + 24 h | **refund** |
| No delivery by deadline + 24 h (or 14 days after lock if no deadline) | **refund** |
| otherwise | **wait** |

The reference implementation is `holderDecision()` in `src/30-protocol.js`. Port it exactly and test it against `tests/protocol.test.js` scenarios (ghost seller, ghost buyer, mismatch, cancel).

**Window start.** The review window starts when the holder **first receives** the event, not the event's own timestamp, otherwise a party could backdate. Hence the app should upload packages to the holder promptly (see §6).

**Release / refund.** Move the money, then return a `released` or `refunded` receipt. Pay out to the seller's payout account recorded **by the holder** at onboarding (not a number typed into the chat).

## 5. Minimum security requirements for any holder

1. Private key in an HSM or managed KMS; never in the web server's disk.
2. Verify the whole package (signatures, hash chain, key commitments) before acting. Reject anything where `verifyPkg` fails.
3. Idempotent endpoints: one `locked` and at most one payout receipt per deal.
4. Payout destination fixed at onboarding, with a cool-off when it changes.
5. Rate limits, audit log of every decision and the package version it used.
6. Human dispute desk. The holder never decides "disputed" cases by code alone.
7. Publish the holder's **public key and rules** so users and auditors can check them.

## 6. Suggested API (so the app can later talk to it)

The current app is offline by design (CSP `connect-src 'none'`) and uses **paste-a-code** exchange. To add live calls, add the holder's origin to `connect-src` in `build.js` and rebuild.

| Endpoint | Purpose |
|---|---|
| `POST /v1/holds` `{package}` | Create a hold for a signed deal; returns payment instructions + deal ID |
| `POST /v1/webhooks/payment` | Provider callback (M-Pesa, bank, card); on success issue `locked` receipt |
| `POST /v1/holds/:deal/events` `{package}` | Submit the latest package; holder re-evaluates rules |
| `POST /v1/holds/:deal/payout` | Apply the decision; return `released`/`refunded` receipt |
| `GET /v1/key` | Public key (JWK) and rule version |

## 7. Practice holder

`practice` is built into the app so people can try the flow. Its private key is **in the page source on purpose**, so anyone can forge its receipts. Every screen marks practice deals in red. Never trust a practice receipt as real money.
