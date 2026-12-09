# low-level-hyperliquid

A research project for **Purdue CS 592-STB, Special Topics in Blockchains** (Fall 2026, Prof. Mahimna Kelkar).

**The question:** how does Hyperliquid, a blockchain, get close to the speed of a normal exchange, and what does it give up to do it?

## Status

| Phase | Deliverable | Status |
|-------|-------------|--------|
| Proposal (Oct) | ½ page abstract + proposal talk | Done: `abstract/`, `slides/proposal-hyperbft.pptx` |
| Final talk (Dec 8) | about 20 min presentation | Done: `slides/hyperliquid-talk.pptx` (27 slides) |
| Final report | 5 to 7 page writeup | In progress: `report/` |

## The story (talk and report follow the same 6 parts)

1. **Normal exchanges:** one computer decides the order; order books need speed.
2. **The blockchain problem:** many computers must agree on the order (BFT, quorums of more than 2/3, PBFT to HotStuff).
3. **HyperBFT:** no fixed timer, pipelined 2 block commit, consensus does not wait for execution, validators kept close.
4. **HyperCore:** the order book built into the chain, cancels first, priority fees instead of colocation.
5. **The numbers:** about 0.2 s per trade, between Nasdaq (microseconds) and Ethereum (about 15 min).
6. **The catch:** closed source, 27 validators, Foundation holds 47.7% of stake, one city.

## Repo layout

```
abstract/      proposal abstract (md + pdf)
slides/        hyperliquid-talk.pptx (final talk), proposal-hyperbft.pptx (proposal)
  build/       generator for the final deck (node deck.js)
references/    official-quotes.md (exact quotes, checked against live pages)
               numbers.md (sourced latency, finality, throughput, stake numbers)
               sources.md (October source list)
notes/         October research notes (known errors are listed in tasks/todo.md)
report/        final writeup
tasks/         todo.md (plan and status), lessons.md (working rules)
```

## Main sources

- Hyperliquid docs: https://hyperliquid.gitbook.io/hyperliquid-docs
- Jeff Yan's HyperBFT post (May 5 2024): https://x.com/chameleon_jeff/status/1787140092735185365
- Node repo: https://github.com/hyperliquid-dex/node
- HotStuff: https://arxiv.org/abs/1803.05069 · Jolteon: https://arxiv.org/abs/2106.10362
- CS 592 Lectures 3 (consensus), 6 (proof of stake), 7 (execution)
