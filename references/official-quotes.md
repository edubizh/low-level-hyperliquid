# Official sources: exact quotes (checked 2026-12-06)

Copied word for word from the live pages. Quote from this file, not from `notes/`.

## 1. Hyperliquid docs (GitBook)

**HyperCore Overview** · https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/overview
- "Hyperliquid is secured by HyperBFT, a variant of HotStuff consensus. Like most proof-of-stake chains, blocks are produced by validators in proportion to the native token staked to each validator."
- "HyperCore includes margin and matching engine state. Importantly, HyperCore does not rely on the crutch of off-chain order books."
- "End-to-end latency is measured as duration between sending request and receiving committed response."
- "For an order placed from a geographically co-located client, end-to-end latency has a median 0.2 seconds and 99th percentile 0.9 seconds."
- "Mainnet currently supports approximately 200k orders/sec. The current bottleneck is execution. The consensus algorithm and networking stack can scale to millions of orders per second once the execution can keep up."

**Staking** · https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/staking
- "A quorum is any set of validators that has more than ⅔ of the total stake in the network. The operating requirement of consensus is that a quorum of stake is honest (non-Byzantine)."
- "HyperBFT consensus proceeds in *rounds*, which is a fundamental discrete bundle of transactions along with signatures from a quorum of validators. Each *round* may be *committed* after certain conditions are met, after which it is sent to the execution state for processing. A key property of the consensus algorithm is that all honest nodes agree on the ordered list of committed rounds."
- "Execution blocks are indexed by a separate increasing counter called *height*. Height only increments on consensus rounds with at least one transaction."
- "The validator set evolves in epochs of 100k rounds, which is approximately 90 minutes on mainnet. The validators and consensus stakes are static for each staking epoch."
- "Validators may vote to jail peers that do not respond with adequate latency or frequency to the consensus messages of the voter. Upon receiving a quorum of jail votes, a validator becomes *jailed* and no longer participates in consensus."
- "Note that jailing is not the same as slashing, which is reserved for provably malicious behavior such as double-signing blocks at the same round."
- "There is currently no automatic slashing implemented."
- "Each validator has a self-delegation requirement of 10k HYPE to become active. The self-delegation requirement is locked for one year."

**Order book** · https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/order-book
- "One unique aspect of the Hyperliquid L1 is that the mempool and consensus logic are semantically aware of transactions that interact with HyperCore order books. Within a block, actions are sorted within each consensus batch (there are usually 1-2 consensus batches of actions in a block) as 1. Actions that do not send GTC or IOC orders to any book 2. Cancels 3. Actions that send at least one GTC or IOC"
- "Within each category, actions are sorted in the order they were proposed by the block proposer."
- "Orders are added where price is an integer multiple of the tick size, and size is an integer multiple of lot size. Orders are matched in price-time priority."

**API servers** · https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/api-servers
- "Once the transaction has been included in a committed block on the L1, the API server responds to the original request with the execution response from the L1."

**Optimizing latency** · https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/optimizing-latency
- "End-to-end latency includes time to API server, mempool inclusion time, and time to commit (usually 2 blocks in pipelined HyperBFT consensus)."
- "cancels and ALO orders sent at time `t` will almost always execute before IOC and GTC orders sent at time `t`."
- "While a cancel or ALO order can show ~380ms end-to-end latency, users should be able to run experiments with <10ms variation between send times and see predictable ordering on the L1."

**Priority fees** · https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/priority-fees
- "each 70ms unix time bucket (usually corresponding to 1 block)"

**Running a validator** · https://hyperliquid.gitbook.io/hyperliquid-docs/validators/running-a-validator
- "The active set of validators is determined transparently based on the top twenty-seven by stake."

## 2. Jeff Yan (co-founder), X post, May 5 2024

https://x.com/chameleon_jeff/status/1787140092735185365
- "The Hyperliquid L1 will be transitioning to HyperBFT, a custom consensus algorithm written from the ground up."
- "Like most modern consensus algorithms, HyperBFT is based on Hotstuff and subsequent improvements."
- "The current bottleneck for the Hyperliquid L1 is Tendermint, which caps out at 20k orders/second. HyperBFT can support up to 100x the throughput, though in practice the state machine execution will be a bottleneck at around 200k orders/second."
- "Consensus does not block on execution. Unlike Ethereum and Tendermint, the consensus algorithm can continue sequencing transactions without waiting for the hash of the current block being executed."
- "Confirmation latency will improve and stabilize, with block times bounded only by the network delay. Unlike earlier BFT algorithms such as Tendermint, there is no synchronous timescale baked into the consensus algorithm itself under normal block production. Blocks are produced as quickly as a quorum of validators can communicate. This property is sometimes called \"optimistic responsiveness.\""

