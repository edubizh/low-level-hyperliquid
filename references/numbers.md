# Numbers side by side (sourced, checked 2026-12-08)

Each row says what the number measures. Only compare rows with the same label.
Labels: RT = order round trip at the venue (co-located); ENG = matching engine only; E2E = send order → confirmed response; BLOCK = block or slot time; FINAL = time until a trade cannot be undone; TPUT = throughput.

✔ = re-checked by hand on 2026-12-08 (live page or live API). Everything else came from a research pass with exact quotes; re-check it before it goes in the paper.

## Speed of one order
| Venue | Number | Label | Source |
|---|---|---|---|
| Nasdaq INET | under 40 µs | RT ("complete round trip for an order or cancel transaction leaving a customer network port, through the CoLo network and application firewalls to the matching engine" and back) | nasdaqtrader.com/snippets/inet2.html, undated ✔ |
| NYSE Pillar | median 33 µs, p99 189 µs (binary gateway) | RT at the gateway, "Excludes NYSE edge network (additional ~10µ)" | nyse.com/pillar, 3Q 2026 |
| CME Globex | median 52 µs, router → engine, one way only | part of RT | marketsmedia.com, 2012 (secondary, old) |
| Coinbase Derivatives | RT median under 50 µs co-located; under 300 µs on AWS; engine about 1 µs | RT, ENG | Coinbase engineers, SREcon23 slides, Mar 2023 |
| Binance Futures | "matching engine is benchmarked at 5ms latency" | ENG | Binance blog, Oct 2019 (old) |
| IEX speed bump | 350 µs deliberate delay | protects resting (pegged) orders from stale prices | iex.io/technology |
| **Hyperliquid (official)** | median **0.2 s**, p99 **0.9 s**, "geographically co-located client" | E2E (to *committed* response) | docs, HyperCore Overview ✔ |
| **Hyperliquid (Glassnode)** | median **884 ms** (network ~5 ms, processing ~879 ms), range 695–1634 ms | order → fill confirmation through the public API, AWS Tokyo, 120 samples, Mar 2026 | latency.glassnode.com/hyperliquid/fill-latency ✔ |

## Blocks and finality
| Chain | Block / slot | Finality | Source |
|---|---|---|---|
| Ethereum | 12 s | "about 15 minutes" | ethereum.org (PoS page; SSF page, Nov 2026). SSF and 6 s slots are not live |
| Solana | 200 ms (cut from 400 ms, finished Oct 2026) | about 150 ms with Alpenglow (Votor live since epoch 1064; Rotor not yet) | solana.com/upgrades/alpenglow; Anza on X, Oct 21 2026 |
| Hyperliquid | "70ms unix time bucket (usually corresponding to 1 block)"; 100k rounds ≈ 90 min → ~54 ms per round | commit "usually 2 blocks" (about 0.1–0.15 s) | docs ✔ |

## Throughput
| Venue | Number | Source |
|---|---|---|
| Nasdaq | >1M messages/s; record 1,134,640 messages/s, 581,696 orders/s | nasdaqtrader.com ✔ |
| Binance | Futures 100k orders/s (2019); spot about 1.4M orders/s (secondary, 2020) | Binance blog; Decrypt |
| Coinbase | Derivatives 300k/s peak (2023); new engine >100k orders/s (2026, secondary) | SREcon23; marketsmedia |
| Hyperliquid | about 200k orders/s, "bottleneck is execution" | docs ✔ |

## Network physics
- Light in fiber: about 204 km per ms (Corning SMF-28e+, index 1.4682)
- New York ↔ Chicago: fiber (Spread Networks) 12.98 ms round trip (2012); microwave (McKay Brothers) 8.25 ms round trip (2013)

## The catch (Hyperliquid decentralization)
- Validators: 35 registered, **27 active**, 6 jailed; 435.46M HYPE staked (api.hyperliquid.xyz `validatorSummaries`) ✔
- **Hyper Foundation**'s 5 validators hold **47.7%** of stake ✔. Because a quorum needs more than ⅔, more than ⅓ can stop the chain, so the Foundation alone can halt it (but cannot commit alone).
- Computed from the live API ✔: the **top 3 validators** together hold at least ⅓ (enough to halt); the **top 8** hold more than ⅔ (enough to commit).
- Closed source: github.com/hyperliquid-dex/node holds only Dockerfile, README, configs and a GPG key; you download the `hl-visor` binary. Hyperliquid on X, Jan 8 2025: "Yes, the node code is currently closed source. … Code will be open source when it's secure to do so." and "Yes, there is currently one binary."
- JELLY, Mar 26 2025: "the validator set convened and voted to delist JELLY perps" (Hyperliquid on X); settled at $0.0095 vs $0.50 on oracles (CoinDesk).
- Legacy Arbitrum bridge: approvals by 2/3 of bridge validator power; the live contract has 4 validators (3 of 4 signatures). The docs say it is deprecated and holds under 10% of HyperCore USDC (CCTP is preferred).

## Handy ratios (our math)
- Hyperliquid 0.2 s vs Nasdaq 40 µs → about **5,000× slower** than Nasdaq
- Hyperliquid 0.2 s vs Ethereum finality 15 min → about **4,500× faster** than Ethereum
