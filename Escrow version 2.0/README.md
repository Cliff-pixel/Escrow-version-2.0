# Amana

*Hakuna kukimbia: nobody runs.* A trust layer for people who do small jobs and trades online with strangers (design, editing, writing, files, accounts) on WhatsApp, Telegram, Instagram and Discord.

**One static file. No server, no database, no tracking, no network requests.**

## The idea in 60 seconds

Ghosting works because scammers lose nothing by vanishing: they delete the chat, change username, and start again. Amana removes each of those escape routes.

| Scam | What stops it |
|---|---|
| **Client takes the work and disappears** (the most common gig scam) | **Lock & Key**: the finished file is encrypted on the seller's device. The client gets a watermarked preview and a locked file. The key is released only after payment is secured. A ghost gets nothing. |
| **Seller takes the deposit and disappears** | **Held** mode: money waits with an external regulated holder and only moves under rules both signed in advance (deadline refund, review-window payout, dispute hold). |
| **"Send a screenshot" / fake escrow site** | Only receipts **signed by a pinned holder key** count. A fake escrow cannot produce one. |
| **Delete chat + change username** | Identity is a **cryptographic key**, not a username. Reputation, warnings and "I've dealt with this key before" follow the key. |
| **Seller swaps the file after approval** | The seller commits to the SHA-256 of the file and the key **before** payment. The released key must match, or the ledger entry is rejected. |
| **Endless revisions** | Free revisions and a review window are in the signed terms. |

## Honest status

- **Works today:** Lock & Key, signed agreements, tamper-evident ledger, scam shield, key warnings, passports, practice mode with a practice partner ("Zawadi") who can behave or ghost.
- **Practice only until you connect a holder:** *Held* mode. The app verifies signed holder receipts, but no real holder is registered yet, so it runs on the **Practice Holder** (private key public on purpose). See `HOLDER_SPEC.md`.
- **Never does:** hold or move money itself.

## Deploy on GitHub Pages (free)

1. Create a repo and upload `index.html` (and optionally `_headers`).
2. **Settings > Pages**: deploy from branch `main`, folder `/ (root)`.
3. Custom domain: add it under Pages > Custom domain. Subdomain: `CNAME` to `<user>.github.io`. Apex: `A` records `185.199.108.153`, `.109.153`, `.110.153`, `.111.153`. Tick **Enforce HTTPS** (required for browser cryptography).
4. For stronger headers, put the domain behind Cloudflare Pages or Netlify, which read `_headers`.

## Rename it

`node build.js --brand Mizani` rebuilds everything under a new name. Candidates: **Amana** (Swahili/Arabic: something held in trust), **Mizani** (scales, fairness), **Boma** (protected enclosure), **Kiapo** (oath), **Imara** (firm, strong). Check the Kenya trademark register (KIPI) and domain availability before you commit; Amana in particular is also used by other businesses.

## Develop

```
src/            modules (data, crypto, sealing, protocol, state, views, actions, styles)
build.js        assembles src/ into index.html and recomputes the CSP hashes
tests/protocol.test.js   94 checks: flows, ghost scenarios, forgery, XSS (Node)
tests/e2e.js    29 checks in real Chromium with the CSP active (Playwright)
```

```
node build.js && node tests/protocol.test.js
python3 -m http.server 8123 & node tests/e2e.js ./shots
```

The page's CSP locks the script and style by SHA-256, so **always rebuild after editing** (`build.js` does it). No inline `style=""`, no inline handlers, no external scripts.

## Security model (short)

- Keys: ECDSA P-256 generated on the device; optional passphrase (PBKDF2 310k + AES-GCM).
- Locked delivery: AES-256-GCM, key committed by SHA-256, associated data binds file to deal.
- Ledger: every entry signed and hash-chained to the terms; role rules enforced in verification.
- Holder receipts: ECDSA verified against pinned keys; bound to deal, amount, currency and agreed holder id.
- CSP: `default-src 'none'`, `connect-src 'none'`, hash-locked script/style, anti-framing.

**Known limits:** a person can start over with a brand-new key (so the app tells you when a key is new and to keep the first deal small); previews can be defeated by AI inpainting if too large and sharp; timestamps are device-reported until a holder or timestamp service signs them; the practice holder is forgeable by design.

See `HOLDER_SPEC.md` for connecting a real holder and `PROMPTS.md` for the model prompt pack.
