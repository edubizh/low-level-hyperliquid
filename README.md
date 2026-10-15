# low-level-hyperliquid

A research project for **Purdue CS 592-STB — Special Topics in Blockchains** (Fall 2026,
Prof. Mahimna Kelkar). The report is a **deep study of Hyperliquid's HyperBFT consensus**,
closing with how **HyperCore's execution state machine sits on top of it**.

Hyperliquid is a large system — a custom L1 whose stack is optimized end-to-end to run a
fully on-chain central-limit order book (CLOB) at near-centralized-exchange latency.
Covering all of it (HyperEVM, bridging, the exchange product, tokenomics) is too much for a
5–7 page report, so the scope is deliberately narrow:

1. **Primary focus — HyperBFT**, Hyperliquid's bespoke BFT consensus: learn it thoroughly.
2. **Final section — the consensus → execution boundary**: how HyperCore's state machine
   consumes HyperBFT's agreed ordering and evolves the on-chain state on top of it.

> **Status:** 🟡 Proposal stage. This repo scaffolds the project; the ½-page abstract and
> 5–7 min talk come first (see Timeline).

---

## Primary focus: HyperBFT consensus

The bulk of the report. Questions to answer against primary sources:

- **Lineage.** Where HyperBFT sits in the HotStuff → Jolteon / DiemBFT family — what it
  inherits (pipelined, leader-based BFT with quorum certificates) and what it changes or
  optimizes.
- **Protocol mechanics.** View / round structure, leader rotation, vote aggregation into
  quorum certificates (QCs), the commit rule (two-chain vs. three-chain), and pipelining.
- **View synchronization.** The pacemaker, timeouts, and how the protocol stays live and
  responsive across leader changes.
- **Guarantees.** Safety and liveness arguments, fault tolerance (n ≥ 3f + 1), and the
  network-timing model (partial synchrony).
- **Performance.** How sub-second finality and high throughput are achieved in practice —
  what in the design (and implementation) makes it fast.

## Final section: HyperCore on top of HyperBFT

Just enough execution to show how state sits on consensus — not a full HyperCore tour.

- What the execution state *is*: the on-chain order book (plus margin / liquidation logic)
  modeled as a **deterministic state machine**.
- The **ordering → state-transition boundary**: HyperBFT agrees on a totally-ordered log of
  transactions; HyperCore applies them deterministically so every validator computes the
  same next state. Why determinism is non-negotiable here.
- How this layering compares to the UTXO / account-based execution models covered in class.

> Specific algorithms, parameters, and performance numbers are **to be verified against
> primary sources** (whitepaper / docs / source) during the research phase — nothing here
> is asserted as final.

## Deliverables & timeline

| Phase | Deliverable | When |
|-------|-------------|------|
| **Proposal** | 5–7 min talk + ~½-page abstract | mid-October 2026 |
| **Final** | 5–7 page written report + presentation | December 2026 |

## Repo structure (planned)

```
low-level-hyperliquid/
├── README.md          # this file
├── abstract/          # ~½-page proposal abstract (+ drafts)
├── slides/            # 5–7 min proposal talk, later final presentation
├── notes/             # HyperBFT mechanism breakdowns, diagrams, reading notes
├── references/        # primary sources: whitepaper, docs, code pointers
└── report/            # 5–7 page final writeup
```

## References & resources (to gather)

- Hyperliquid whitepaper / HyperBFT writeup
- Hyperliquid docs (consensus, HyperCore)
- Consensus lineage for comparison: HotStuff, Jolteon / DiemBFT
- (Links added as sources are collected in `references/`)

---

