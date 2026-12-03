# Tacit — Private Money, Born on Bitcoin

A definitive one-page explainer for **Tacit**, the confidential asset layer for Bitcoin.

## Bounty

- **Bounty:** https://poidh.xyz/base/bounty/1578 — "Build the Definitive One-Page Tacit Explainer"
- **Reward:** 0.0033 ETH (~$5.27)
- **Deadline:** Sunday, December 6, 2026, 11:59pm PST
- **Claims already in at build time (Dec 3, 2026):** 8

## Live site

- **Live URL:** https://ysf30.github.io/tacit-explainer/
- **Source (this repo):** https://github.com/Ysf30/tacit-explainer
- **Screenshot:** `screenshot-live.png` (full page, taken of the live site)

## What the page covers

1. The idea in 30 seconds (whitepaper abstract, paraphrased + quoted structure)
2. Architecture diagram: Bitcoin envelopes → confidential notes → Ethereum pool ↔ Tacit chain
3. The four components (expandable): Bitcoin metaprotocol, Ethereum confidential pool, zero-knowledge reflection, Tacit chain zk-rollup
4. The assets: TAC (21,000,000 fixed supply, born on Bitcoin), cBTC, tETH, cUSD
5. Public vs private: what is hidden (amounts; who paid whom in the pool) vs what stays public (Bitcoin addresses, asset IDs in v1, payment fact + time)
6. What you can do: private sends, swaps, borrowing, farming, cross-chain
7. Honest limits: address graph not hidden on Bitcoin, asset IDs public in v1, young protocol, AI-assisted audits only (no formal third-party audit claimed), V2 gated on Bitcoin covenants
8. Primary sources with direct links

## Sources prioritized

Primary first: `tacit.finance` (official site + reference dApp), the v1 whitepaper (`tacit-v1.pdf`), the GitHub repo `z0r0z/tacit` (SPEC.md, MIXER.md, AMM.md), explorers `tacitscan.io` / `uniscan.cc`. Independent research second: DNZN's Tacit project overview. Secondary summaries (HTX Insights) only to cross-check dates and figures. No marketing claim is presented as settled fact without a primary source behind it.

## Design choices

- Single self-contained `index.html` — no build step, no trackers, no cookies, no external dependencies.
- Dark theme, mobile-friendly, expandable sections so a curious reader can go deep without the page feeling long.
- Open Graph image `og.png` (1200×630) references poidh bounty #1578.
- A link back to the original poidh bounty is in the footer.

## Build notes

Built December 3, 2026. No wallet was connected and nothing was paid to build or deploy this — static hosting only (GitHub Pages).