## 3. Node repo (hyperliquid-dex/node)

https://github.com/hyperliquid-dex/node (files: Dockerfile, README, GPG public key, compose file, pruner. No consensus source code.)
- Install: download the `hl-visor` binary and verify it with `gpg --verify`. "`hl-visor` will also verify `hl-node` automatically."
- "Ports 4001 and 4002 are used for gossip and must be open to the public."
- "For lowest latency, run the node in Tokyo, Japan."
- Validator hardware: 32 vCPUs, 128 GB RAM, 1 TB SSD.
- "State snapshots are saved every 10,000 blocks"
- "a key feature of HyperBFT consensus is \"jailing.\" When a validator is jailed, it can still participate in the consensus network by forwarding messages to peers, but does not vote on or propose blocks. To avoid jailing, it is recommended to achieve 200ms two-way latency to at least one‑third of validators by stake."
- "A validator may connect up to two non-validator peers" (sentry nodes).
- "Validators with issues may experience timeouts on rounds when they do not propose a block."

## 4. More GitBook pages (checked 2026-12-08)

**HyperCore Overview** (more lines)
- "A core design principle is full decentralization with one consistent order of transactions achieved through HyperBFT consensus."
- "Consensus currently uses an optimized consensus algorithm called HyperBFT, which is optimized for end-to-end latency."

**Order book** (more lines)
- "Margin checks happen on the opening of a new order, and again for the resting side at the matching of each order."
- "Modifies are categorized according to the new order they place."

**Optimizing latency** (more lines) · https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/optimizing-latency
- "Hyperliquid's execution logic is designed to protect makers against toxic flow, so that end users see tight spreads and deep liquidity even during volatility."
- "This prioritization spans several blocks. The secondary effect is that each L1 block contains only a few consensus bundles. Within each bundle, ALO and cancels are executed before other transactions."
- "End-to-end latency on Hyperliquid is not apples-to-apples with centralized matching engines, because the order book is fully onchain."
- "Cancels should be sent with the fast flag. There is no disadvantage to the fast flag, except that fast cancels cannot be used to cancel trigger orders."
- `split_client_blocks: true` "streams transactions to be committed before they are included in client blocks. This can lead to 70-150ms improvement in latency when reading inputs."
- "Increasing cores can reduce latency because blocks will be faster to execute."
- Non-trading actions (anything other than "noop, scheduledCancel, cancel, cancelByCloid, order, modify, batchModify") "will cause all actions to be deprioritized while that action has not yet been committed."

**Priority fees** (more lines) · https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/priority-fees
- Gossip (read) priority: "3 independent Dutch auctions synced to the same 3 minute schedule."
- "Gossip priority reduces the need for market makers to hyper-optimize their infrastructure to remain competitive."
- "The current empirical effect of gossip priority on mainnet is approximately 20 ms reduction in latency per auction slot."
- "Order priority reduces the need for market makers to hyper-optimize their order entry and connectivity, and instead focus on the strategy itself."
- "The current empirical effect of order priority fees on mainnet is approximately 45 ms reduction in end-to-end latency per 1 bp of priority fee paid. Even with order priority, all cancels are prioritized before all immediately executable orders."
- "The mempool transactions are effectively sorted by `effective_time = arrival_time + f(action, priority_fee)` where `f` is a strictly decreasing function of priority fee, and zero for prioritized actions such as cancels."
- "Similar to gossip priority auctions, order priority fees are burned."
- ALO priority: "On the timescale of `T = 400ms`, ALO orders are sorted by priority."

**Dual-block architecture (HyperEVM)** · https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/hyperevm/dual-block-architecture
- "The primary motivation behind the dual-block architecture is to decouple block speed and block size when allocating throughput improvements."
- "Fast block duration is set to 1 seconds with a 3M gas limit. Slow block duration is set to 1 minute with a 30M gas limit."

**Onboarding / rate limits** (from https://hyperliquid.gitbook.io/hyperliquid-docs/llms-full.txt, checked 2026-12-08)
- "Trading on Hyperliquid is gas-free."
- "The rate limiting logic allows 1 request per 1 USDC traded cumulatively since address inception. ... Each address starts with an initial buffer of 10000 requests."
- "Cancels have cumulative limit `min(limit + 100000, limit * 2)` ... This way, hitting the address-based rate limit still allows open orders to be canceled."
- "During high congestion, addresses are limited to use their previous day maker share percentage of the block space."
