# brainblast-jupiter-slippage-pack

[brainblast](https://github.com/DSB-117/brainblast) rule pack: flags Jupiter
Aggregator quote/swap calls that hardcode `slippageBps: 0`, disabling
sandwich/MEV protection entirely.

## Validate

```
brainblast pack validate .
```

## Real-world instances

- WSOL12/Solana-Arbitrage-Bot (510 stars, 208 forks), `src/index.ts`
- ChainBuff/sol-arb-bot (forked verbatim), `src/index.ts`
- ARBProtocol/solana-jupiter-bot, `src/bot/setup.js`
