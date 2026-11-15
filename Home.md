# Bitrequest: Accept crypto anywhere

Over a decade after the creation of Bitcoin there are still very few places accepting cryptocurrencies.  
Nobody accepts crypto, because nobody pays with crypto. Nobody pays with crypto, because nobody accepts crypto.  
This is known as the chicken and egg problem.

The few places that accept cryptocurrencies often don't offer a very user-friendly experience.  
Bitrequest's goal is to take the egg out of the equation, by making the process of accepting cryptocurrencies as easy and user-friendly as possible.

---

## 1. About

Bitrequest is an application for accepting cryptocurrencies.  
It is a **payment observer**, not a payment processor: payments go straight from the payer's wallet to yours, and the app only verifies on-chain that they arrived. Bitrequest is never in the money flow — nothing to custody, nothing to freeze, no one to ask permission.

The application generates payment requests which can be used as:

* Point of Sale  
* Shared with WhatsApp, SMS, email, etc.
* E-commerce checkouts

### Supported Cryptocurrencies

| Currency | Address Formats | Special Features |
|----------|-----------------|------------------|
| Bitcoin | Legacy (1...), SegWit (bc1q...) | xpub/zpub derivation |
| Lightning | BOLT11 invoices | LND, Core Lightning, LNbits, Spark, NWC, LNURL, Boltcard/NFC |
| Litecoin | Legacy (L...), SegWit (ltc1q...) | Ltub derivation |
| Ethereum | EIP-55 checksum (0x...) | ERC-20 tokens |
| Ethereum L2 | Same as ETH | Base, Arbitrum One, Polygon PoS, BSC |
| Monero | Standard & subaddresses | View key scanning, stealth addresses |
| Kaspa | kaspa:q... (40-bit bech32) | kpub derivation |
| Bitcoin Cash | CashAddr (bitcoincash:q...) | — |
| Dogecoin | Legacy (D...) | dgub derivation |
| Dash | Legacy (X...) | InstantSend support |
| Nano | nano_... | Instant, feeless |
| Nimiq | NQ... | Browser-native |

