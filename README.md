# low-level-hyperliquid

A research project for **Purdue CS 592-STB — Special Topics in Blockchains** (Fall 2026,
Prof. Mahimna Kelkar) examining the **consensus and execution framework of Hyperliquid**:
the custom, performance-optimized algorithms that let a fully on-chain order-book exchange
run at near-centralized-exchange latency.

Hyperliquid is interesting precisely because it refuses the usual "general-purpose L1 +
app deployed on top" split. It co-designs a bespoke BFT consensus (**HyperBFT**) with a
purpose-built execution layer (**HyperCore**, plus a general **HyperEVM**) so that the
whole stack is optimized end-to-end for one demanding workload: a central-limit order book
(CLOB) for perpetuals and spot. This makes it a clean case study that fuses the two central
threads of the course — *consensus* and *execution* — in a single real, production system.

> **Status:** 🟡 Proposal stage. This repo currently scaffolds the project; the proposal
> abstract and talk come first (see Timeline).

---

## Why Hyperliquid

The course treats consensus (BFT, PoW, PoS, DAG-based designs) and the execution layer
(UTXO vs. account models, smart-contract platforms, fee mechanisms) as largely separable
concerns. Hyperliquid is a counter-example worth dissecting:

- **One consensus, one state, two execution environments.** HyperBFT orders transactions;
  HyperCore executes the native order book / margin / liquidation logic; HyperEVM provides
  general EVM smart contracts — all secured by the *same* consensus over a *shared* state.
- **Latency as a first-class design constraint.** A CLOB needs CEX-like responsiveness, so
  the consensus and execution paths are tuned for sub-second finality and high order
  throughput rather than for general programmability alone.
- **Real, adversarial, and economically live.** It is a mainnet system handling significant
  volume, which makes its safety/liveness and MEV/ordering trade-offs concrete rather than
  hypothetical.

## Scope & research questions

Framed as either an **original analysis** or a **comprehensive survey** (the course allows
both). Candidate questions to narrow during the proposal:

**Consensus — HyperBFT**
- Where does HyperBFT sit in the BFT family tree (HotStuff / Jolteon / DiemBFT lineage)?
  What does it keep, drop, or optimize vs. the "textbook" versions the course covers?
- How does it achieve its reported sub-second finality — pipelining, responsiveness,
  leader rotation / pacemaker, quorum structure?
- Safety and liveness assumptions, fault tolerance, and network-timing model (sync /
  partial-sync / async).

**Execution — HyperCore & HyperEVM**
- How is an on-chain order book modeled as a deterministic state machine? What is the state
  object, and how does it differ from UTXO and plain account models discussed in lecture?
- How do HyperCore and HyperEVM interoperate over shared state (precompiles / system
  contracts / read–write bridges) without breaking determinism?
- Fee/ordering/MEV considerations for a native CLOB vs. AMM-style DEXs.

**Comparative framing**
- Hyperliquid vs. course-covered designs (PBFT, DAG BFT e.g. Bullshark, Simplex; account
  vs. UTXO execution) — what the co-design buys and what it costs (centralization,
  complexity, generality).

> Claims about specific algorithms, parameters, and performance numbers are **to be
> verified against primary sources** (whitepaper / docs / source) during the research
> phase — nothing here is asserted as final.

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
├── notes/             # reading notes, mechanism breakdowns, diagrams
├── references/        # primary sources: whitepaper, docs, code pointers
└── report/            # 5–7 page final writeup
```

## References & resources (to gather)

- Hyperliquid whitepaper / HyperBFT writeup
- Hyperliquid docs (HyperCore, HyperEVM, consensus)
- Relevant course readings for comparison: HotStuff/Jolteon, Bullshark, Simplex
- (Links to be added as sources are collected in `references/`)

---

