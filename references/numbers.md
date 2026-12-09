# Numbers side by side (sourced, checked 2026-12-08; second pass for the report, same day)

Each row says what the number measures. Only compare rows with the same label.
Labels: RT = order round trip at the venue (co-located); ENG = matching engine only; E2E = send order → confirmed response; BLOCK = block or slot time; FINAL = time until a trade cannot be undone; TPUT = throughput.

✔ = re-checked by hand on 2026-12-08 (live page or live API). Everything else came from a research pass with exact quotes; re-check it before it goes in the paper.

## Speed of one order
| Venue | Number | Label | Source |
|---|---|---|---|
| Nasdaq INET | under 40 µs | RT ("complete round trip for an order or cancel transaction leaving a customer network port, through the CoLo network and application firewalls to the matching engine" and back) | nasdaqtrader.com/snippets/inet2.html, undated ✔ |
| NYSE Pillar | P50 33 µs, P99 189 µs ("NYSE BIN" row) | "Gateway Latency", "Excludes NYSE edge network (additional ~10µ)"; page does not say "round trip" | nyse.com/pillar, 3Q 2026 ✔ |
| CME Globex | median 52 µs, router → engine, one way only | part of RT | marketsmedia.com, 2012 (secondary, old) |
| Coinbase Derivatives | "RTT medians < 50 μs" (colocated with customers); "RTT medians < 300 μs" on AWS; "Trading System Processing Times ~ 1 μs" | RT, ENG | Sun and Ting (Coinbase), SREcon23 slides p.14, p.15, p.21, Mar 22 2023 ✔ |
| Binance Futures | "Our matching engine is benchmarked at 5ms latency and 100,000 orders per second" | ENG | Binance blog "Binance Futures Review: Month 1", Oct 15 2019 (old) ✔ |
| IEX speed bump | "350-microsecond delay" (44 miles of coiled fiber) | "pegged orders are protected from trading at potentially stale prices" | iex.io/technology ✔ |
| **Hyperliquid (official)** | median **0.2 s**, p99 **0.9 s**, "geographically co-located client" | E2E (to *committed* response) | docs, HyperCore Overview ✔ |
| **Hyperliquid (Glassnode)** | median **884 ms** (network ~5 ms, processing ~879 ms), range 695–1634 ms | order → fill confirmation through the public API, AWS Tokyo, 120 samples, Mar 2026 | latency.glassnode.com/hyperliquid/fill-latency ✔ |

## Blocks and finality
| Chain | Block / slot | Finality | Source |
|---|---|---|---|
| Ethereum | 12 s | "It takes about 15 minutes for an Ethereum block to finalize." | ethereum.org PoS page (Oct 7 2026) and SSF page (Nov 20 2026); SSF "is in the research phase", 6 s slots (EIP 7782) still Draft ✔ |
| Solana | 200 ms (cut from 400 ms in four stages, done Oct 2026) | about 150 ms with Alpenglow (Votor live since epoch 1064, Oct 21 2026; Rotor "not yet scheduled"). "The 150ms is an expectation, not a constant"; no independent measurement yet | solana.com/upgrades/alpenglow (updated Nov 2026); Anza on X, Oct 21 2026 ✔ |
| Hyperliquid | "70ms unix time bucket (usually corresponding to 1 block)"; 100k rounds ≈ 90 min → ~54 ms per round | commit "usually 2 blocks" (about 0.1–0.15 s) | docs ✔ |

## Throughput
| Venue | Number | Source |
|---|---|---|
| Nasdaq | >1M messages/s; record 1,134,640 messages/s, 581,696 orders/s (no date given) | nasdaqtrader.com/snippets/inet2.html, Records ✔ |
| Binance | Futures 100k orders/s (2019) ✔; spot about 1.4M orders/s (secondary, 2020) | Binance blog; Decrypt |
| Coinbase | Derivatives "300k/s Peak Throughput" (2023; the slide does not say orders or messages) ✔; new engine >100k orders/s (2026, secondary) | SREcon23; marketsmedia |
| Hyperliquid | about 200k orders/s, "bottleneck is execution" | docs ✔ |

## Network physics
- Light in fiber: about 204 km per ms ✔ (Corning SMF-28e+ group index 1.4682 at 1550 nm in the June 2014 sheet, 1.4679 in later sheets; 299,792 / 1.468 ≈ 204 km/ms either way)
- New York ↔ Chicago: fiber (Spread Networks) "12.98 milliseconds roundtrip" (press release, Oct 4 2012) ✔; microwave (McKay Brothers) "8.25 milliseconds round-trip service between Aurora and Secaucus" (press release, Apr 23 2013) ✔. The Register (Feb 27 2013) reported 8.23 ms. Aurora and Secaucus are the Chicago and New York area data centers

## The catch (Hyperliquid decentralization)
- Validators: 35 registered, **27 active**, 6 jailed; 435.46M HYPE staked (api.hyperliquid.xyz `validatorSummaries`) ✔
- **Hyper Foundation**'s 5 validators hold **47.7%** of stake ✔. Because a quorum needs more than ⅔, more than ⅓ can stop the chain, so the Foundation alone can halt it (but cannot commit alone).
- Computed from the live API ✔: the **top 3 validators** together hold at least ⅓ (enough to halt); the **top 8** hold more than ⅔ (enough to commit).
- Closed source ✔ (repo re-checked Dec 8 2026: Dockerfile, LICENSE, READMEs, compose file, pruner, GPG key; no node source; you download the `hl-visor` binary). Hyperliquid on X, Jan 8 2025 (x.com/hyperliquidx/status/1876877201976737914), as quoted by CoinDesk: "The node code is currently closed source. Open sourcing is important." and "Code will be open source when it’s secure to do so." The Block prints "There is currently one binary, but even very mature networks like Solana have the vast majority of validators running a single client". Do NOT use the older wording "Yes, the node code ..." or "Yes, there is currently one binary." (not found as worded)
- JELLY, Mar 26 2025 ✔: "After evidence of suspicious market activity, the validator set convened and voted to delist JELLY perps" (Hyperliquid on X, x.com/hyperliquidx/status/1904923137684496784, quoted by CoinDesk and The Block). CoinDesk hedges the price: HyperLiquid "appeared to force close the JELLY market, settling it at $0.0095 as opposed to $0.50 that was being fed to oracles"
- Legacy Arbitrum bridge: approvals by 2/3 of bridge validator power; the live contract has 4 validators (3 of 4 signatures). The docs say it is deprecated and holds under 10% of HyperCore USDC (CCTP is preferred).

## Handy ratios (our math)
- Hyperliquid 0.2 s vs Nasdaq 40 µs → about **5,000× slower** than Nasdaq
- Hyperliquid 0.2 s vs Ethereum finality 15 min → about **4,500× faster** than Ethereum
