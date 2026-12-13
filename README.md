# Rupiah Radar — Solana Long-Tail, Dibaca dalam Rupiah

**Track:** Long Tail: Analytics, Data & Media (Superteam × CoinGecko API Hackathon on Solana, Dec 2026)
**Built during the hackathon:** 13 December 2026, from scratch for this entry.

## The problem
Indonesian creators, freelancers, and builders increasingly get paid in USDC on Solana, but every Solana dashboard speaks in dollars and assumes a US trader. When a long-tail pool looks "liquid" at $40k reserve, an Indonesian user has no feel for what that means, which narratives money is rotating into, or which trending pools are actually fragile. Rupiah Radar translates the long tail into rupiah and plain Indonesian insight.

## What it does
- **Rupiah lens:** SOL price, market caps, pool reserves and wallet balance shown in IDR alongside USD, using CoinGecko's SOL/IDR rate.
- **Narrative rotation:** top Solana-ecosystem assets ranked by 24h move (with 7d context), so readers see where attention is rotating.
- **Pool Survival Score (0–100):** every trending Solana DEX pool scored on reserve depth, pool age, volume/reserve ratio, and 24h transaction activity, with a plain-language verdict (Tahan banting / Waspada / Rapuh).
- **Daily recap generator:** one click produces a shareable Bahasa Indonesia market recap (Markdown/plain text) plus a downloadable PNG card — built for newsletters, community groups, and threads.
- **Search & sort** pools by score, reserve, volume, or age.
- **Read-only Solana wallet connect** (Phantom/Solflare): shows public address and SOL balance in rupiah. Never asks for seed phrase/private key, never signs transactions.

## How CoinGecko API is used
CoinGecko data is the core of the product; every number on screen comes from it.
- `GET /coins/markets?vs_currency=usd&category=solana-ecosystem&order=market_cap_desc&per_page=30&price_change_percentage=24h,7d` — Solana ecosystem universe, prices, market caps, volumes, 24h/7d moves.
- `GET /simple/price?ids=solana&vs_currencies=usd,idr` — SOL in USD and IDR; powers the rupiah lens.
- `GET /onchain/networks/solana/trending_pools?include=base_token,quote_token,dex` — trending Solana DEX pools: reserves, 24h volume, transactions, pool creation time; powers the Survival Score.
- Auth tiers: works keyless on public CoinGecko/GeckoTerminal endpoints; users can paste their own Demo key (`x-cg-demo-api-key`, `api.coingecko.com/api/v3`) or Analyst/Pro key (`x-cg-pro-api-key`, `pro-api.coingecko.com/api/v3`) in the UI. Keys are stored only in the visitor's browser localStorage, never committed and never sent to any server of ours (there is no backend).
- Attribution: "Data provided by CoinGecko" is shown in the header status line, recap output, PNG card, and footer.

## How Solana is used
- All pool data is Solana DEX onchain data (network `solana`) via CoinGecko Onchain.
- Optional read-only wallet connection via the injected Solana provider (`window.solana` / Solflare), balance read from Solana mainnet RPC `getBalance`.
- The product serves Solana earners specifically: reading USDC/SOL income and long-tail liquidity in local currency.

## Run it
No build step, no dependencies.
```bash
# any static server, e.g.
npx serve .
# or simply open index.html in a browser
```
Optional: copy `.env.example` for reference — the static app takes the API key in the UI instead of env vars, so judges can test their own key without editing code.

## Screenshots
Live-data captures (13 Dec 2026):
- ![Dashboard live: KPI SOL/rupiah, kurs USD/IDR, rotasi narasi](screenshots/02-dashboard-live.png)
- ![Skor Ketahanan Pool Long-Tail](screenshots/03-pool-survival.png)
- ![Rekap harian siap bagikan](screenshots/04-recap.png)
- Earlier capture: `screenshots/01-dashboard.png`

## Demo video
[`demo.mp4`](demo.mp4) — 61-second screen recording of the live dashboard with on-screen narration captions (KPI → narrative rotation → pool survival score → daily recap).

## Honest limitations
- Public endpoints are rate-limited; heavy use needs a free Demo key.
- Survival Score is an informational heuristic, not financial advice and not a rug-pull guarantee.
- Recap is template-generated from live data (no fabricated numbers); if data fails to load, the UI says so instead of showing stale figures.
