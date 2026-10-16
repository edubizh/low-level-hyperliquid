# HyperBFT: Hyperliquid's Consensus and the State Machine on Top

**Eli Dubizh | CS592 Purdue Fall 2026**

Hyperliquid is its own blockchain built to do one hard thing really well. It runs a full orderbook, completely on the blockchain, and it tries to feel as fast as a normal centralized exchange, with trades becoming final in under a second! That is tough, because most blockchains are built to run any kind of app, and that flexibility makes them too slow for a live exchange. Hyperliquid instead builds its whole stack to work together, and the piece that makes the speed possible in the first place, is its consensus layer, HyperBFT.

My report is focused on purpose. Hyperliquid is a huge system, so I am leaving out the parts that are not really about consensus, like its smart contract layer, bridging, the trading product itself, and its token.

The main focus is HyperBFT, the custom consensus that Hyperliquid wrote for itself. Hyperliquid officially calls it a variant of HotStuff, which is a well known design meant to improve and outperform older BFT protocols. The last section is about its execution layer and state management, which is where a second piece called HyperCore takes over. So, the HyperBFT consensus agrees on one single ordered list of transactions, and HyperCore runs the exchange orderbook itself as a shared machine that everyone runs in lockstep.

Lastly, a quick word on why this and why now. I first got into Hyperliquid back in September 2024, and it feels like a good time to study it because it is new, it is growing fast, and there is honestly not a lot written about how it actually works under the hood.
