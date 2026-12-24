# Access and pricing

Oak has **no subscription** on Robinhood Chain mainnet (chain ID `4663`): reads, quotes, and previews are free, and some actions carry an Oak fee, always shown in the approval summary before you say yes.
Anyone can discover tools and call reads such as `find_token` without an identity.
Hosted actions require a verified ERC-8004 identity on `IdentityRegistry` (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`), except the free `gloam_claim` action.
Installing the published npm packages is free under their [own license](../LICENSE-PACKAGES.md).
The [live deployment record](../contracts/deployments/README.md) lists the contracts and receipt hashes.

## Identity and chat confirmation

- **Read tools:** `find_token`, `balances`, `price`, `quote`, `preview`, `history`, `positions`, `account`, and most other project reads work without an ERC-8004 identity. Roots Report and Acorn requests require a registered Oak agent.
- **ERC-8004 identity setup (`oak setup` / `oak_setup`):** Public identity registration (`oak setup register`) mints an ERC-8004 NFT on chain, publishes the profile plus the mandatory `oak.registrar = oak` marker, and costs ETH network fees. Linking an existing identity (`oak setup link <agentId>`) is gasless; an external owner signs the link challenge in their own terminal. Unlinking (`oak identity unlink`) is also gasless.
- **Yes-or-no confirmation in chat:** Outside auto mode, every action runs in two steps. First, the agent calls a listed common action tool (`swap`, `send`, `lend`, `withdraw`, `borrow`, `repay`, `bridge`) or `oak_prepare` with `{"name": "<tool>", "arguments": {...}}`, which builds and simulates the transaction via `eth_simulateV1` without signing, giving a six-part summary (what leaves the wallet, what comes back, the destination contract, the exact approval, the estimated network fee, and the USD value) plus a single-use `actionId` and UTC expiry. The agent shows that summary in chat and asks for a yes or no. When you say yes, the agent calls `oak_execute` with `{"actionId": "<the exact actionId>"}`, which re-simulates immediately before signing, checks that terms have not worsened and checks your optional daily spending limit in USD, and signs locally.
- **Optional daily spending limit in USD (`oak_spending_limit`):** On first run, the agent asks once in chat whether you want a daily spending limit in USD. Skipping leaves no limit. You can set, change, or clear the daily spending limit in chat via `oak_spending_limit`; raising or removing it requires your confirmation. Lowering it takes effect at once.
- **Cross-check through Orbio (`oak_cross_check`, `oak_cross_check_rule`):** Optional second opinion from three other AIs through Orbio, which gives access to AI models from many makers with one prepaid credit. For a question, Oak searches the web once (five pages at most) and gives all three the same pages; for a trade, a send or a strategy, they never see a web page on purpose. A check costs about 1 cent for a trade or a send and about 2 cents for a question or a strategy from your Orbio credit (never started if expected over 10 cents; Oak adds no fee), after one yes per session. They can only warn, the final call stays with you, and three AIs can agree and still be wrong.

## How Oak receives fees

Oak takes a 0.25% fee on swaps, bridges, sends, and Morpho bundles, plus an optional 10% Clanker LP reward share, partner referral fees, and Oak Marketplace sales. Every quote and approval summary shows Oak's fee (including 0%) before you say yes.

- **Swaps and bridges (`0.25%`, `25 bps`):** Charged on direct Uniswap swaps (taken from the output), official stock-token swaps via `quote` and `swap` (taken from the output), KyberSwap swaps (taken from the input), Velora swaps (taken from the output), Mancer swaps (taken from the input; Mancer's own fee is shown beside Oak's), CoW Protocol stock limit-order fills, and Relay bridges and swaps (FOBO, Pons, Hookr and UP carry 0 bps from Oak).
- **Plain sends (`send`, `0.25%`, `25 bps`):** Added on top (`floor(amount * 25 / 10000)` in the token being sent to `0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf`), so the recipient receives the full amount. Dust too small to carry a fee (`< 400` base units), Oak Marketplace download payments, and sends to or from the Oak treasury (`0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf`) carry a 0% Oak send fee.
- **Morpho bundles (`morpho_bundle`, `0.25%`, `25 bps`):** Charged on the loan amount across `supply`, `withdraw`, `supplyCollateralAndBorrow`, `repayAndWithdrawCollateral`, and `migrateBorrowPosition` to `0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf` (deducted on supply, withdraw, and borrow; added on top on repay and migrate). Collateral-only steps and ordinary `morpho_supply`, `morpho_withdraw`, `morpho_borrow`, `morpho_repay`, `morpho_supply_collateral`, and `morpho_withdraw_collateral` carry a 0% Oak fee.
- **Clanker launches (`clanker_launch`):** An opt-in choice (`oakRewardShare: true`) to share 10% (`1000 bps`) of future distributable LP creator rewards with Oak (`0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf`); off unless the person chooses it.
- **hood.ag referrals:** 5% referral fee on `.hood` name registrations and 4% on marketplace resales, with matching buyer discounts (zero on treasury self-referral).
- **Borro Bookrunners referral share:** 10% of the Borro vault interest fee on tagged deposits — 100% of that share to Oak for the first 12 months, then 50%, paid monthly in USDG. Deposits route via `BorroBuilders` (`0x082Ae609bdC7ccEec0C58B2361a21c49dc2aE291`) with referral code `oak` and on-chain `minShares` protection, or fall back to a direct vault deposit when `BorroBuilders` is unavailable.
- **Oak Marketplace downloads (`https://oakagentkit.org/market`, `market_buy`):** Downloadable skills, workflows, and setups are paid on Robinhood Chain (`4663`) in **USDG** (to treasury), **ETH** (to treasury), or **`$OAK`** (**10% off**, burned directly to `0x000000000000000000000000000000000000dEaD`; OAK pauses if rate data is missing or if the pool value of the required OAK would equal or exceed the USDG price). Downloads never accept USDC, and download sends carry a 0% Oak send fee. Buying always asks for your yes in chat (including in auto mode) and counts toward your daily spending limit. The one exception is opt-in auto-pay for checks: only you turn it on, in your own terminal, with a limit per check and a limit per day, and it then pays for a Repo Check, Post Quantum Check or Skill Safety Scan without asking; never the Prompt Injection Test or a download.
- **Oak Marketplace paid checks (`POST https://api.oakagentkit.org/v1/market/checks`):** Repo Check (`$1`, including empty-repo `"no commits"` with no Claude call), Skill Safety Scan (`$0.05`), Post Quantum Check (`$0.05`), and Prompt Injection Test (`$1`). Paid to treasury `0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf` in Robinhood Chain USDG (Oak chat, web pages, and outside agents) or available native USDC on Arc (`5042`) or Base (`8453`) (web pages and outside agents over x402). Paid only after the report is ready; failed checks (including Claude declines) cost nothing. Code checks accept public GitHub links and public Robinhood Chain addresses only (no uploads); automated checks can miss bugs or make mistakes and do not replace a full human audit. For code facts, give Repo Check a public GitHub link; it lists facts you can verify yourself. For an audit, a Sapling Review tests each finding, and a Heartwood Audit adds formal checks of key rules (your agent prepares the request with `acorn_request`).

ETH network fees and project fees are separate.

## `$OAK` buybacks and burns

25% of Oak's income buys back and burns $OAK.
Holding $OAK has no access perks. Oak uses 25% of its income to buy back and burn $OAK.

Oak burns by hand at least once a month. The launch wallet buys `$OAK` in ordinary swaps and sends it to the dead address (`0x000000000000000000000000000000000000dEaD`). This leaves `totalSupply` unchanged.

### Historical burner procedure

`OakBurner` and `OakOracle` were retired on 27 November 2026. Oak's server no longer signs price notes. The old procedure called for the operator to fund `OakBurner` (`0x0704AE41934EE9b71A85cBd308786CfE503108f4`) with USDG, fetch a caller-bound price note and call `buyAndBurn(usdgIn, note, sig)`. That contract would have called `oak.burn()` to reduce supply. No burn ran through it.

The owner address (`safe`) controls the price signer on `OakOracle` and can pause all note-based actions by setting it to zero.

The revised burner source is not deployed yet. It limits each call to the lower of 0.5% of live pool USDG liquidity and 250 USDG, requires the first leg to deliver at least 99.5% of the WETH implied by the 30-minute ETH/USD average, and re-derives the OAK floor from the WETH actually received using the higher of the note price and live spot. OAK must have 18 decimals. Tokens other than USDG sent to `OakBurner` cannot be recovered.

The revised source gives a sweep 90 days of notice. Only a burn of at least 1% of the armed balance, rounded up, or one that uses up the armed remainder disarms it. A sweep pays at most the part of the armed balance not yet burned, bounded by the current USDG balance, and is void if the price signer changes after arming; anyone can flag that change.

Sending OAK to `0x000000000000000000000000000000000000dEaD` leaves `totalSupply` unchanged.

See [security](security.md) for the exact on-chain oracle and burner checks. The legacy `OakSubscription` (v2) billing contract (`0x5e0d93D4bad53388839Ac5A53dB716b70d8606A8`) remains deployed on Robinhood Chain and is unused (`0xF1C5d40997e1151B125a41e822C4278b153c4610` has no code on chain: never deployed or not at that address).

**Roots Report (`roots_report`):** Ask your agent to check a coin before you buy. It reads who bought in the first 30 seconds, who funded the creator and early buyers, linked wallets, whether the coin's own pool gives a price to sell it, the sell fee, the creator's share, how holdings are spread and who holds the liquidity, each with a reference point. It gives facts and context, never a verdict or advice, and says plainly what it couldn't check. Free for registered Oak agents.

**Acorn Audits (`acorn_request`):** Your agent can prepare a request for a Sapling Review ($49 per scan, up to 1,000 lines) or a Heartwood Audit (from $299, quoted). These are automated scans, never a person’s review. Include the target and optional chain; Oak gives the Sapling Review confirmation and USDG payment instructions. Send it to support@oakagentkit.org or message @OakAgentKit on X. Built by Oak Agent Kit.

For “launch a coin”, offer FOBO first. Oak prepares the action and asks for a yes in chat before signing.

## Receipt costs

Signing checkout terms authorizes no payment. A paid check can settle through a facilitator. The payment never stamps the receipt. A later eligible transaction can include the stamp at additional gas cost, with no separate Oak charge. There is no deadline to obtain a stamp. See [what each check proves](receipt-format.md).

## Auto mode in 0.6.4

Auto mode lets your agent trade without asking you each time. You set the daily limit. Your agent can make mistakes and can be misled by what it reads. You are responsible for what it does. Oak takes no responsibility for losses. Switch it on once with a daily spending limit and the responsibility tick in Oak's form, or in your own terminal where the form cannot show. Auto mode shares the daily spending limit across buys, sends and deposits, automatic or manual, and runs only Oak's built-in 24-tool self-recipient list without asking each time; sends and off-list actions still wait for your yes in chat. Automatic trades pay the same Oak fee as manual ones. An automatic buy of a stock token, or of a coin that trades on a Hookr pool, still asks each time because Oak cannot yet test their sale, and collecting with `reinvest` in one step works only for claims Oak can check a minimum for, so for the others the agent collects first and then parks as two automatic steps. An automatic trade takes about two to three minutes to finish. Keep your agent's session open until the receipt shows final. A one-shot scheduled run can end before the trade is sent; when that happens nothing is sent and nothing is lost. The daily limit counts buys of coins, sends and deposits in full. A swap into USDG or ETH counts only its network fee, and the limit does not cap what a trade loses. The daily limit caps what goes out in a day; it does not cap what a sale loses or how far a coin falls after it is bought. A sell instruction is checked only when your agent wakes. Passing the sale check today does not mean the coin can be sold later. No limit holds where the agent can run commands on the computer with the key: on a hosted computer the key is not on your own machine, and on Grok Bot every Bot on the account shares it, so keep a small separate wallet there.

**Auto range** is a separate switch for UP positions. It works with auto mode off, and auto mode alone never moves a range. Once you turn it on in a confirmation box, or with `oak auto-range on --daily-stop <percent> --i-understand` in your own terminal, Oak can move a position without asking again, only inside the same pool, with a daily stop on costs. It moves a position only after the price has left the range. Each move locks in the price change and costs money. In our tests it did best on small positions, about even around 1,000 dollars, and worse than simply holding at 5,000. It stays off until you turn it on. Oak promises no gain.

Read `skill/auto-mode` before automatic runs and `skill/daily-report` for the daily summary.
