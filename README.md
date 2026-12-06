# Leash for HSK Chain

**An AI trading agent that cannot break your rules, because the rules live in the vault that holds the money.** The
owner writes position caps, trade frequency, a stop-loss and a drawdown breaker into a vault contract on HSK Chain.
The agent researches and trades HSK, BTC and ETH on HSKSwap, but every trade it sends is checked by the vault and
reverts if it breaks a rule, and it can never move funds out. Talk to the agent to see positions and profit and to
change the rules in plain words; every change is a transaction the owner signs. Live on HSK Chain mainnet since
Nov 22, with a small vault of real USDT.

- **Live app:** https://superphant.github.io/leash-hsk/ — the testnet demo (HSK Chain testnet, chain id 133) and one
  small live vault on HSK Chain mainnet (chain id 177; switch the network at the top, or open
  [`?net=mainnet`](https://superphant.github.io/leash-hsk/?net=mainnet))
- **Mainnet vault:** [`0xa8137721…D7DB`](https://superphant.github.io/leash-hsk/?net=mainnet#/vault/0xa813772199915f36e74d636db7D7cFB2ED36D7DB),
  traded daily by the agent through the real HSKSwap pools; every contract verified on HSK Blockscout and Sourcify
- **Demo video (2:44):** https://superphant.github.io/leash-hsk/demo.mp4 — recorded from the live app, narrated by a
  synthetic voice
- **Track:** HSK Chain Horizon Hackathon (Seoul), AI Agent Trading
- **Built with:** HSKSwap (Uniswap V3) factory, pools and SwapRouter02 · APRO price feeds on HSK Chain mainnet ·
  Solidity/Foundry · TypeScript/viem · GitHub Actions · a free LLM endpoint (Pollinations)

## Why it is different

1. **The contract enforces the rules; the bot does not promise them.** Per-coin caps, a cash floor, daily turnover,
   slippage against the oracle, oracle freshness and a minimum time between trades are checked by the vault after
   every rebalance. A model error, an outage or a leaked agent key cannot get past them. **Try to break the leash:**
   every vault page simulates the agent's most dangerous moves against the vault's live state with `eth_call` (no
   wallet, no gas) and shows the contract's revert reason for each, next to a normal trade that goes through. All 5
   attacks are blocked on the mainnet vault too.
2. **Anyone can enforce the stop-loss.** Each position has a stop-loss from its average entry price, taken from the
   actual fills. Once it triggers, `stopOut` is permissionless: the keeper calls it every hour on the testnet and once a
   day on mainnet, but anyone can at any time, and the agent cannot buy the coin back straight away. A drawdown breaker
   on NAV leaves the agent able only to sell until the owner resets it.
3. **Every decision can be checked.** The agent publishes the rationale for each rebalance (signals, a rules
   baseline, the LLM's proposal, the final weights and every place the leash pulled) and commits its keccak256 in the
   vault's `Rebalanced` event; the app re-hashes it. The [track record](https://superphant.github.io/leash-hsk/#/record)
   grades every trade 24 hours later against the vault's own oracle, computed in the visitor's browser from chain
   data alone, including mainnet trades (read at the block 24 hours later).
4. **Real trades with real money.** The mainnet vault holds USDT and trades three coins through the real HSKSwap
   pools, under the same contracts and agent as the testnet demo, whose prices mirror mainnet every hour.
5. **Rules in plain words.** "Max 15% in HSK", "trade at most every 8 hours" or "I'm worried about a crash" become a
   concrete rule change, clamped to what the contract accepts, shown as a diff and signed by the owner.

## Proof on chain

- **Mainnet trades through the real HSKSwap pools:** the agent's four rebalances of the mainnet vault,
  [Nov 22](https://hsk.blockscout.com/tx/0x2482113665c33a55abf8ac20dff2b1730013d4cfbcb455b7628914c1558b0db5),
  [Nov 24](https://hsk.blockscout.com/tx/0xbbe8a105f823837ce9b46f32fe15cfdf9d77a5586de03a191641d3be30f8484b),
  [Nov 26](https://hsk.blockscout.com/tx/0xde81712144b76d921276667130d1b0342161f42d082746c3e54f1ef46d14f07b) and
  [Nov 27](https://hsk.blockscout.com/tx/0x213a45a7d2db32fd2818124cbe3bbf62456937c77539b38721be09609dca9d91). On the
  other days it found the vault on target and did not trade. On Nov 26 the model proposed 35% BTC; the agent's own
  leash lets it add at most 3 points to its rules baseline of 13.4%, so it bought up to 16.4% instead.
- **Stop-losses on mainnet, with no AI involved:** on Dec 3, as BTC fell, the mainnet vault's BTC crossed its 12% stop
  at 13:20 UTC, and the daily keeper pass sold the position at 14:38 UTC, 14.1% below its average entry
  ([`stopOut`](https://hsk.blockscout.com/tx/0xe1eb3c0c42ba8707cada24adbe77f11e89048a4365c3b982b896b0c687a6db50)).
  The vault then blocked buying BTC back for 4 hours (its cooldown). On Dec 4 ETH crossed its stop at 23:00 UTC; we
  ran the keeper pass by hand, and it sold the position at 23:18 UTC, 12.7% below its average entry
  ([`stopOut`](https://hsk.blockscout.com/tx/0xd4bfd52df29397e1be3d7be1be84a6d7fd7bb3dd35f2c9fd48662dcfc249847e)).
  On Dec 5 HSK crossed its stop at 05:19 UTC, and the daily pass sold it at 14:50 UTC, 15.7% below its average entry
  ([`stopOut`](https://hsk.blockscout.com/tx/0x647beb6ad00e813c58efa7ceb8a1c7c5de8f7f7e08c09278a10c3972f73eb648));
  the vault now holds only USDT. See the honest note below on why a stop can fill below its level.
- **Stop-losses that fired by themselves on the testnet:** the 3% stops of the community vault
  [`0x1De2…d354`](https://superphant.github.io/leash-hsk/?net=testnet#/vault/0x1De2F712e682B7C840C23F7acE456A91EA93d354)
  have fired on four days, and each time the keeper, not the AI, sold. On Nov 25 BTC, ETH and HSK fell through them:
  [BTC](https://testnet-explorer.hskchain.net/tx/0xb14dcf209c63965ac83dc98e6cbaec5e0652354a998bb537c2f9b004c4f098d7),
  [ETH](https://testnet-explorer.hskchain.net/tx/0x0cd405ae4ca9aba3c0c4ddc987aa8ebca9c38aea32ef7d214834154ea27c366e),
  [HSK](https://testnet-explorer.hskchain.net/tx/0x9a0a80b117efb8ebee868f47f2e94ef20234832db2b1f3d00e9dac0d7b182198).
  On Nov 30 BTC fell through again:
  [BTC](https://testnet-explorer.hskchain.net/tx/0x906379c850bb33f2e63d2f81d00e8fa9122d12cc4dd9e4098e9cc11a74662344).
  On Dec 3, in the crash, all three fired again
  ([BTC](https://testnet-explorer.hskchain.net/tx/0x48f6c47592e1e9092d999d696ab7f9b1f03a4244a3b784760173bdb81a34d4e5),
  [ETH](https://testnet-explorer.hskchain.net/tx/0xb1f7832219cad40341cf97fe8e9edf2e5096c390893f09cbab74857c522e2894),
  [HSK](https://testnet-explorer.hskchain.net/tx/0xf17813dabdc9dbef60de573422193301ddf365ac6a9628115dae362db1dab7c9)),
  and so did the 8% stops of the Steady BTC demo vault
  ([BTC](https://testnet-explorer.hskchain.net/tx/0x56426be351dc1d119872123977d9530ea70ac25024adf9c9b76b1580ca22353d),
  [ETH](https://testnet-explorer.hskchain.net/tx/0xe4b1e913103d1d0ec8d1a670f7879487a79635c2aa34670a57b68f870cc288e9))
  and the 12% BTC stop of Balanced Trio
  ([BTC](https://testnet-explorer.hskchain.net/tx/0xcc6a71bef023a6641323bb5849b460b524b2f2633301fcf1e8a1840b22f53854)).
  On Dec 4–5 four more fired, one in each testnet vault
  ([Steady BTC](https://testnet-explorer.hskchain.net/tx/0x2d45a1038ab5ffb72186d1630049285d278883257517b3968550451aff40dc10),
  [Balanced Trio](https://testnet-explorer.hskchain.net/tx/0xa12eb1f40232b097c4ff724c6ae3b6c4540ee701565bddc030579a8e427ac96f),
  [community](https://testnet-explorer.hskchain.net/tx/0x0840819e6f433441940c444deb3f5bcb6640e29eaf41390b4fd9102f4e952497),
  [HSK Momentum](https://testnet-explorer.hskchain.net/tx/0xb78ef96a6082517cbbea6a1dbd9da33fde8d0898ddf5da7f441fe2dbd4ac23c0)).
- **A rule change the agent had to follow:** the owner of that vault said "Max 15% in HSK" in the chat and signed it
  ([`setCap`](https://testnet-explorer.hskchain.net/tx/0xbaf2f5f1b7fa1b117efad1dd0e36e7284efacea5c80719ab420f822ed2673632),
  Nov 25 00:06 UTC) while HSK was 19.9% of the vault. The agent's next run, 15 minutes later, sold HSK to fit
  ([`rebalance`](https://testnet-explorer.hskchain.net/tx/0xd839cf6cd711c5d2f7b79ba28897818db4b812c0586d4d3f38a44a6d4a7d00fc)),
  and the leash has clipped the model's larger HSK proposals to 15% since.

## What it does

| The track asks for | Leash |
|---|---|
| An AI agent that trades on a DEX such as HSKSwap | Every trade is a swap in an HSKSwap (Uniswap V3) pool through SwapRouter02, sent by the agent's `rebalance` call to the vault. |
| Monitor markets, analyse on-chain data, identify signals, execute autonomously | Every 4 hours the agent reads HSK Chain mainnet prices (APRO feeds, HSKSwap TWAP), HSKSwap pool depth and the APRO-vs-pool gap, plus 30-day returns, volatility and drawdown; builds a rules baseline; has an LLM review it; and trades. |
| Spot arbitrage and spread opportunities | The desk compares each pool's spot price with its oracle before every swap; the keeper arbitrages the testnet pools back to the mainnet price every hour (it is the testnet's arbitrageur). The agent sees the mainnet APRO-vs-HSKSwap gap as a signal. |
| Strict risk controls and stop-loss rules | Enforced by the vault, not by the agent: per-coin caps, cash floor, daily turnover, max slippage vs the oracle, oracle freshness, minimum time between trades, a **stop-loss per position** (from its volume-weighted average entry) and a **drawdown breaker** on NAV. Stop-losses are executed by a keeper, and `stopOut` is permissionless, so anyone can enforce them. Every vault page has a **Try to break the leash** panel: it simulates the agent's most dangerous moves against the vault's live state (a coin past its cap, all the cash at once, a frozen price, buying back right after a stop-loss, buying through the breaker, withdrawing to itself) and shows the contract refusing each one, next to a normal trade that goes through. |
| A conversational interface to see positions and PnL in real time and adjust position size, trade frequency, risk appetite and target assets | Each vault page has a chat. "How am I doing?" answers with live positions, average entry, stop level and unrealised PnL. "Max 15% in HSK", "trade at most every 8 hours", "be more conservative", "stop trading ETH", "stop loss 6%", "I'm worried about a crash" become a concrete rule change the owner signs. "Why did you trade?" answers with the agent's own LLM rationale, verified against the hash it committed onchain. |

## How it works

```
             HSK Chain mainnet (read only)
   APRO BTC/USD, HSK/USD feeds ── HSKSwap WETH/USDT TWAP ── pool depth
                    │                          │
          keeper (hourly)                agent (every 4 h)
   mirror prices → realign pools        research → rules baseline → LLM review
   → stopOut() triggered positions      → asymmetric leash → plan → rebalance()
                    │                          │
             HSK Chain testnet ─────────────────────────────────────────────
   MirrorFeedHub ──► SwapDesk ──► HSKSwap pools (tHSK, tWBTC, tWETH / tUSDT)
                        ▲
   LeashFactory ──► LeashVault (one per owner): mandate, stop-loss, breaker
                        ▲
            app (GitHub Pages): positions, PnL, chat → owner signs rule changes
```

- **`LeashVault`** holds USDT and coins for one owner. `rebalance(trades, rationaleHash, rationaleURI)` is the only
  thing the agent can call; the whole rebalance reverts if any rule is broken afterwards. The agent can only swap
  through the desk, which pays out to the vault, so it can never move funds out. The owner can change the rules,
  pause the agent and withdraw at any time, even when an oracle is down (`withdraw` never needs a price).
  - **Stop-loss:** the vault tracks each position's volume-weighted average entry price from the actual fills. Once
    the oracle price is `stopLossBps` below it, `stopOut(token)` sells the whole position (anyone can call it) and the
    agent cannot buy that coin back for at least an hour.
  - **Drawdown breaker:** NAV high-water mark (moved with deposits and withdrawals). Below `maxDrawdownBps` the
    agent may only sell, anyone may `stopOut` any position, and buying stays off until the owner calls `resetPeak()`.
- **`SwapDesk`** lists each coin with a USD feed and its HSKSwap token/USDT pool, values positions at the oracle price
  and swaps through SwapRouter02. Before every swap it checks the feed is fresh and the pool's spot price is within
  2% of it (`PoolOffOracle`), so a manipulated or desynced pool is never traded into.
- **Prices.** On HSK Chain mainnet, APRO's BTC/USD and HSK/USD feeds only answer whitelisted contracts (our mainnet
  fork test shows `No access`), so the mainnet build prices coins with **`TwapFeed`**, a Chainlink-compatible
  30-minute TWAP read from the HSKSwap pool itself, and the desk's spot-vs-TWAP guard blocks trading into a sudden
  move. Off-chain clients can read APRO, so the keeper uses it as the reference. On the testnet,
  **`MirrorFeedHub`** carries the mainnet prices: APRO rounds copied 1:1 (same round ids and timestamps) for BTC and
  HSK, and the mainnet HSKSwap WETH/USDT TWAP for ETH (APRO has no ETH feed on HSK Chain).
- **Testnet market.** The testnet HSKSwap pools are real HSKSwap pools (created through its
  NonfungiblePositionManager) between test tokens, with 50M tUSDT of full-range liquidity per side. Every hour the
  keeper's **`PoolAligner`** swaps each pool back to the mirrored mainnet price, minting the test tokens it owes, the
  job arbitrageurs do on mainnet. So the testnet vaults gain and lose with the real market and pay real pool fees and
  price impact.
- **The agent** (`agent/src/run.ts`) builds a rules baseline (inverse-volatility sizing, a trend tilt and a downtrend
  filter that cuts a falling coin's weight to 25–75%), asks an LLM to review it with the signals, then applies an
  **asymmetric leash**: the model may always cut a weight, but may only add a few points above the baseline (less for
  a coin in a downtrend). It clips to the mandate, plans swaps that fit the turnover budget and cash floor, simulates,
  and sends `rebalance`. Each trade's rationale (signals, baseline, LLM proposal, final weights, every place the leash
  pulled) is published to the `notes` branch and its keccak256 is committed onchain; the app re-hashes it.
- **The keeper** (`agent/src/keeper.ts`) relays prices, realigns pools and calls `stopOut` wherever `exitStatus`
  says a stop-loss or the breaker has triggered. It never decides trades. Besides its hourly run, the agent's workflow
  runs one keeper pass right before every agent run, so trades always use freshly mirrored prices and realigned pools.
- **The chat** (`app/src/chat.ts`) runs in the browser with no server and no API key: it parses instructions,
  including moods ("I'm worried about a crash" → tighter stop, more cash, tighter breaker), clamps them to what the
  contract accepts, and shows the exact diff before the owner signs (`setMandate`, `setCap`, `setPaused`).
- **The track record** ([app page](https://superphant.github.io/leash-hsk/#/record), `app/src/record.ts`) grades
  every trade 24 hours after it was made, in the visitor's browser, from HSK Chain testnet events alone: the price the
  vault traded at (`TradeExecuted`, or `RiskExit` for a stop-loss) against the oracle price in force 24 hours later
  (the price hub's `Relayed` rounds, timestamped on mainnet). A buy is right if the price rose, a sell if it fell;
  "value added" is what each decision earned or saved over those 24 hours versus not trading. Each vault is also
  compared with holding its first allocation and with staying in cash, and every rationale note is re-hashed and
  matched to the hash in its `Rebalanced` event. No number on the page comes from our servers. On mainnet there is no
  price hub: the browser reads the vault's own `TwapFeed` at the block 24 hours after each trade (HSK Chain makes a
  block every 2 seconds and its RPC serves historical state). The ten testnet trades made on stale prices on Nov 21
  (see Honest notes) are listed with their grades but left out of the totals.

## Try it (about 3 minutes)

1. Get testnet HSK for gas from the [official HSK testnet faucet](https://faucet.hsk.xyz/faucet).
2. Open the [app](https://superphant.github.io/leash-hsk/), **Create vault**: connect a wallet (it adds HSK Chain
   testnet), click **Get 10,000 test USDT**, pick a risk appetite and create the vault. It is delegated to the Leash
   agent, which trades it on its next run.
3. On your vault page, talk to the agent: "how am I doing?", "max 15% in HSK", "trade at most every 8 hours",
   "stop loss 6%", then **Sign and apply**.
4. Or just watch the three live demo vaults (Conservative, Balanced, Aggressive) and their verified rationales, and
   check the agent's graded **Track record**. On any vault page, **Try them all** in *Try to break the leash* runs
   the agent's worst moves against the contract without a wallet.
5. Switch the network at the top to **HSK Chain Mainnet** to see the live vault, its real HSKSwap trades and their
   grades, and to run the same attacks against a vault holding real money.

## Deployments

**HSK Chain testnet (133)** — [`deployments/133.json`](deployments/133.json)

| Contract | Address |
|---|---|
| LeashFactory | [`0x353ad999ddc02f7fc0876c00c643a0386e6c0b4b`](https://testnet-explorer.hskchain.net/address/0x353ad999ddc02f7fc0876c00c643a0386e6c0b4b) |
| SwapDesk | [`0xf43dae5250ec6462a42e5f7a1fb2b0401685a5fb`](https://testnet-explorer.hskchain.net/address/0xf43dae5250ec6462a42e5f7a1fb2b0401685a5fb) |
| MirrorFeedHub | [`0xc8f0aebd9963f8bb2217e8c3f57659de0f2d3a9b`](https://testnet-explorer.hskchain.net/address/0xc8f0aebd9963f8bb2217e8c3f57659de0f2d3a9b) |
| PoolAligner | [`0x06659271aa926a279799a513aef6c3e652b7c4cf`](https://testnet-explorer.hskchain.net/address/0x06659271aa926a279799a513aef6c3e652b7c4cf) |
| tUSDT faucet | [`0x4e60901ec6ac8dd9f6b8e6ff152d66966da44240`](https://testnet-explorer.hskchain.net/address/0x4e60901ec6ac8dd9f6b8e6ff152d66966da44240) |
| HSKSwap tHSK/tUSDT pool | [`0x435cb3e69b3c079efffDB94B0Ab97d12a3D39dfa`](https://testnet-explorer.hskchain.net/address/0x435cb3e69b3c079efffDB94B0Ab97d12a3D39dfa) |
| HSKSwap tWBTC/tUSDT pool | [`0xa6c3aaF23053b788cb9e8C4E29B8De1bBE27C93F`](https://testnet-explorer.hskchain.net/address/0xa6c3aaF23053b788cb9e8C4E29B8De1bBE27C93F) |
| HSKSwap tWETH/tUSDT pool | [`0xB0875232303b21B1F5f3E6D4958CBa3c3d595107`](https://testnet-explorer.hskchain.net/address/0xB0875232303b21B1F5f3E6D4958CBa3c3d595107) |
| Demo vault: Steady BTC (Conservative) | [`0xc6c761dB028dC29e18E5d487982A39800e2e14A2`](https://superphant.github.io/leash-hsk/#/vault/0xc6c761dB028dC29e18E5d487982A39800e2e14A2) |
| Demo vault: Balanced Trio (Balanced) | [`0x9b2D36C0f4c492397AaB3F85addD1Fe68680f6b5`](https://superphant.github.io/leash-hsk/#/vault/0x9b2D36C0f4c492397AaB3F85addD1Fe68680f6b5) |
| Demo vault: HSK Momentum (Aggressive) | [`0xd50Ce76BBB531EFE171f4d69F93Ab7C95A0fac26`](https://superphant.github.io/leash-hsk/#/vault/0xd50Ce76BBB531EFE171f4d69F93Ab7C95A0fac26) |

HSKSwap testnet contracts used: factory `0x2dC2c21D1049F786C535bF9d45F999dB5474f3A0`, SwapRouter02
`0xa6914E66690c6794244B5f66a09eAEbf66254237`, NonfungiblePositionManager `0x73dEc6bfa6751509b08480bd97f54b874E3b20e8`.

**HSK Chain mainnet (177)** — [`deployments/177.json`](deployments/177.json), deployed Nov 22, 2026. The same
`LeashFactory` and `SwapDesk`, with `TwapFeed`s over the real WHSK/USDT, WBTC/USDT and WETH/USDT HSKSwap pools, and
one small live vault holding real USDT. Every contract's source is verified on HSK Blockscout and on Sourcify (exact
match).

| Contract | Address |
|---|---|
| LeashFactory | [`0xaae1642d99d83a3cd6e05b0c14fd2d5fa2b6f1a9`](https://hsk.blockscout.com/address/0xaae1642d99d83a3cd6e05b0c14fd2d5fa2b6f1a9?tab=contract) |
| SwapDesk | [`0x5a59130edc19ee24151d2e87464e053eea5cc1cd`](https://hsk.blockscout.com/address/0x5a59130edc19ee24151d2e87464e053eea5cc1cd?tab=contract) |
| TwapFeed HSK/USD (WHSK/USDT pool) | [`0x4b7f5d3ae4b159b8bae47ea5e7d4c9381686fb5c`](https://hsk.blockscout.com/address/0x4b7f5d3ae4b159b8bae47ea5e7d4c9381686fb5c?tab=contract) |
| TwapFeed BTC/USD (WBTC/USDT pool) | [`0x6dbf8fe17c6cd855119945d17f6890c97d9f6d49`](https://hsk.blockscout.com/address/0x6dbf8fe17c6cd855119945d17f6890c97d9f6d49?tab=contract) |
| TwapFeed ETH/USD (WETH/USDT pool) | [`0xb2000190e64472578299a06210c4939310400d62`](https://hsk.blockscout.com/address/0xb2000190e64472578299a06210c4939310400d62?tab=contract) |
| Live vault: Leash Mainnet (Balanced) | [`0xa813772199915f36e74d636db7D7cFB2ED36D7DB`](https://superphant.github.io/leash-hsk/?net=mainnet#/vault/0xa813772199915f36e74d636db7D7cFB2ED36D7DB) ([explorer](https://hsk.blockscout.com/address/0xa813772199915f36e74d636db7D7cFB2ED36D7DB?tab=contract)) |

The vault started with 0.887 USDT under the Balanced rules (caps BTC 40%, ETH 35%, HSK 25%, 15% cash floor, 12%
stop-loss, 20% drawdown breaker). The agent's first mainnet rebalance bought BTC $0.13, ETH $0.18 and HSK $0.13
through the real pools:
[`0x24821136…58b0db5`](https://hsk.blockscout.com/tx/0x2482113665c33a55abf8ac20dff2b1730013d4cfbcb455b7628914c1558b0db5);
the second, on Nov 24, sold ETH $0.18 and bought BTC $0.15:
[`0xbbe8a105…0f8484b`](https://hsk.blockscout.com/tx/0xbbe8a105f823837ce9b46f32fe15cfdf9d77a5586de03a191641d3be30f8484b);
the third, on Nov 26, sold BTC $0.13 and bought ETH $0.11:
[`0xde817121…d14f07b`](https://hsk.blockscout.com/tx/0xde81712144b76d921276667130d1b0342161f42d082746c3e54f1ef46d14f07b);
the fourth, on Nov 27, bought BTC $0.12 and ETH $0.08, scaled down to fit the daily turnover budget:
[`0x213a45a7…dca9d91`](https://hsk.blockscout.com/tx/0x213a45a7d2db32fd2818124cbe3bbf62456937c77539b38721be09609dca9d91).
The agent key holds a few HSK for gas and can only call `rebalance`; the owner is a separate key. Before going live,
`agent/src/deployMainnet.ts` was rehearsed on a local fork of mainnet (about 12.3M gas for the deployment, 1.0M for a
rebalance), and the mainnet fork test (`contracts/test/Mainnet.t.sol`) creates a vault and buys WHSK through the real
HSKSwap pool.

## Run it yourself

```sh
# contracts: fork tests against HSK testnet (live HSKSwap) and mainnet (real pools, APRO)
cd contracts && forge test -vv
# agent and keeper
cd agent && npm ci
AGENT_KEY=0x... npx tsx src/run.ts        # one agent cycle
KEEPER_KEY=0x... npx tsx src/keeper.ts    # one keeper cycle
LEASH_CHAIN=hskMainnet DEPLOYER_KEY=0x... LEASH_MAINNET_AGENT=0x... npx tsx src/deployMainnet.ts   # mainnet deploy
# app
cd app && npm ci && npm run dev
```

The GitHub Actions workflows `agent.yml` (every 4 h) and `keeper.yml` (hourly) run the same scripts and publish
rationale notes and status to the `notes` branch. `agent-mainnet.yml` runs the mainnet vault once a day (14:29 UTC):
a keeper pass that sweeps any triggered stop-loss or breaker, then one agent cycle. `tick.yml` starts them all on
that schedule, because GitHub's own cron trigger ran hours late for this repository.

## Honest notes

- The three demo vaults and every community vault run on HSK Chain **testnet** with test tokens; no real money is
  involved there. Their prices are real HSK Chain mainnet prices. One small vault (under a dollar of USDT) runs on
  HSK Chain **mainnet** with the same contracts and agent, trading the real pools once a day. It is there to show the
  system working with real funds, not to earn anything; the app never asks visitors to deposit real money.
- The LLM comes from Pollinations' free, keyless endpoint, called by the agent on GitHub Actions. It served
  gpt-oss-20b, an open-weight model, until 27 November, and since then a model it reports as gpt-6-luna-classic;
  each rationale records which model answered (`decision.source`). It proposes; code and the vault decide. The
  keyless endpoint does not accept browser requests, so the in-app chat
  parses instructions in the browser and quotes the agent's LLM rationale rather than calling a model itself.
- Leash started as an entry for Base's Stocks Maxxing builder quest (tokenized stocks on Base, built on Nov 20–21).
  This HSK Chain version was rebuilt during the hackathon: new HSKSwap desk, stop-loss and drawdown breaker, TWAP and
  mirrored APRO price layer, pool aligner, keeper, crypto strategy and the chat.
- The testnet pools are realigned to the mainnet price once an hour, so a trade made between two alignments can pay a
  wider spread than it would on mainnet. The track record counts that cost; it shows up in "Trading added".
- On Nov 21 the hourly keeper did not run on schedule, so the trades at 06:23 and 09:10 UTC used prices relayed hours
  earlier (BTC about 4% and ETH about 5% below the live mainnet price). A wrong entry price distorts a 24-hour grade,
  so the track record lists those ten trades but leaves them out of its hit rate and value added (on Nov 24, with
  them, the value added would have read about +$4,800 instead of about +$160). The agent now runs a keeper pass
  right before trading, and `tick.yml` keeps the keeper on time.
- On mainnet the keeper pass runs once a day, right before the agent (14:29 UTC), so a stop can fill below its level.
  On Dec 3 the vault's BTC crossed its 12% stop at 13:20 UTC and was sold at the 14:38 UTC pass, 14.1% below entry.
  On Dec 4 ETH crossed its stop at 23:00 UTC, long before the next daily pass, so we ran the keeper pass by hand; it sold
  at 23:18 UTC, 12.7% below entry. On Dec 5 HSK crossed its stop at 05:19 UTC and waited 9.5 hours for the 14:50 UTC
  pass, so it sold 15.7% below entry against its 12% stop. `stopOut` is permissionless, so anyone could have sold them
  sooner; a production deployment would run the keeper continuously.
- The track record does not flatter the agent. As of Dec 7 its graded calls are no better than a coin flip (108 right,
  116 wrong, 16 flat on the testnet; 3 right and 6 wrong among the agent's mainnet trades, while the two mainnet
  stop-loss sales of Dec 4–5 were both right). Against simply holding their first allocation, three testnet vaults are
  1.9% to 3.1% ahead and one is 0.1% behind, and the mainnet vault is 0.9% behind; this moves from day to day (on Dec 5
  three of the testnet vaults and the mainnet vault were behind, on Dec 6 all of them were ahead). Leash's claim is not
  that the agent beats the market; it is that the agent cannot break its owner's rules, and that anyone can check every
  decision it made.
- This is a hackathon prototype, not a financial service. The mainnet vault holds under a dollar of our own USDT; the
  app takes no deposits from the public, holds no one else's assets and collects no personal data. Offering it as a
  service in Korea or elsewhere would need its own legal review.
- Not related to the two other builds named "Leash" in this hackathon, both by other teams: one in the HSP payments
  track (agent spending budgets) and one submitted to the AI Agent Trading track on Nov 26. This Leash has been public
  since Nov 20 ([SuperPhant/leash](https://github.com/SuperPhant/leash), on Base) and Nov 21 (this repository), and
  live on HSK Chain mainnet since Nov 22.
- Built by Phant Studio with AI coding assistants (GitHub Copilot). Not investment advice.

MIT licence.
