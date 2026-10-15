# Co-Designing Consensus and Execution: HyperBFT and HyperCore

**CS 592-STB — Special Topics in Blockchains (Purdue, Fall 2026) · Final-Project Proposal**
*Eli Dubizh*

Centralized crypto exchanges feel fast because they tightly couple a quick sequencer with a specialized matching engine. Reproducing that on a public, Byzantine-fault-tolerant blockchain is hard: general-purpose L1s trade performance for programmability, and their gas metering, probabilistic finality, and throughput ceilings are a poor fit for a live order book. Hyperliquid's answer is to co-design the entire stack for a single job. It pairs a custom consensus protocol, **HyperBFT**, with a purpose-built execution state machine, **HyperCore**, that runs a fully on-chain central-limit order book — matching, clearing, margining, and liquidations — with one-block finality and no off-chain matching.

This project studies that stack in two parts. The **bulk is HyperBFT**: officially described as "a variant of HotStuff consensus," written from scratch in Rust and shipped in May 2024 to replace Tendermint. I will situate it in the HotStuff lineage, explain its leader-based pipelined commit, optimistic responsiveness, and greater-than-two-thirds *stake* quorum (tolerating under one-third Byzantine stake), and show how it reaches sub-second finality — roughly 70 ms blocks and a claimed ~0.2 s median end-to-end latency (independently measured near ~0.9 s). The **closing section is HyperCore on top**: how the consensus-ordered transaction log deterministically drives order matching and settlement, and why that determinism is non-negotiable — contrasted with the UTXO and account-based execution models from class.

A theme throughout is epistemic honesty: there is **no HyperBFT whitepaper** and the node ships as a closed-source binary, so protocol details come from official documentation, a founder announcement, and independent measurements, with the exact HotStuff variant treated as inference rather than fact. Expected takeaway: a clear account of *why* consensus/execution co-design beats a general-purpose L1 for an on-chain exchange — and *where* it trades decentralization and transparency for speed.

---
*Primary references: Hyperliquid docs (hyperliquid.gitbook.io); Jeff Yan announcement, May 5 2024 (x.com/chameleon_jeff/status/1787140092735185365); HotStuff, arXiv:1803.05069. Full sourcing in `../references/sources.md` and `../notes/metrics.md`.*
