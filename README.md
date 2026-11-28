# KeyVault

**Your crypto shouldn't die with a lost piece of paper.**

KeyVault splits a crypto wallet's recovery phrase into cards for people you trust. Any few of them together can bring the phrase back. Fewer reveal nothing. It runs entirely in your browser: no account, no server, nothing sent or saved.

**Live demo:** `https://unncharted19.github.io/keyvault/` · *Prototype: use demo phrases only.*

---

## The problem

A self-custody wallet (MetaMask, Trust Wallet, Ledger) has no "forgot password". It shows you 12 or 24 words once: the **recovery phrase**. Whoever has those words owns the money.

- **Lose the phrase** (house move, fire, a forgotten diary) and the money is gone forever. An estimated ~20% of all Bitcoin is already lost this way (Chainalysis).
- **Die without sharing it** and your family usually doesn't even know the money exists.
- **Copy it to be safe** (screenshot, cloud, a friend) and you've created more ways for it to be stolen.

People are stuck choosing between *one copy you can lose* and *many copies that can leak*. Existing fixes are paid, need ID checks, are Bitcoin-only, or assume your heirs understand crypto.

## The idea

Split the phrase so that **any K of N trusted people** can rebuild it, and **K−1 people learn nothing at all**. This uses Shamir's Secret Sharing, a 1979 method also used by hardware wallets.

Each guardian gets a printable card of simple English words they can keep on paper. They need zero crypto knowledge.

---

## Features

| Area | What it does |
|---|---|
| **My Vault** | All your wallets in one place. Each one moves through *Not protected → Cards created → Handed over → Tested*. Your **Protection score** = wallets fully protected ÷ all wallets. |
| **Protect** | Five guided steps: phrase → guardians → choose "any K of N" → guardian cards → hand-over checklist. |
| **What-if simulator** | Before creating cards, tap guardians as *lost* or *dishonest* and see instantly whether your family can still recover the phrase and whether it could be stolen. |
| **Guardian cards** | Words, a QR code and plain instructions, with an **English / हिंदी** toggle. Printable. Each card carries a set code and a checksum. |
| **Recover** | Type or paste cards (the first 4 letters of each word are enough). Progress slots, one-tap typo fixes, and a guided **"I'm family"** mode for when the owner can't be reached. |
| **Guardian check-in** | A guardian checks their own card alone, once a year, and records that it's still safe. Nothing else is needed or revealed. |
| **TimeVault** *(preview)* | After long inactivity and ignored reminders, guardians are alerted with a recovery kit. Alerts only: it never touches funds or keys. Includes a time-travel simulator. |
| **Eval Lab** | Runs every claim as an automated test in your browser (see below). |

---

## How it works

- **Shamir's Secret Sharing over GF(2⁸)**, applied to each byte of the phrase's BIP39 *entropy* (16 bytes for 12 words, 32 for 24), not to the text. A rebuilt phrase therefore always passes the wallet's own checksum.
- **Each shard is encoded back into the standard 2,048-word BIP39 list:**

  ```
  [set ID 2B][K + shard no. 1B][length 1B][share data][checksum 2B · SHA-256]
  12-word phrase → 16-word shard · 24-word phrase → 28-word shard
  ```

- **Set ID** stops cards from an old setup mixing with a new one.
- **Checksum** catches a mistyped or damaged card instead of silently rebuilding a wrong phrase.
- **Randomness** comes from the browser's secure generator (`crypto.getRandomValues`).
- **No backend, no storage, no network requests, no external scripts.** Close the tab and everything is gone.

## Evals

Open **Eval Lab → Run all tests**. It takes about 1 second on-device.

| Layer | Test | Result |
|---|---|---|
| Correctness | Any K shards rebuild the phrase exactly (2-of-3 … 5-of-10, every combination, 12 & 24 words) | 1,800 / 1,800 |
| Correctness | Matches official BIP39 test vectors; rejects a bad checksum | 7 / 7 |
| Correctness | 12, 15, 18, 21 and 24-word phrases | 100 / 100 |
| Safety | K−1 shards are refused | 774 / 774 |
| Safety | K−1 shards reveal nothing (χ² uniformity, 6,000 splits, p = 0.001) | 4 / 4 |
| Safety | Mistyped / swapped / missing / extra word detected | 400 / 400 |
| Safety | Cards from two different setups rejected | 100 / 100 |
| Usability | Guardians can type just the first 4 letters | 50 / 50 |
| Product | What-if simulator predictions match real recovery | 160 / 160 |
| Privacy | Zero network calls or file loads while splitting, recovering and testing | 0 calls |

**10 / 10 tests · ~3,400 checks.**

---

## Run it locally

No install and no build needed: it's one self-contained HTML file.

```bash
git clone https://github.com/unncharted19/keyvault.git
cd keyvault
open index.html        # macOS  (Windows: start index.html · Linux: xdg-open index.html)
```

## Deploy to GitHub Pages

1. Create a public repo named `keyvault` and push these files. `index.html` must be at the root.
2. Go to **Settings → Pages → Build and deployment**. Set Source to **Deploy from a branch**, Branch to **main**, and folder to **/ (root)**, then **Save**.
3. After about a minute your site is live at `https://unncharted19.github.io/keyvault/`.

## Project structure

```
keyvault/
├── index.html   # the entire app in one self-contained file: UI, engine, evals,
│                #   BIP39 word list and QR generator, all inlined and readable
└── README.md
```

Everything lives in `index.html`, so there is nothing to install or build. Open it, read it, host it as-is.

---

## Safety note

This is a **prototype for demonstration**. Use the built-in demo phrases. **Never type a real recovery phrase into any website**, including this one. A production version would ship as an offline, installable app with an independent security audit.

## Roadmap

- TimeVault with real reminders (SMS / email / WhatsApp) and guardian pre-confirmation
- Installable offline app (PWA) and printable card PDFs
- More card languages
- An independent security review of the engine

## Credits

Built by **Ayush Bhanderiya** (IIT Delhi) as a product case study.
BIP39 word list © the Bitcoin BIP39 authors. QR generation by [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT).