Bitrequest was built as a non-profit project by [XpressZo](https://www.xpresszo.com/) with the goal of wider crypto adoption.  
[Donations](https://www.bitrequest.io/?donate) are welcome.  

### Goals
* Wider crypto adoption
* Improving and maintaining Bitrequest  

---

## 2. Payment Requests

Payment requests (bitrequests) consist of:

* Cryptocurrency address input
* Amount input (in fiat or crypto)
* URI (Uniform Resource Identifier)
* QR-code (encoded URI)

Amounts in fiat are converted to the equivalent in crypto in real-time.  
The QR-code is an encoded URI consisting of app-protocol, address, and amount and can be scanned by most crypto wallet apps. Opening the URI or scanning the QR-code with a crypto wallet will autofill the wallet's send dialog with the corresponding address and amount (if supported).

### Supported URI Schemes

| Currency | URI Scheme | Example |
|----------|------------|---------|
| Bitcoin | `bitcoin:` | `bitcoin:bc1q...?amount=0.001` |
| Lightning | `lightning:` | `lightning:lnbc...` |
| Ethereum | `ethereum:` | `ethereum:0x...?value=1e18` |
| Monero | `monero:` | `monero:4...?tx_amount=0.1` |
| Kaspa | `kaspa:` | `kaspa:qp...?amount=100` |
| Litecoin | `litecoin:` | `litecoin:ltc1q...?amount=0.5` |

Supports Lightning invoices (BOLT11/LNURL) and NFC/Boltcard taps.

ERC-20 requests on Ethereum and the L2s use the token's actual decimals for that chain (for example USDT is 6 on Ethereum, Arbitrum, Base and Polygon but 18 on BSC), looked up before the QR is shown.

---

## 3. Request Feedback (Notifications)

When the QR-code is visible, a WebSocket connection is opened in the background that listens for incoming transactions on the request address. When incoming transactions are detected, the request status changes to 'paid' or 'pending', depending on the number of selected confirmations.

This is the payment-observer machinery at work: Bitrequest watches the settlement layer and reports what it sees — it never touches the transaction itself.

### Monitoring Methods

| Method | Used For | Providers |
|--------|----------|-----------|
| WebSocket | Real-time notifications | BlockCypher, mempool.space, Alchemy (Ethereum and L2), Nano nodes |
| Polling | Fallback monitoring, and primary method for Kaspa and Nimiq | Various block explorers |
| Node RPC | Direct scanning | Electrum, personal nodes |
| View key scanning | Monero privacy | Remote nodes, LWS |

Supports zero-conf and InstantSend for instant feedback on small payments.

---

## 4. Sharing Requests

Each request has a unique URL which can be shared with WhatsApp, SMS, email, etc.  
Bitrequest has a built-in share function which opens your device's share dialog and automatically shortens the URL (optional).

Requests include metadata:
* Title and description (BIP21)
* Fiat amount and currency
* Timestamp for rate locking

---

## 5. Crypto Addresses

Addresses can be added:

* **Manually** — With QR scanning support
* **BIP39 seed phrase** — 12 word mnemonics
* **Extended public keys** — xpub, zpub, Ltub, dgub, kpub

### HD Wallet Derivation Paths

| Currency | Path | Extended Key |
|----------|------|--------------|
| Bitcoin SegWit | m/84'/0'/0'/0/ | zpub |
| Bitcoin Legacy | m/44'/0'/0'/0/ | xpub |
| Litecoin SegWit | m/84'/2'/0'/0/ | zpub |
| Litecoin Legacy | m/44'/2'/0'/0/ | Ltub |
| Ethereum | m/44'/60'/0'/0/ | xpub |
| Kaspa | m/44'/111111'/0'/0/ | kpub |
| Dogecoin | m/44'/3'/0'/0/ | dgub |
| Dash | m/44'/5'/0'/0/ | xpub |
| Bitcoin Cash | m/44'/145'/0'/0/ | xpub |

Multiple addresses can be added per cryptocurrency.  
Priority can be set by dragging addresses or selecting randomly for enhanced privacy.

### Special Address Features

* **Monero** — View keys for scanning incoming transactions without spend capability
* **Lightning** — LND / Core Lightning / LNbits / Spark / NWC node connections with invoice generation
* **Kaspa** — Native kpub support with 40-bit bech32 checksum addresses

---

## 6. Request Overview and Status

Bitrequest saves all shared and received requests and monitors their status by scanning the blockchain.

Features include:
* Transaction history with confirmations
* Receipts (PDF/shareable)
* Archive/unarchive functionality
* Filtering by address, status, or date range
* CSV export for accounting

---

## 7. Settings

### 7.1 Account Name
Set your name or company name. Recipients will see this name on their request.

### 7.2 Contact Form
When Bitrequest is integrated in a webshop, this form can be used to provide billing/shipping information.

### 7.3 Local Fiat Currency
Set your country's local currency or one of 170+ world currencies.

### 7.3b Language
Choose from English, Dutch, French, Spanish, German, Chinese, Hindi and Japanese. New translations are welcome; see `docs/translate_prompt.md` in the repo.

### 7.4 Cryptocurrency Price API
Choose where Bitrequest gets its crypto exchange rates from:

* [CoinMarketCap](https://coinmarketcap.com) (default)
* [CoinPaprika](https://coinpaprika.com)
* [CoinGecko](https://www.coingecko.com)

Automatic fallback between providers if one fails.

### 7.5 Fiat Price API
Choose where Bitrequest gets its fiat exchange rates from:

* [Fixer](https://fixer.io) (default)
* [CoinGecko](https://www.coingecko.com)
* [ExchangeRatesAPI](https://exchangeratesapi.io)
* [Currencylayer](https://currencylayer.com)

### 7.6 URL Shortener
When sharing a request, URLs can be shortened:

* [Bitly](https://bitly.com)
* Bitrequest's built-in URL shortener
* Or disable URL shortening

See Bitrequest's [Privacy Policy](https://github.com/bitrequest/bitrequest.github.io/wiki/Privacy-Disclaimer#url-shorteners).

### 7.7 Backup
Bitrequest saves all data on your device. Clearing device storage will lose all data.

Backups are always encrypted (with your seed phrase if you have one, otherwise with a key derived from your PIN). The seed phrase itself is never included in a backup.

Backup options:
* **JSON file download** — Manual backup
* **Google Drive sync** — Automatic backup on every change

If you have enabled biometric seed encryption (see 7.9), backups are encrypted with your seed phrase, so they can only be created while the seed is unlocked. Drive sync waits for your next biometric unlock instead of falling back to a weaker lock.

See Bitrequest's [Privacy Policy](https://github.com/bitrequest/bitrequest.github.io/wiki/Privacy-Disclaimer#backups-with-google-drive).

### 7.8 Restore from Backup
Restore data from a previous backup or import from a different device. Device-local settings (the encrypted seed, PIN and lock state) are never overwritten by an imported file.

### 7.9 Security

| Mode | Access Level |
|------|--------------|
| Admin | Full access with PIN |
| Cashier | View-only, create requests only |

PIN protection prevents unauthorized address changes or viewing sensitive request details.

**Seed phrase encryption**

By default your seed phrase is encrypted on your device with a key derived from your PIN. This keeps it out of plain sight, but it is not a substitute for a locked device or a hardware wallet.

On Android devices with fingerprint or face unlock (tested in Chrome and Brave), you can switch to **biometric encryption** under Settings → Biometrics, or accept the offer shown after you open your seed with the PIN. The seed is then encrypted with a secret held by a passkey on your device, so a copy of the app's browser storage alone can no longer decrypt it.

* The PIN stays as the app lock. It is always asked before showing your secret phrase, private keys, view keys or key derivations, followed by your fingerprint or face.
* After a biometric unlock the seed stays available for 5 minutes, or until the app goes to the background.
* Biometrics are never required for a PIN-only wallet; declining the offer keeps everything as it was, and you can switch back at any time in Settings → Biometrics.
* **Your written seed phrase is the only recovery.** If the passkey is lost or deleted (new phone, cleared browser data, removed from your password manager), choose "Passkey lost? Use your secret phrase" and re-enter your phrase. Keep it written down.
* Desktop and iOS keep the PIN encryption for now.

### 7.10 API Keys
Enter your own API keys for dedicated quotas. By default, Bitrequest's shared API keys are used, which may reach limits under heavy usage.

### 7.11 Team Invite
Set up a team member's device (a cashier, a second till, a colleague) in one step, without sharing your seed phrase or any way to spend your funds.

An invite installs Bitrequest on the team member's device with:
* Your selected receiving addresses
* If you use a seed phrase: extended public keys (xpub, zpub, etc.) derived from it, so the device can generate fresh receiving addresses on its own
* Your settings, with security mode set to **Cashier** (create requests only, no changes to addresses or settings)

It never contains your seed phrase, your PIN, or your request history. Team members can receive payments to your addresses, but cannot access funds or change anything.

**Sending an invite**
1. Open Settings → Team invite (requires your PIN; if you use a seed phrase it must be verified first).
2. Share the invite link (WhatsApp, SMS, email, etc.) or show the QR code for the team member to scan.
3. The team member opens the link or scans the QR code and taps **Install**.

The invite is stored encrypted on the payment proxy and deleted after one week. The install dialog shows how long the invitation is still valid. Anyone holding the link can install the invite, so treat it like the file itself and send it only to the person it is for.

**Updating a team member**
Send a new invite from the same account. The team member's device recognizes it and offers **Update** instead of **Install**, replacing the old public keys with your latest ones.

**Good to know**
* An invite can't be installed on the device that created it.
* If a device already has a team installed from a different account, Bitrequest shows a warning before replacing its keys. The account name in an invite is chosen by the sender and can't be verified, so only install invites you expect.
* Device-local settings on the receiving device, such as an existing PIN-encrypted seed, are never overwritten by an invite.

---

## 8. Technical Details

Bitrequest is a Progressive Web Application (PWA).  
~92% of the code runs client-side in the browser.  
Programming language: JavaScript (vanilla JS, minimal jQuery).  
The source code is 100% open-source: [GitHub](https://github.com/bitrequest/bitrequest.github.io).

### 8.1 Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     Client (Browser/PWA)                       │
├──────────────────────────────────────────────────────────────┤
│  UI Layer          │  Crypto Layer      │  Data Layer         │
│  - Request forms   │  - BIP39/BIP32     │  - localStorage     │
│  - QR generation   │  - Address gen     │  - sessionStorage   │
│  - Status display  │  - Tx scanning     │  - Google Drive     │
└────────┬───────────┴─────────┬──────────┴──────────┬──────────┘
         │                     │                     │
         ▼                     ▼                     ▼
┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐
│   API Proxy     │  │  Block Explorers │  │ Personal     │
│ app.bitrequest  │  │  WebSocket APIs  │  │ Nodes        │
└─────────────────┘  └─────────────────┘  └──────────────┘
```

### 8.2 Pure JavaScript Crypto Implementations

Bitrequest implements complex cryptographic protocols in pure JavaScript to maintain a minimal footprint (~919KB zipped total):

| Implementation | Description | Replaces |
|----------------|-------------|----------|
| **BIP39/BIP32** | HD wallet derivation, mnemonic handling | bitcoinjs-lib (~200KB) |
| **secp256k1** | Elliptic curve operations, key derivation | elliptic.js (~100KB) |
| **Monero Crypto** | Ed25519, view key scanning, stealth addresses | monero-javascript (~7MB) |
| **Kaspa Bech32** | 40-bit checksum variant, kpub encoding | kaspa-wasm (~7MB) |
| **Keccak256** | Ethereum address derivation | js-sha3 (~15KB) |
| **CashAddr** | Bitcoin Cash address encoding | — |

### 8.3 Standalone Libraries

These implementations are available as standalone libraries for other projects:

| Library | Description | Link |
|---------|-------------|------|
| **bip39-utils-js** | BIP39/BIP32 HD wallet utilities | [GitHub](https://github.com/bitrequest/bip39-utils-js) |
| **crypto-utils-js** | Low-level crypto (secp256k1, hashing, encoding, AES, passkey envelope encryption) | [GitHub](https://github.com/bitrequest/crypto-utils-js) |
| **xmr-utils-js** | Monero cryptographic utilities | [GitHub](https://github.com/bitrequest/xmr-utils-js) |

### 8.4 API Proxy

A small PHP proxy handles caching and API calls: [proxy source](https://github.com/bitrequest/bitrequest.github.io/tree/master/proxy).

API calls are proxied through [app.bitrequest.io](https://app.bitrequest.io) by default, enabling out-of-the-box usage without personal API keys.

**For self-hosting:**
1. Configure host in [global_queries.js](https://github.com/bitrequest/bitrequest.github.io/blob/master/assets/js/lib/global_queries.js)
2. Provide your own API keys in [config.php](https://github.com/bitrequest/bitrequest.github.io/blob/master/proxy/config.php)

Proxy features:
* Multi-API fallbacks
* TOR support
* Response caching to reduce rate limits

### 8.5 API Keys

All API keys in the GitHub repository are left blank to prevent misuse. Users can:
* Use Bitrequest's shared keys (default, may hit rate limits)
* Enter personal keys in [app settings](https://bitrequest.github.io/?p=settings&cl=apikeys)

---

## 9. Node Connections

Connect to remote or local nodes for direct transaction scanning and enhanced privacy.

### Supported Node Types

| Currency | Node Type | Protocol |
|----------|-----------|----------|
| Bitcoin/Litecoin | Electrum | TCP/SSL |
| Ethereum | JSON-RPC | HTTP/WebSocket |
| Ethereum L2 | JSON-RPC | HTTP/WebSocket |
| Monero | Remote Node / LWS | HTTP |
| Lightning | LND | REST API |
| Lightning | LNbits | REST API |
| Lightning | Core Lightning | REST API (CLNRest) |
| Lightning | Spark | Identity key (no host required) |
| Lightning | NWC | Connection URI (no host required) |

### Lightning Configuration

| Feature | LND | LNbits | Core Lightning | Spark | NWC |
|---------|-----|--------|----------------|-------|-----|
| Invoice generation | ✓ | ✓ | ✓ | ✓ | ✓ |
| Payment monitoring | ✓ | ✓ | ✓ | ✓ | ✓ |
| LNURL support | ✓ | ✓ | ✓ | ✓ | ✓ |
| Boltcard/NFC | ✓ | ✓ | — | — | — |

### Ethereum RPC Providers

* [Infura](https://infura.io)
* [Alchemy](https://alchemy.com) — Includes enhanced APIs for L2 networks
* Custom RPC endpoints

---

## 10. Coin Settings

### 10.1 Confirmations

For Proof-of-Work coins, set minimum confirmations before status changes to 'paid':

| Risk Level | Confirmations | Use Case |
|------------|---------------|----------|
| High risk | 0 (zero-conf) | Coffee, small items |
| Medium | 1-2 | Standard purchases |
| Low risk | 3-6 | Large payments |

Dash InstantSend and Nano provide instant finality without confirmation wait.

### 10.2 Monero View Keys

Monero requires a private view key to scan for incoming transactions while maintaining sender privacy. Bitrequest scans:
* Standard addresses
* Subaddresses
* With view tag optimization for faster scanning

### 10.3 Kaspa Configuration

Kaspa uses a unique address format:
* **Derivation path:** m/44'/111111'/0'/0/
* **Extended keys:** kpub (0x038f332e) / kprv (0x038f2ef4)
* **Address format:** kaspa:q... (67 characters for Schnorr/P2SH, 69 for ECDSA)
* **Checksum:** 8-character (40-bit) vs Bitcoin's 6-character

Compatible with KasWare and Kaspium wallets.

---

## 11. General Features

### 11.1 Historical Exchange Rates

When a request is sent in fiat currency, time passes between sending and payment. Due to crypto volatility, Bitrequest:

1. Records the exchange rate at request creation
2. Fetches the rate at payment time via CoinGecko/CoinPaprika historical APIs
3. Compares received amount against original fiat value
4. Displays any over/underpayment

Rates are cached client-side for efficiency.

### 11.2 Webshop Integration

Bitrequest can be used as a checkout for e-commerce websites.

* **Documentation:** [Webshop Integration Wiki](https://github.com/bitrequest/bitrequest.github.io/wiki/Webshop-integration)
* **Demo:** [bitrequest.io/brewery](https://www.bitrequest.io/brewery/)

Features:
* Multi-chain support
* Lightning payments
* Real-time status callbacks
* Customizable UI

---

## 12. Native Apps (iOS and Android)

Bitrequest is available on:
* **iOS:** [App Store](https://apps.apple.com/app/id1484815377)
* **Android:** [Google Play](https://play.google.com/store/apps/details?id=io.bitrequest.app)

These native apps are wrappers for the PWA [bitrequest.github.io](https://bitrequest.github.io), providing:
* Consistent experience across browsers
* Native sharing
* App store discoverability

Biometric seed encryption (7.9) is available on Android only for now.

---

## 13. Test Suites

Interactive test suites for verifying crypto implementations:

* **[BIP39 Utils Tests](https://bitrequest.github.io/unit_tests/bip39_utils.html)** — HD wallet derivation, xpub/kpub generation
* **[Crypto Utils Tests](https://bitrequest.github.io/unit_tests/crypto_utils.html)** — Address generation, hashing, encoding, passkey envelope encryption
* **[XMR Utils Tests](https://bitrequest.github.io/unit_tests/xmr_utils.html)** — Address generation, Monero related cryptography

---

## 14. Privacy / Disclaimer

[Privacy / Disclaimer](https://github.com/bitrequest/bitrequest.github.io/wiki/Privacy/)

---

## 15. Terms and Conditions

[Terms and Conditions](https://github.com/bitrequest/bitrequest.github.io/wiki/Terms-and-conditions/)
