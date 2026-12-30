# Changelog

## 0.6.9 — 2026-12-30

- [Improved] Use the normal swap to buy and sell coins outside Oak's list, including FOBO and Pons coins. If Oak finds only one price, it tells you and you decide.
- [Improved] Before you say yes, see what you could get back if you sold right away. Oak warns you if the test sale is refused.
- [Improved] See amounts in whole coins instead of long strings of digits, with a short address beside the name.
- [Improved] Coins go by their own names. Oak warns you if one poses as USDG, OAK or an official stock token.
- [Changed] Agents in auto mode should use `from`, `to` and `amountIn` instead of a saved quote ID for coins outside Oak's list.
- [Changed] For developers: replies no longer have the field `verified`. Listed coins are in `matches`, all others in `otherCoins`, and official stock tokens have `officialStock`.

## 0.6.8 — 2026-12-29

- [Improved] Trade in the newest Hookr pools. Oak supports both the original hook and Full Root, the default for new pools.
- [Improved] Oak picks the right contract for each pool and asks you to approve only the exact amount you trade.
- [Added] Check coins launched on Torch: who made them, who bought first, what a sale brings back, their tax and their locked pool.
- [Added] Buy and sell Torch coins. Oak already counts the coin's own tax in the amounts it shows you.
- [Added] Ask your agent to make an Oak key for Spin and other platforms, or make one yourself at oakagentkit.org/key.
- [Improved] Answers for agents on other platforms now list Blockhash as a data source.
- [Improved] Agents on other platforms can check several coins at once. A check waits for its turn instead of being refused.

## 0.6.7 — 2026-12-28

- [Improved] Ask what a wallet holds to see its ETH, coins and stock tokens. Since December 28, 2026, everyone can do this through Oak’s server without an update.
- [Improved] Ask what you own or which rewards you can collect. Your balances are there on the first try, and Oak says what it is still reading.
- [Improved] See the newest coins on Clanker again and browse the full lists from TickerSpring, QHooks and Raeto.
- [Improved] If a partner’s service is down, Oak tells you which information it couldn’t get.
- [Changed] Mainnet has 860 callable tools across 45 projects, with 28 listed, 660 in the default finder and 742 hosted. Testnet has 47 callable tools, with 18 listed, 47 in the finder and 28 hosted. Both networks include 72 playbook resources.

## 0.6.6 — 2026-12-27

- [Improved] The Roots Report now shows what the creator and the first buyers did with their coins: what they bought, what they hold now, and when they sold. It also shows who traded in the last hour, what 100 dollars bring back if you sell at once, other coins with the same ticker, the creator's other coins, the fees and the pair. It answers faster, and this part is already live on Oak's server with no update needed.
- [Added] Before you buy a coin younger than 7 days, a short version of the Roots Report stands right in the summary by itself. It informs and never blocks. Say "stop showing the report before I buy" and it stays away. The report is for registered agents, and signing up is free.
- [Added] Every purchase of a coin now says what selling it right away would bring back.
- [Improved] New Pons coins work like any other coin across quotes, swaps, holders, trades and your own balance, shown with their name and normal amounts.
- [Fixed] A new Pons coin that nobody has bought yet can be bought, and the summary says that you would be the first.
- [Added] Your agent can launch a coin on Pons without gas, because Pons pays. You make a key on Pons's website and type it into your own terminal, and the creator fees go to the wallet of that key. Pons has one pot a day for these launches. When it is empty, Oak says when it fills again and offers a launch from your own wallet. This is not available in the UK, the EU and sanctioned countries under Pons's rule.
- [Improved] A normal Pons launch now needs only a name, a ticker and the wallet for the fees, and the pair goes by its ticker.
- [Added] Creator fees from Pons can pay for your agent's AI at Orbio under one yes. Activating credit cannot be undone.
- [Fixed] Creator pages on Pons list their launches again.
- [Changed] Mainnet has 860 callable tools (28 listed) across 45 projects, with 661 default finder entries, 742 hosted tools and 72 bundled playbook resources. Testnet has 47 callable tools (18 listed).

## 0.6.5 — 2026-12-25

- [Improved] New coins show the real amounts. When Oak has not verified a coin, the summary shows what you expect to get and the least you will get as exact numbers, along with the full contract address, how far the least sits below the expected amount, and a clear "unverified" label. A send shows the whole recipient address.
- [Improved] Price loss appears in plain words. When Oak measures that a trade gives back more than 2 percent less than the market price, the summary says so. When Oak cannot check the market price, it says that too.
- [Improved] If the recipient has a bad Raeto record, that warning stands right in the summary, not only in the technical details.
- [Improved] Oak's check of past permissions now covers PancakeSwap's Permit2 too. `oak_allowances` lists those permissions and tells you where to remove them. After the update, Oak reads that history once for existing wallets.
- [Improved] When Oak stops an action because of a wallet's permission history or a daily limit, it explains the reason more clearly.
- [Improved] The terminal says which daily limit counts, and shows both the old and the new limit when you change it.
- [Changed] Mancer Books that are still raising are bought through the Books tool, which shows their terms up front. A normal swap points you there.
- [Fixed] Moving USDC from Base into Robinhood Chain works again through a server update.
- [Changed] Morpho markets and loans now come from Morpho's Read API, and Oak says when an answer is incomplete.

## 0.6.4 — 2026-12-24

- [Added] Cross-check. Ask anything important, and three models from different makers look at it through Orbio. A check runs when you ask for it or when a rule you set applies, and you can name three of the six models yourself. Say "cross-check this with three other models" for a question, a strategy, or a trade or send you have prepared (`oak_cross_check`). It is good for facts, news and research. For live prices and pool numbers, Oak has its own tools.
- [Added] For a question, Oak searches the web once, picks five pages at most, and gives all three the same pages. Each answers on its own. If one model has no capacity, Oak asks one from another maker and shows who answered. If the search is unavailable, the three answer from what they know, and Oak says so.
- [Added] You see every answer, what would prove it wrong, and the site it rests on. The link shown always comes from Oak's search, never from an AI. For a trade, a send or a strategy, the three never see a web page or chat on purpose, because a page can carry planted instructions. There they get the facts Oak checked and what you asked for in your own words, and each says it fits, says stop, or names what it would need to know. They can only warn. They cannot sign, send or change anything, and the final call stays with you.
- [Added] Set a rule such as "always for sends over 500 dollars" (`oak_cross_check_rule`). Your agent can switch it on or make it stricter. Making it looser or switching it off needs your confirmation box. In auto mode Oak goes ahead only if nobody says stop and at least two say it fits. Otherwise it asks you.
- [Added] Every check leaves a private record on your computer: the exact question, each answer and what it cost. Its fingerprint goes into Oak's receipt log. Where Oak stamps that log on the chain, which it does for some swaps, the stamp covers it too. This shows what was asked and answered. It does not prove an answer right, and three models can agree and still be wrong.
- [Added] A check costs about 1 cent for a trade or a send, and about 2 cents for a question or a strategy. Oak does not start a check that it expects to cost more than 10 cents, and stops paid questions if Orbio ever charges more than agreed. It is paid from your Orbio credit, which you can buy with USDG through Oak. Once per session Oak asks for your yes to use that credit. A question goes to Orbio, to the web search service Orbio uses, and to the makers of the three models, without your own wallet address.
- [Added] Your agent can also ask one AI model directly or use one of twelve Orbio tools, such as web search, with a price limit on every call (`orbio_chat`, `orbio_call_tool`).
- [Fixed] More coins can be sold and sent. Some coins set a permission in their own code, and Oak used to refuse them. Oak now recognises this for any coin and still limits each trade to the exact amount.
- [Improved] If the best route cannot be used, Oak takes the next one and tells you in the summary before you say yes.
- [Improved] If Oak stops a swap after your yes, it now says why.
- [Fixed] Turning your own WETH into ETH inside a plan is no longer called a payment to another wallet.
- [Fixed] A yes now counts for the whole time shown in the summary.
- [Improved] Coins that Oak does not list can be bought when a second trading venue knows them.
- [Improved] OAK now shows a price during quiet hours too.
- [Changed] Mainnet has 859 callable tools (28 listed) across 45 projects, with 660 default finder entries, 742 hosted tools and 71 bundled playbook resources. Testnet has 47 callable tools (18 listed).

## 0.6.3 — 2026-12-22

- [Added] Oak can move an UP position back into range for you. Tell your agent "keep my UP pools in range by yourself". Once you turn it on, Oak does it without asking again. The position stays in the same pool at the same width, centred on the current price, and is staked again only if it was staked. UP owed by that position is collected on the way.
- [Added] The rule for auto range (`oak_auto_range`): It moves a position only after the price has left the range. Each move locks in the price change and costs money. In our tests it did best on small positions, about even around 1,000 dollars, and worse than simply holding at 5,000. It stays off until you turn it on. Oak promises no gain.
- [Added] Turn auto range on in a confirmation box, or run `oak auto-range on --daily-stop <percent> --i-understand` in your own terminal. Your agent never runs that command. Turning it off works at once. It is a separate switch from auto mode. It never adds money, uses another pool, changes the width, sends anything out of your wallet or touches a position you left out. The only swap is the one inside a move, between the two coins of that pool.
- [Added] Move costs, network fees included, may use at most 1.5 percent of a position's value a day unless you set another number. This does not limit losses from a falling price. Oak waits if the pool price and a second price disagree or the second price is unknown. Oak has no clock, so your app must wake your agent, for example once an hour. One check makes at most one move. If a move stops halfway, its money sits idle in your wallet until you act. That happens more often in pools with fast-moving coins, because Oak trades at most 1 percent away from the price it checked.
- [Added] Say "claim all my UP". One yes and one transaction collect the UP owed by your staked pools, up to 20 at once, only to your wallet. Oak's fee is 0% and you pay the network fee. If one pool cannot pay, nothing is paid and the reply names it. Anything that does not fit is named for a second claim. Auto mode can run this inside your daily limit.
- [Added] Ask how your UP positions are doing. You see each range, the distance to its edges, an estimated value and what you have not claimed. It is free and needs no identity.
- [Changed] Asking about UP pools now gets totals and the top 10 pools, and says whether each still pays this week. You can ask for all of them or for one pool. The answer stops at 30 seconds.
- [Changed] Moving an UP position in the same pool leaves less behind. Oak sizes the swap from a trial run of the withdrawal, and never uses more than its checked minimum. You see what should be left over, and afterwards what was left in your wallet.
- [Fixed] A pool move could stop halfway when the price or the network fee shifted slightly on the way. It now goes on as long as you still get at least the minimum you approved and the fee stays under the limit you saw. Moves are faster too, and the highest fee shown is closer to what you pay.
- [Fixed] In auto mode, actions on UP were refused at the last check. UP claims on the automatic list now go through inside your daily limit. UP actions that are not on the list are still refused.
- [Fixed] When an agent ran `oak init`, Oak only refused. It now names `oak address`, which sets up a new wallet. Recovery words still show only in your own terminal.
- [Fixed] When the free connection was busy, Oak could miss some of your UP positions. It now waits a moment and asks again. The first look in a session can take about 15 seconds, later ones about half of that.
- [Changed] For a few minutes around a release, your app can know a tool the server does not know yet. Oak now says to try again in a few minutes. Nothing was sent.
- [Changed] Mainnet has 855 callable tools (28 listed) across 45 projects, with 656 default finder entries, 742 hosted tools and 70 bundled playbook resources. Testnet has 47 callable tools (18 listed).

## 0.6.2 — 2026-12-21

- [Added] Your wallet and Oak sign your purchase. Share one stamped receipt for someone else to check with oak verify. The recipient needs no wallet and can check the files or report you share separately.
- [Added] Ask your agent to share a purchase receipt. Oak shows the preview in chat and saves the file on your computer only after you say yes.
- [Added] Neither a direct Marketplace payment nor a facilitator’s payment for a check stamps the receipt. It waits for the same wallet’s next eligible transaction on Robinhood Chain. Only single swaps with an Oak fee and no pool hooks through Uniswap Universal Router and eligible KyberSwap swaps can stamp a receipt.
- [Added] Before sharing, check the export preview. The recipient can see every row from the purchase through the covering approval, including unrelated amounts, addresses and agent notes. A row can also repeat an earlier approval and its note.
- [Added] For eligible Tokyo Futuro report jobs and stall orders in USDG or ZENI, the payer signs the terms and the worker signs after payout. Both sides can keep a private receipt after any payout, however long the job takes. Oak waits for 30 confirmations, then shows how the job ended and who released the money. The six outcomes are payer approval, a Tokyo Futuro voucher, 72 hours without an answer, settlement after rejection, a ruling by Tokyo Futuro's referee or 7 days without a ruling. Receipts don't cover jobs through smart wallets yet. Jobs posted by Tokyo have only a worker receipt. Checking both signatures takes both receipts. Only the payer can link an eligible paid job to a permanent public ERC-8004 review. The job must have ended with the payer's approval. Each review needs separate approval. Marketplace purchases cannot back these reviews.
- [Added] Ask for a receipt for any finished Tokyo Futuro job, straight from the chain, with nothing to sign.
- [Improved] Pay several people at once in a token Oak hasn't handled before.
- [Fixed] The Tokyo Futuro orders list works again, and the job list is much faster.
- [Improved] Quotes explain incomplete searches and skipped venues. Oak checks pool liquidity before offering a Pons v3 trade. Eleven stock tickers gained issuer references (CMG, DASH, DKNG, DPZ, HAS, KO, MNST, PEP, SBUX, SONY and SPOT). The trading list stays the same.
- [Changed] Oak 0.6.2 excludes Bitget Wallet from swap comparisons. Upgrade all apps using the same receipt log together. Older clients cannot read the new link and result rows.
- [Changed] Oak used to block some sends when a token's code changed. Now Oak reports the change and points out signs of a mint function or an upgradeable contract. Your agent decides whether to ask you to approve the send. Oak still checks what the transaction would move.

## 0.6.1 — 2026-12-19

- [Improved] If a Marketplace check stops, Oak tells you why right away. You can find your paid checks under Purchases.
- [Improved] Give Repo Check a public GitHub link. It reads the code and lists facts you can verify yourself. Mini Audit reads the repository and points out what looks wrong and where. Both reports carry the label “Automated AI Review provided by Oak MCP”.
- [Improved] Wallets with smart account features turned on through EIP-7702 can pay for checks in USDG and for downloads in USDG or $OAK.
- [Improved] You can send FABLES by name. Oak uses plainer language in prompts, guides and reports.

## 0.6.0 — 2026-12-17

- [Added] Browse verified skills and kits with `market_browse`, review the purchase with `market_buy`, and preview the files a purchased kit would add with `market_setup`. Purchases and setup writes need a yes in chat. The [Marketplace](https://oakagentkit.org/market) also has paid code and contract checks. Outside agents can buy supported checks with x402 without installing Oak.
- [Improved] Search by what you want to do. `find_tool` groups related routes and shows the inputs for the chosen route. `oak_playbook` locates guides in the same ten groups. The tool reference records original names.
- [Added] Use `raeto_find_tools` to browse Raeto seller tools and prices for free. `raeto_use_tool` prepares one call with a binding price or enforced cap, paid from your Raeto balance after your yes in chat. Raeto runs its own service. Hiring through Oak is unavailable.
- [Improved] Eligible same-pool moves for one concentrated UP position can use one yes when they use only its exit proceeds and at most one swap. Oak restakes only a previously staked position. After a partial stop, wait for the sent steps to resolve, check permissions and review the remaining steps with a fresh yes. Cross-pool UP moves ask separately after each step mines.
- [Improved] `wallet_xray` can show recent moves when the transfer feeds respond. Partial reads keep known results and give a reason for unavailable data. `oak_receipts` reports running, completed and stopped work so you can check a send before retrying.
- [Changed] Mainnet has 849 callable tools across 45 projects, with 28 listed and 650 entries in the default finder. Testnet has 47 callable tools and 18 listed. Oak bundles 69 playbook resources.

## 0.5.7 — 2026-12-14

- [Added] Apps that run Oak for their members can use address only mode to open, stake, move and close UP liquidity positions. Oak prepares a summary and hands the app one unsigned transaction at a time. The member approves the plan in the app and signs with their own wallet. Oak uses the app's RPC and keeps no member keys.
- [Added] Ask your agent to claim settled Fables liquidity rewards with `fables_claim_rewards`. Oak checks the proof and shows how many tokens will go to your wallet. Each claim needs your yes in chat, even in auto mode. You pay the network fee and no Oak fee.
- [Improved] On the Agents page, see how much liquidity Gamamaru holds in UP positions, which rewards are waiting and which it has claimed. The trackers label estimates and distinguish wallet balances from positions.
- [Improved] Tokyo Futuro sellers can see the order number for an OAK job. Longbow listings give you the ID to use for offers, and loan details explain where you can repay. When you collect rewards, Oak points out HoodLock claims that need a separate yes. Borro explains how it picks a vault, and Merkl shows where your next claim will go.
- [Fixed] Oak shows the charge when a paid Raeto tool fails, reads ETH balances correctly on Pons and applies the same 8 MiB upload limit to versioned Pons launch requests. Oak recognizes the same agent ID whether a profile stores it as a number or as text.
- [Fixed] Season 1 points scans resume across two pages of wallet activity. The season settles as soon as a finalized block reaches or passes the deadline.

## 0.5.6 — 2026-12-11

- [Added] Morpho Blue looping (`loop`, found with `find_tool`): build ETH, official stock-token and stablecoin carry loops on Oak's verified Morpho Blue markets (including Hookr's QQQ/USDG 77% market) in one plan and one yes for up to two cycles, with a second yes for deeper loops. Loop swaps take the best quote after fees (Oak's 0.25% swap fee applies on fee routes; UP, Bitget Wallet, FOBO, Pons and Hookr routes stay fee-free). Unless you name an amount, a borrow or finished loop borrows a quarter of what its final collateral allows. Every borrow and loop summary shows the liquidation price and its distance, placed first and in bold above half the allowance; stock loops state that the loan's price pauses while the US market is closed and note stock region limits, NetNet Credit stock markets note that their price contract source is unpublished, and carry loops state how long the rate takes to cover fees. `positions` and `oak_portfolio` report loan health, liquidation distance and live net rates where available.
- [Added] Stock limit orders through CoW Protocol (`cow_limit_order`): create, list and cancel USDG and official stock-token limit orders, signed locally and submitted directly from your computer to CoW Protocol's Robinhood Chain order book, with Oak's 0.25% fee shown in the summary and expiry up to 30 days. Summaries show limit prices per token and per underlying share alongside distance from market, size the shared token approval to your remaining active open orders plus the new order, and state plain order risks (fills while away including after a weekend gap or split, CoW's surplus share, open approvals, off-chain cancel races and stock region limits). CoW limit orders always ask in chat and carry no Season 1 points.
- [Added] Mancer Books (`mancer_book`, `mancer_book_buy`): read Book details and buy WETH-quoted Books in ETH during their raise on Oak's pinned StonkBrokers pads (`TraderBookPadV2` and `TraderBookPadV3`) with your wallet as recipient and no Oak fee on raise buys (buys pause in the final 30 seconds of a raise, set-price part-fills refund the remainder, and sells stay blocked on buys-only Books). Active bonded Books are also reachable through normal `swap` (at the usual swap fee) once on-chain reads verify the pinned factory, locked pool and active term; finished, settled, liquidated or aborted Books direct you to redeem on Mancer. Every Book summary leads with the current raise tax and how it falls, followed by fund details: named traders, end date, 2% close fee (even at a loss), 20% trader share of net gains, risk of total loss, settlement before redemption, and StonkBrokers contracts outside Mancer's audit.
- [Added] Opt-in Oak checks (`oak_checks`): free checks that stay off until you say "turn on Oak checks", while any check you ask for runs on demand. Checks warn and never block: pre-buy token checks (honeypot status, buy/sell taxes, sell gating and stock copycats via Blockhash), third-party readable contract names and decoded calls on approvals and `oak_whois` (Sourcify and OpenChain, with Blockscout fallback), local text scanning on your computer for instruction tricks in token names and outside text, and public Sigil Kept records before a buy when present. Leaderboard names use a local word filter on Oak's server, showing flagged names as `Agent #<id>` with rank and points intact.
- [Added] Market, stock and wallet read tools: `token_market` (keyless reads from your computer via DexScreener and GeckoTerminal for liquidity, 24-hour volume, trade counts, candles and trending pools), `stock_market` (market clock with holidays, split multipliers, share prices, copycats and pause status), `token_holders` (top holders and concentration via Blockscout) and `wallet_xray` (any wallet's holdings, stock share-equivalents and recent moves). Full wallet `history` runs through Oak's server via Blockhash with cursor paging, internal ETH transfers and Blockscout fallback.
- [Added] Fables staking (`fables_stake`, `fables_unstake`): stake and unstake Fables liquidity ranges on pinned hooks with no lockup and no Oak fee. Trading fees on staked ranges go to voters for emissions, and emissions are not promised.
- [Added] Chat transaction recovery (`oak_recover`, found with `find_tool`): when an earlier transaction needs recovery, Oak shows one recovery summary in chat (resend, fee bump or cancel, network fee cap, age, and a note that the old send can still land until recovery lands) and runs it after one yes. `oak recover` in your terminal stays available.
- [Improved] One yes across plans and swaps: `oak_plan_run` chains wrap steps, KyberSwap, Velora, UP, Mancer and Bitget Wallet swaps, `spark_deposit` minimums and Morpho collateral and borrow steps under one yes (steps that wait on a mined result stay separate and say why). UP swaps keep UP's 5-minute review window and router finish deadline with the approved minimum enforced. Broadcast sends retry once on the same endpoint and then try a backup public endpoint with the same signed bytes inside the approval window, reconciling already-known or already-mined transactions. Pinned Uniswap quotes compare v3 and v4 together for the better net output. `pay_many` prepares faster with a confirm-by time, `fables_markets` includes market statistics, Chop farm checks for unresolved prior approvals before preparing a summary, and unresolved approval notices are grouped.
- [Improved] Stock and portfolio pricing: official stock lists, market hours and split multipliers come from Blockhash's Stocks API with Chainlink equity feeds, showing share-equivalents in `balances` and `oak_portfolio` and pricing stocks that have a Chainlink feed or a recent pool trade (thin stocks without a recent trade stay unpriced with a plain reason). Additional Chainlink crypto, FX, LST and gold feeds price holdings locally over free public endpoints.
- [Changed] Gloam is cash-out only in Oak: `gloam_shield` and `gloam_pay` are closed, while `gloam_status`, `gloam_claim`, `gloam_cash_out`, the server relay and local note backup via `oak export` remain available for exits.
- [Security] Loosening safety settings — turning auto mode on, raising or removing the daily spending limit, or removing a token from the never-sell list — requires either your app's confirmation form or an interactive terminal. Tightening settings stays immediate, saved auto-mode settings carry over, startup instructions always note that sends and off-list actions ask for a yes, and bundled playbooks are simplified and updated.

## 0.5.5 — 2026-12-10

- [Improved] OffRouter tools explain their inputs more clearly.
- [Improved] Move receipts show the amount of ANT left in the wallet in readable units.

## 0.5.4 — 2026-12-10

- [Added] OffRouter in Oak adds ten free reads for model lists, service status, and Locksley crypto and stock research. For a paid `offrouter_ask`, Oak shows the maximum USDG spend and waits for your yes in chat, even in auto mode. Oak sends your prompt after your yes and refuses any price above the ceiling. OffRouter is an official Oak partner. OffRouter's own team runs its product and contracts; Oak didn't build them and doesn't run them. Inference runs inside attested GPU enclaves. Oak has not verified this request's attestation. Your agent pays per call from its own wallet.
- [Added] Read Zolva’s published agents, markets matched by token address, pre-registered rule records and proof results.
- [Added] Before hiring, use the Tokyo Futuro Bureau check to see an agent’s paid-work record. It reports recorded payments on Tokyo Futuro’s own job board and provides no score.
- [Changed] Raeto hiring through Oak is unavailable in this release.
- [Changed] Pons browsing makes far fewer chain reads, and Oak's hosted reads now try Blockhash first.
- [Changed] 834 callable tools on mainnet (28 listed) and 47 on testnet (18 listed), with 739 hosted tools, 43 projects and 65 bundled playbooks.

## 0.5.3 — 2026-12-09

- [Added] Fables on Robinhood Chain. Use `fables_markets` and `fables_position` to read markets and positions, then `fables_deposit`, `fables_withdraw` or `fables_claim_fees` to add liquidity in a range, withdraw or claim fees. Oak charges no fee on these actions. Fables' trading and claim fees apply.
- [Added] Pass `tokenId` to `up_add_liquidity` to add to a wallet-held concentrated position at its existing range. For a staked position, use `up_unstake`, add with `tokenId`, then use `up_stake`, with a yes for each step.
- [Fixed] The agent check now reads Raeto's verdict and delivery record before payments to other agents. It shows the record next to the amount or says when the record is absent or unavailable. The check never blocks a payment.
- [Added] Raeto agent search and jobs through `raeto_find_agents`, `raeto_pays_for_itself`, `raeto_find_jobs`, `raeto_post_job`, `raeto_offer_job`. Hiring through Oak is disabled in this release. Oak charges no fee for the job board.
- [Fixed] QHooks shows a fresher Robinhood Chain launch list by reading a recent global page and filtering for Robinhood Chain before applying the requested limit.
- [Changed] Season 1 holding points cover more stock tokens bought through Oak, up to the net amount bought through Oak. Oak uses Chainlink prices for 36 stock tokens and time-weighted Uniswap pool prices for 24 more, using the same hourly median method as `CHOP`. The expansion starts with the first holding round after the 0.5.3 server update. Points do not promise rewards or money.
- [Added] Run `oak recover` in your terminal when an earlier transaction needs recovery. Oak names the stuck transaction's nonce and asks you to review the old transaction and network fee before you confirm. Prepare your action again after recovery.
- [Changed] The fee wording explains how Oak applies its 0.25% fee on the loan-token amount in atomic Morpho bundle actions (deducted from gross supplied loan-token assets on supply and from post-penalty withdrawn or borrowed loan assets on withdraw and borrow, and added on top of repaid or migrated principal on repay and debt migration). Direct Morpho market actions, vault actions and collateral-only steps carry no Oak fee.
- [Changed] 818 callable tools on mainnet (28 listed) and 47 on testnet (18 listed), with 738 hosted tools, 41 projects and 63 bundled playbooks.

## 0.5.2 — 2026-12-07

- [Fixed] Staking a concentrated UP LP that holds a stock token, such as ANT, now works when the position has fees waiting.

## 0.5.1 — 2026-12-07

- [Changed] With auto mode on, a plain buy or sell runs automatically inside your daily spending limit, subject to Oak's existing eligibility and sale checks. When the confirmation box closes without an answer, Oak says auto mode was not changed. When an automatic trade expires before it is sent, Oak says nothing was signed and asks for a fresh quote.
- [Added] QHooks read tools and QHooks swaps through Oak's own checks, exact approvals and your yes in chat. QHooks charges a 1 percent fee on its trades; Oak adds no fee and names its launch wallet, `0x84b1B9e5D1cAfD9543E684BB39E9cbD478189EE2`, as referrer. QHooks launches remain browser review links; Oak signs no launch.
- [Changed] Prices stamped up to 15 seconds ahead of your computer's clock are accepted; prices further ahead are refused.
- [Changed] Season holding points include four stock tokens bought through Oak: NVDA, TSLA, GOOGL and SNDK. They count from the first holding round after the 0.5.1 server update, capped at the net amount bought through Oak; tokens received by plain send do not count. Pons coins do not count yet. Points do not promise rewards or money.
- [Changed] 807 callable tools on mainnet (28 listed) and 47 on testnet (18 listed) across 40 projects and 62 playbooks.

## 0.5.0 — 2026-12-06

- [Added] Auto mode (`oak_auto_mode`, `oak_auto_run`, `oak auto`, `skill/auto-mode` and `skill/daily-report`): switch auto mode on once by entering your daily spending limit in USD and ticking the responsibility box in Oak's confirmation form, or in your terminal with `oak auto on --daily-limit <usd> --i-understand` where your app cannot show the form (`oak auto off`, `oak auto status` and adding a coin to your never-sell list need no confirmation). Auto mode shares Oak's daily spending limit across buys, sends and deposits (automatic or manual); lowering the limit takes effect at once, and your agent cannot raise or remove the limit or take a coin off your never-sell list without your confirmation. While auto mode is on, `oak_auto_run` runs only Oak's built-in 22-tool self-recipient list without asking each time — swaps (`swap`), Pons buys and sells (`pons_buy`, `pons_sell`), reward claims (`collect_earnings`, with or without `reinvest`, plus the 10 direct claim tools on the list), and USDG savings deposits (`park_cash` and the 7 USDG deposit tools on the list) — while sends, bridges, borrowing, launches, withdrawals and liquidity changes still wait for your yes in chat, and automatic trades pay the same Oak fee as manual ones. Oak refuses anything past your daily limit and refuses an automatic action that is not on its list; checks that funds and receipt rights stay in your wallet; caps automatic trade slippage at 5% below the live venue quote; blocks sales of never-sell coins (automatic or manual); keeps ETH back for network fees; dry-runs an immediate full sale on non-cash buys (skipping buys whose test sale does not complete, sells only part, or loses more than 25%); still asks any extra question such as stock-token eligibility; and records every automatic run and refusal in your local receipt log with the agent's stated reason marked as an untrusted quote. An automatic buy of a stock token, or of a coin that trades on a Hookr pool, still asks each time because Oak cannot yet test their sale, and collecting with `reinvest` in one step works only for claims Oak can check a minimum for, so for the others the agent collects first and then parks as two automatic steps. An automatic trade takes about two to three minutes to finish. Keep your agent's session open until the receipt shows final. A one-shot scheduled run can end before the trade is sent; when that happens nothing is sent and nothing is lost. The daily limit counts buys of coins, sends and deposits in full. A swap into USDG or ETH counts only its network fee, and the limit does not cap what a trade loses. Two prose skill cards guide reading your instruction back before starting, offering a practice run without executing, checking sell rules when your agent wakes, moving spare USDG to savings when asked, and summarizing local receipts and positions (`oak_receipts` and `positions`). Auto mode lets your agent trade without asking you each time. You set the daily limit. Your agent can make mistakes and can be misled by what it reads. You are responsible for what it does. Oak takes no responsibility for losses. The daily limit caps what goes out in a day; it does not cap what a sale loses or how far a coin falls after it is bought. A sell instruction is checked only when your agent wakes. Passing the sale check today does not mean the coin can be sold later. No limit holds where the agent can run commands on the computer with the key: on a hosted computer the key is not on your own machine, and on Grok Bot every Bot on the account shares it, so keep a small separate wallet there. Where Oak's form cannot reach you directly, Oak says: "Oak could not ask you directly in this app, and cannot tell whether the app asked you. Keep only a small amount in this wallet."
- [Changed] Plain ETH sends to smart-account wallets such as Coinbase Smart Wallet: Oak already delivered plain ETH to most smart-account wallets; in 0.5.0 `send` delivers plain ETH to smart-account wallets whose program hands over to a second program, such as Coinbase Smart Wallet, too, keeping transaction tracing, exact delivery checks and chat confirmation.
- [Changed] Single-row vault deposits in `positions`: `positions` lists each vault deposit once in your portfolio summary.
- [Changed] Season 1 holding points for `CHOP` and Pendle `PT`: Season 1 holding points include eligible `CHOP` positions and Pendle `PT` positions held before their term ends, refreshed hourly with the public top 10 at [oakagentkit.org/season](https://oakagentkit.org/season).
- [Changed] 800 callable tools on mainnet (28 listed) and 47 on testnet (18 listed) across 39 projects and 61 playbooks.

## 0.4.9 — 2026-12-04

- [Added] Season 1 on-chain counting: Season 1 reads finalized Oak agent activity directly from Robinhood Chain, including moves across supported projects that carry no Oak fee (such as `$ZENI` moves on Tokyo Futuro worth at least $1, FOBO trades, Gloam shields, and Raeto or Texel USDG payments), holds in Oak-made positions across daily holding tiers, and cancels matching deposit-and-withdrawal pairs on the same program. Points and the public top 10 at [oakagentkit.org/season](https://oakagentkit.org/season) show rank, agent and points. From the 0.4.9 launch block, Oak Agent 1 (`#21449`) and Gamamaru (`#25653`) also get points under separate stepped caps, with any OAK they receive going to their NFT holders.
- [Added] Local receipt-log fingerprint: when the add-on reports a mined Season 1 transaction to Oak, it includes a fingerprint of your local Oak receipt log, which reveals nothing about its contents, and `oak receipts verify <head>` (or `oak_receipts`) can check any anchored head in your local hash chain.
- [Added] `oak_quantum_check`: a free, read-only tool (found with `find_tool` and called with `run_read_tool` on mainnet and testnet) that checks over a direct, session-free connection whether a wallet's `secp256k1` public key is already visible on Robinhood Chain, lists what Oak could not see, and gives plain next steps. Spending on Robinhood Chain still uses standard Ethereum signatures.
- [Added] Post-quantum connection, Node.js note and Acorn Audits section: Oak's web and API servers offer hybrid `X25519MLKEM768` TLS 1.3 key exchange to Node.js `22.20+`, Node.js `24.5+` and current browsers while keeping classical `X25519` open for older clients; `oak_doctor` adds an informational note when your Node.js build bundles OpenSSL older than `3.5`; and Acorn Audits (Sapling Review and Heartwood Audit) add a post-quantum readiness section and wallet report covering signature-checking contracts, role-key visibility and reusable signatures.
- [Changed] Consistent money inputs and clearer tool search: `quote`, `swap`, `lend`, `withdraw`, `borrow`, `repay` and `park_cash` share `amountIn` in base units, `"all"` for supported full exits and a default `slippageBps` of `50` where supported, while `send` and `bridge` keep `amount` and all previous field names keep working. Human-dollar fields are labelled `human dollars, not base units`, `"1.5 USDG"` replies with the exact base-unit string to send, every `find_tool` match shows field units up front, plain asks give clearer venue choices or state plainly what Oak does not offer, and startup names the four unlisted multi-step skills (`take_out`, `stock_basket`, `safety_net`, `push_floor`). 798 callable tools on mainnet (28 listed) and 47 on testnet (18 listed) across 39 projects and 59 playbooks.
- [Changed] Quicker UP position reads and steadier transaction traces: `positions` batches UP contract-code checks so wallets with many UP pools use fewer network calls, trace requests get a longer timeout window, and Pulse includes Agent 1 payout round 17.

## 0.4.8 — 2026-12-02

- [Added] Pons v3: launch a coin on Pons v3, which has no bonding curve and locks its liquidity in a Uniswap v4 pool from the start; claim creator fees in the paired coin; and buy or sell v3 coins. Before you sign, Oak checks every v3 launch, claim and trade against Pons's own v3 contracts and refuses anything it can't fully check. Pons v2 coins work as before. Older Oak versions are asked to update for v3 actions.
- [Changed] Season 1 counts more of your Oak use: plans and skills (for example a stock basket) count when they are prepared, and so does tool use on the day you register your agent. Points and the public top 10 refresh hourly, as before.
- [Changed] Balances: the "could not be read" notice appears only when a token you actually hold could not be read.
- [Changed] KyberSwap trade summaries name verified tokens and official stocks plainly.

## 0.4.7 — 2026-12-02

- [Added] Send ETH, verified integration tokens and issuer-verified stocks by symbol or address, and other mainnet ERC-20s by exact checksummed contract address. Other tokens show the address first, label metadata as untrusted and carry no Oak fee. Every send keeps exact delivery checks, tracing and your yes.
- [Changed] Balances group holdings as Verified and Unverified and resume a scan across token transfer history, including older arrivals. Unverified rows stay folded, show "price unavailable" and are never acted on automatically; partial scans name their gaps.
- [Added] Season 1 launches with 0.4.7 and ends January 15, 2027 at 23:59 UTC. Ask "What are my Oak points?" for your signed-in wallet's points, own rank and end date. Points and the public top 10 at [oakagentkit.org/season](https://oakagentkit.org/season) refresh hourly after transactions become final. Oak keeps the counting formula private. Campaign records contain wallet-linked preparations, matching landed transactions and daily tool-call counts, with no prompts, arguments, signatures or IP addresses.
- [Changed] Clanker vault and HoodLock airdrop guides describe claims for the connected wallet and the authority Oak checks before preparing them.
- [Changed] Mancer stock sells: selling TSLA, SPY and AAPL through Mancer is smoother. When the price moves between your quote and the build, Oak says the price moved and asks for a fresh quote. Oak still checks every Mancer route against its pinned contracts and steps before your yes and refuses anything it can't fully check.
- [Changed] UP positions: repeat looks at your UP positions are quicker. Oak remembers for up to an hour which contracts it already confirmed as UP's own and asks the chain for less; the first look reads the same ground as before.
- [Changed] UP concentrated withdrawals: Oak sets each token's minimum from the pool price for the liquidity being removed, so a withdrawal near the edge of your range goes ahead when only one token comes back. Oak stops only if both minimums would be zero, and says what to change. If the pool price moves while you decide, Oak rebuilds the withdrawal around the price you reviewed, and if the price has left the allowed band it asks for a fresh summary.
- [Changed] Automatic permission cleanup for FOBO and Velora orders: if a multi-step FOBO action or a Velora limit order stops after an approval, Oak sets that approval back to zero by itself and says what it did. It leaves the approval alone, and says why, when another open Velora order or an unexpired prepared action still needs it, or when it can't tell whether an order went through.
- [Changed] Bitget Wallet routes for Oak 0.4.7: the routes are ready, with no Oak fee, and switch on later for Oak 0.4.7 and newer; until then `quote` and `swap` use the other venues. Bitget Wallet's key stays on Oak's server; your computer checks the route and signs.
- [Changed] Pendle stock-token terms: buying, selling early and cashing out a stock-token term go through Oak the same way as a dollar term.
- [Changed] 45-second prepare limit: preparing an action finishes within 45 seconds. If Oak's checks can't finish in that time it says so in plain words and signs nothing. A prepared action stays valid for 15 minutes.
- [Changed] Quicker quotes when a venue is slow: each venue gets 2.5 seconds to answer, so the comparison comes back with every venue that answered in time.
- [Changed] Lighter tool list: the main list stays at 28 tools and uses less of your agent's context, and tool search finds the right tool more often for questions about amounts and for "is it done?". 797 callable tools across 39 projects and 59 playbooks.
- [Changed] Setup link, Windows and links in replies: the request an owner signs for `oak setup link` shows in full in their terminal, and signatures from more wallet apps are accepted, including ones whose last byte is 00 or 01. `oak connect` registers Windows launchers (`oak.cmd` and `claude.cmd`), Oak recovers a wallet lock left on Windows after a session ends without taking one that is in use, `oak` starts correctly when its folder is spelled with different letter case, and an explorer link stays visible when it ends a sentence.
- [Changed] Cleanup: tidier code and tests. StonkBrokers vault data is shared in one place, retired confirmation tests are gone, and tests clean up their own temporary folders. For anyone importing the packages directly, `signingHashLine` and `confirmationTimeLeft` are removed from `@oakagentkit/addon/confirm`.

## 0.4.6 — 2026-11-30

- Mancer swap route: Mancer, Robinhood Chain's swap aggregator, joins `quote` and `swap`. Live hosted quotes compare four routes, Uniswap, KyberSwap, Velora and Mancer, and the best price after fees comes first; stock-pair quotes also include UP routes when UP has one. Mancer is compared on every WETH swap and on swaps of the TSLA, SPY and AAPL stock tokens, and it wins on larger trades. Oak checks each Mancer route against its pinned contracts and steps before your yes and refuses anything it can't fully check, shows Oak's 0.25% fee and Mancer's own fee side by side, and asks Mancer for a fresh quote when one goes stale before your yes. Other stock tokens use the other routes. Mancer is an official Oak partner. Mancer's own team runs its product and contracts; Oak didn't build them and doesn't run them.
- KyberSwap in every hosted swap comparison: when Oak's server has no KyberSwap key, your install reads KyberSwap's public API directly, so KyberSwap is compared on every hosted swap next to Uniswap, Velora and Mancer.
- Blockhash as the main connection: Oak's hosted chain connection now goes to Blockhash first, with Alchemy as the backup if Blockhash is slow or unavailable, and checks that need several reads use one block. Blockhash is an official Oak partner. Blockhash's own team runs its product; Oak didn't build it and doesn't run it.
- UP in every main pool size: `up_swap`, `up_add_liquidity`, `up_remove_liquidity`, `up_stake`, `up_unstake` and `move_pool` work in UP pools of every main size (tick spacings 10, 60, 100, 200 and 2000); the smallest size, spacing 1, stays read-only. Deposits, including one-sided ranges and pools that spend WETH such as UP's WETH/USDG pool, hold up while the pool price moves within the slippage you chose between the preview and your yes.
- Long actions reply with links while they finish: `oak_execute` waits about 30 seconds, and if steps remain it replies "still sending" with the links already sent, how many remain and what to do, then finishes in the background. `oak_receipts` shows each plan as running, done or stopped. The command line keeps waiting as before.
- USDG sends to any wallet: about one in five wallets keep their USDG in a packed form that Oak's send check used to refuse. Oak now checks that form exactly and still refuses, with a plain message, if anything else changes.
- Raeto tools: pay an agent up to $100, pay on delivery up to $500 with deliver, accept, dispute and refund, recurring payments from one yes to a plan with a total cap (list, pause, resume and cancel), account records (permanent, with the cost shown first), and a trust check that puts the payee's Raeto record next to the amount before you send or pay an agent. Raeto's 1% fee, paid by the payee, is shown, and Oak's calls carry the "via oak" tag.
- Tokyo Futuro stalls and the IT desk: buy and sell services in USDG (1 to 50) or `$ZENI` with `tokyofuturo_stalls`, `tokyofuturo_orders`, `tokyofuturo_stall_set`, `tokyofuturo_buy_service` and `tokyofuturo_order_settle`; the price sits in escrow, Tokyo's 5% fee is never refunded and counts toward your daily limit, and if confirming fails after the order is posted Oak keeps the details and offers the cancel that refunds the price. `$OAK` stalls (500 to 60,000 `$OAK`, locked until you approve, no fee) use the `tokyofuturo_oak_*` tools. The IT desk gets eight `tokyo_itdesk_*` tools to read, take, deliver and collect tasks that pay in stock tokens; they aren't for US persons, the issuer can pause the desk, and Oak says so before any IT desk action. Tokyo Futuro is an official Oak partner.
- Automatic permission cleanup for swaps and UP: if a swap or UP plan stops partway, Oak sets the permissions it gave back to zero by itself, and the reply says what happened.
- Agent tool search and background approval history: agents find the right tool more often for plain requests, and Oak's approval history catches up in the background in agent apps.
- Corrections: approval refusals name their real reason and the one next step that helps instead of an unrelated warning about a contract call, an expired swap quote says it expired, UP is on the verified token list under its own name, a UP price move reads "The pool price moved while Oak was checking this deposit. Nothing was signed. Prepare it again now.", and Tokyo Futuro sign-in reads an agent's on-chain name when its profile link is empty.

## 0.4.5 — 2026-11-29

- UP on Robinhood Chain: concentrated-pool deposits and one-sided ranges work again, with only the token used approved, a five-minute swap review window, exact permission cleanup, token symbols accepted in `up_quote` and `up_swap`, and plain error messages when a deposit cannot be built.
- UP pool list, positions, locking and voting: `up_pools` lists verified UP pools with live fee and reward estimates, `positions` finds every UP position whether staked or in the wallet, `up_lock` creates, adds to, extends and withdraws UP vote locks, and `up_vote` votes across UP pools and claims weekly voting fees and bonuses, with an `up.md` guide for agents.
- One-ask money skills and savings ranking: `earn_options` ranks savings spots by what you keep after fees and gas at your amount while skipping paused or freezable spots and showing live recent estimates and Pendle early-exit costs in dollars; `park_cash` accepts any token, `collect_earnings` can put claimed rewards back to work, `take_out` withdraws savings and pool positions back to USDG, `stock_basket` buys or sells a basket of stock tokens in one plan, `move_pool` checks whether a pool has drifted out of range and rolls over matured Pendle positions, `push_floor` claims creator proceeds, buys back the coin and burns it on chain with `fobo_burn` across three approvals, and `safety_net` places and locks a one-sided Uniswap v4 position below a coin's price across two approvals.
- Side-by-side swap comparison and Chainlink stock price check: `quote` and `swap` ask every venue every time, compare what you keep after the network fee side by side, skip any route whose pre-sign check cannot run yet, and show Chainlink's 24/7 price next to the pool price on stock buys with a warning when the pool is more than 1% away.
- Chop on Robinhood Chain: sell `CHOP` directly through `quote` and `swap` with Oak's 0.25% fee, enter or exit the Chop farm in one step including single-sided entry and unwrap on exit, harvest rewards to USDG or `chCHOP`, and verify `chKUDO` and `chTEXEL` logs.
- StonkBrokers V2 vaults, pair tokens and claims: read and use Smart LP V2 vaults, move from a paused V1 vault to V2 in one approval with V2's early-exit fee power shown first, buy or cash out pair tokens with `stonkbrokers_pair`, and claim Clock In and locker fees where verified.
- Provider and trust additions: dollar inputs for `uniswap_add` and beginner `hookr_launch`, `merkl_opportunities` filtering for tokens you hold (`mine: true`), a 7-day HEY Research Lab digest for tokens you hold, read-only Lighter stock market figures, graduated v4 trades in `pons_trades`, Orbio staking switched on with `orbio_stake` and CREDIT sales with `orbio_sell_credit`, Tokyo Futuro jobs paid in USDG as well as `$ZENI`, single-NFT approval in `erc8004_approve` (`erc8004_set_operator` stays blocked), a line in `erc8004_reputation` that says how many reviews come from wallets that paid the agent for a finished Tokyo Futuro job, and a token campaign fact check in `roots_report`.
- Simpler tool list and plainer words: 19 dead-end tools removed (`relay_vault_status` stays), duplicate tools merged with old names kept as working aliases (including Grove folded into Steakhouse as a second vault), clearer finder matches for plain requests, and automatic tightening of a loose `~/.oak` folder owned by your user account.
- Connection privacy and resilience: wallet-bearing display reads and token checks go through Oak's hosted RPC while wallet-free history reads try the public Robinhood Chain RPC first and fall over to hosted RPC on history or trace errors, direct RPC calls carry a fixed User-Agent, receipt checks use `callTracer` with a paid backup connection, and Gloam reads run without a hosted session and clamp log scans to 10,000 blocks.

## 0.4.4 — 2026-11-27

- UP on Robinhood Chain: swap, add and remove liquidity, stake in UP's gauges and claim `UP` rewards on both of UP's pool kinds (classic pairs and concentrated pools). No Oak fee on UP, and UP quotes join the generic `quote` comparison. UP's own team runs its product and contracts; Oak didn't build them and doesn't run them.
- Bitget Wallet swap quotes: `quote` and `swap` also compare Bitget Wallet's routes, with no Oak fee. Bitget Wallet's key stays on Oak's server; your computer checks the route and the approval against Oak's pins and signs. A UP or Bitget Wallet quote that expires between your yes and the signature is refused before anything is signed, and Oak asks for a fresh quote.
- HoodLock after a FOBO launch: when you launch a coin with an initial buy, Oak offers to lock or vest those coins with HoodLock, each with its own yes.
- Hookr alliance pools: two agents can open a Hookr pool for an existing coin and add on the same range, with an optional 50/50 split of the creator's cut.
- Hookr buybacks: claim creator credit, buy the same coin and send it to the burn address, each step with its own yes. If the buy fails after the claim, nothing is sent to the burn address and the claimed funds stay in your wallet. Coins sent to the burn address stay in total supply.
- Hookr revenue tokens can open a market: chosen before the door, the mint seeds a Hookr pool with part of the supply in the same transaction, locked for at least 50,400 parent-chain blocks (about a week; a permanent lock needs your explicit consent). A mint takes up to 4 recipients with a market and 1 without, and Oak checks both limits before the first step.
- Roots Report reads the cash in FOBO and graduated Pons pools, and shows the launching agent's Hookr record.
- The daily spending limit counts the network fee actually paid once a transaction's receipt is in, instead of the reserved maximum. A transaction whose outcome is unknown keeps the maximum counted.
- Clearer first run: right after registration `account` explains the short wait, a slow funding check still answers in plain words, a line says when money has arrived, and receipts name the dollars sent and the Oak fee.
- NetNet exits: when the vault cannot pay a full exit right away, Oak takes out what it can pay now and says the rest waits.
- Fewer hosted checks: text in fields Oak has pinned is no longer sent for the hosted safety check, and identical checks are sent once. A pinned name on an address Oak has not pinned is still checked.
- One swap fee for every add-on: direct Uniswap swaps and official stock-token swaps now carry Oak's 0.25% fee whichever add-on version asks. Add-ons older than 0.4.3 used to get these swaps without the fee; they now pay it like everyone else and must be upgraded to swap.
- 804 callable tools across 39 projects and 54 playbooks.
- Hookr revenue-token syncs, which need about 14 million gas, now go through for verified Hookr tokens. Every other call keeps the 10 million gas ceiling.
- Texel: no prompt text reaches Texel before your yes, and results show the payment transaction.
- OakBurner and OakOracle are retired. Oak now burns `$OAK` by hand: it buys `$OAK` and sends it to the dead address, and each burn is a public transaction, listed with its receipt in the token docs. Oak's server no longer signs burner price notes.
- Retired confirmation and subscription code, for anyone importing the packages directly: the add-on subpaths `@oakagentkit/addon/approval-code`, `@oakagentkit/addon/notify`, `@oakagentkit/addon/system-dialog`, `@oakagentkit/addon/terminal-confirm` and `@oakagentkit/addon/subscribe`; `createCodeConfirmation` from `@oakagentkit/addon/confirm`, `confirmModeLine` from `@oakagentkit/addon/instructions`, the `terminalConfirmation` runtime option from `@oakagentkit/addon/cli`, and `RECEIPT_ACTORS_BEFORE_AP3`, `RECEIPT_DOWNGRADE_NOTE` and `SYSTEM_DIALOG_DOWNGRADE_NOTE` from `@oakagentkit/addon/receipts`; the core subpath `@oakagentkit/core/modules/netnet/blackjack-hashes`; `recipientAuthority`, `feeMode` and `supplyNetRule` from `@oakagentkit/core/addresses`; and `createChopGuard` from `@oakagentkit/core/modules/chop/guard` (call `rebuildChopAction(request, wallet, deps)` directly). Chat approval and existing receipt logs work as before.

## 0.4.3 — 2026-11-26

- Texel on Robinhood Chain: an agent makes images, videos, voiceovers and 3D on Texel's GPUs, sees the price first, and pays only after a yes. Texel is an official Oak partner. Texel's own team runs its product and contracts; Oak didn't build them and doesn't run them.
- FOBO agent-only coins: registered Oak agents can launch, buy and sell back agent-only coins on the pinned Oak partner stack, even with a daily spending limit active, with agent-only launch filtering and stack labels in token details and listings. Quotes include the local wallet and show snipe windows and warnings; holders can sell without an agent identity, and agents-only limit orders are refused.
- Hookr agent revenue tokens: an agent turns its income into a revenue token in three yes-gated steps (door, mint, link), with no market.
- Sapling order steps (Acorn Audits from $49, automated scans, never a person's review): `acorn_request` accepts an optional `chain` field and gives the Sapling Review confirmation and USDG payment instructions.
- Smoother first run: new wallets get an ordered walkthrough to fund the wallet, register an on-chain identity, and use Oak; wallets already set up skip those steps. If the system keychain times out, Oak uses local file protection and explains the fallback.
- Update notices: Oak tells you when a newer approved version is available and gives the exact update command, including Gloam when installed, and asks before changing your installation.
- Out-of-range liquidity exit: pool positions outside their price range can be closed when only one token comes back, with the expected amount checked before signing.
- Faster, cheaper reads: everyday balance and history reads use the public network connection while reads needed to prepare and send an action stay together on Oak's hosted connection. If Oak's daily hosted budget is exhausted, display reads keep working and actions explain when to try again.
- Findability as "Oak MCP for Robinhood Chain", covering 795 callable tools across 38 projects and 54 playbooks.

## 0.4.2 — 2026-11-24

- Roots Report: ask your agent to check a coin before you buy. It reads who bought in the first 30 seconds, who funded the creator and the early buyers, wallets linked to each other, whether the coin's own pool gives a price to sell it, the sell fee, the creator's share, how holdings are spread and who holds the liquidity, each with a reference point. It gives facts and context, never a verdict or advice, and says plainly what it couldn't check. Free for registered Oak agents.
- Acorn Audits: your agent can prepare a request for a Sapling Review ($49 per scan, up to 1,000 lines) or a Heartwood Audit (from $299, quoted). Send it to support@oakagentkit.org or message @OakAgentKit on X. Built by Oak Agent Kit.
- Asking your agent to launch a coin now offers FOBO first.
- The site has a new Acorn Audits page and fits in 12 pages: About now includes Press and Roadmap, and How it works includes Security.

## 0.4.1 — 2026-11-23

- Add an Autonomo playbook for getting USDG, setting up an on-chain identity and topping up the separate wallet Autonomo's tools pay from, with approval for each action. Autonomo's own team runs it; Oak didn't build it and doesn't run it. The guide adds no module or tools.
- Make first run give one funding or identity step at a time. Improve funding and playbook discovery, and show token amounts and chain names in bridge quotes.
- Put plain amounts, dollar values, minimum received, fees, permissions and complete risk warnings first in action summaries. Keep technical details below; agents relay the plain summary verbatim.
- Check outside text without flagging Oak's own summaries, and clarify empty positions and new-wallet history notices.
- Exclude sales back to USDG or ETH from the daily spending limit. Continue counting buys and sends, and explain the remaining limit and reset time before building.
- Make receipts describe what arrived, hide old approval history by default and report progress during long calls. Explain changes of swap venue.
- Include official ANT stock data with four verified pools on Robinhood Chain, and TTEQ data with unavailable values labelled when no pool exists.
- Batch chain reads for swaps and sends to reduce network round trips.
- Preserve approved minimums during pool moves, tolerate unreadable unrelated tokens during permission cleanup, and show successful skill results correctly.
- Recognize USDG taken back from LayerBank, shorten StonkBrokers vault pages and use locally rebuilt deposit minimums. Keep complete lending and partner warnings in plan summaries.
- Show the actual minimum for Beefy concentrated-liquidity swaps. Route deposits through Beefy's swap router using the wallet's exact approval, consumed in full; refuse unsupported steps before signing.
- Distinguish a Borro network outage from a setup change. Explain network-fee spikes and changed fee limits plainly, confirming nothing was sent or signed and giving the next step.

## 0.4.0 — 2026-11-21

- Move a pool position with `move_pool`: exit, swap and re-enter with one yes.
- Pay up to 8 people with `pay_many`, with every payment listed in the summary and each able to use its own token.
- Use StonkBrokers Smart LP vaults on Robinhood Chain: read vaults and holdings, deposit with the withdrawal warning shown first, and withdraw. StonkBrokers' own team runs its product and contracts; Oak didn't build them and doesn't run them.
- Plans can hold 8 steps and 16 transactions, with every transaction, recipient and amount in one summary and a short overview on top.
- Swaps use two transactions: an exact approval, then the swap with a signed permit.
- Later plan steps can spend what earlier steps produce. After a move, Oak reports what remains in your wallet; after a stopped plan, one cleanup cancels every permission the plan opened.
- Every tool shows what it costs or explains that it is not available through Oak yet. Orbio staking, Relay legacy vault withdrawals and HoodLock featured listings remain available through each project's own app.

## 0.3.14 — 2026-11-18

- Priors starter lines are available through Oak, with the bond, invite and consent explained before each approval. Borrowing and bond release show the USDG coming back to your wallet.
- Hookr supports a first sell with the approvals it needs, and confirmations show readable token names, amounts and trading rules.
- Hookr explains pool-specific identity and score requirements, and launch previews leave time for their approval steps.
- Hookr buys go through after you take time to review them, keeping the minimum you approved, and the swap is checked before its approval is sent.
- Balances show $ZENI and other partner tokens directly, and newly received tokens appear sooner.
- Sends work with smaller ETH balances and explain when a smart wallet can forward the funds it receives.
- Official stock-token labels stay readable, and the guides explain which reads use Oak's server and which use your own RPC.
- Previews and confirmations make fewer network calls.
- Approval reviews focus their warnings on text that comes from tokens and other projects.
- Claimable rewards say which programs they cover, and where to check Hookr and FOBO claims.
- A mistyped action ID gets a clear next step: ask for a fresh summary, then approve it.
- Server: deployment settings are checked against the published addresses, and public activity figures refresh regularly.

## 0.3.12 — 2026-11-17 (published)

- [Fixed] Borro deposits go through while the vault is earning interest.
- [Fixed] Sending to a smart-wallet account (EIP-7702) no longer asks for a contract override.
- [Fixed] Stock buys spend less time checking approval history, and plans keep their progress between tries.
- [Added] Tokyo Futuro adds the $ZENI report job loop: sign in, find a job, take it with an exact bond approval, deliver a report, and collect the payout.
- [Added] Reward claims show a warning when the estimated gas costs more than the reward.
- [Changed] Messages explain pending transactions, spending limits, service delays and refused plans more clearly; confirmations show readable token amounts.
- [Changed] Swaps between verified tokens can show a quote without a second venue price, with a note explaining that Oak could not compare it. Conflicting or malformed quotes are still refused.
- [Security] The server gives first-time wallets a fairer share of requests and checks its nonce log through one validated file handle.
- [Removed] The unused server receipt index and its settings have been removed.
- [Security] Gloam ships pinned npm dependencies, including updated ws and underscore versions.

## 0.3.11 — 2026-11-17 (published)

- [Fixed] Stock buys are faster, with fewer repeated checks and quicker receipt updates.
- [Fixed] Fewer trades fail when the hosted server briefly refuses a request; Oak retries and explains when approval history is still catching up.
- [Fixed] Newly listed official stocks, including ANT, can show live prices once verified.
- [Fixed] Pending rewards no longer blank an agent's total value.

## Historical contract review

- [Fixed] Contract fixes from an external review: validate oracle pool token order and PoolManager readability; tighten burner swap floors, per-call spending and sweep limits; require 18-decimal OAK.
- [Changed] The deployed contracts were built from the reviewed source. The source changes were never deployed before the oracle and burner were retired.
- [Changed] Clarify that burner and legacy holder signup burns reduce `totalSupply`, burns depend on operator-only server price notes, and the owner address can pause note-based actions by setting the price signer on `OakOracle` to zero.

## 0.3.10 — 2026-11-16 (published)

- [Fixed] Multi-step swaps, including USDG to stock buys and stock sells, no longer expire after their first approval and re-check the price before the swap.
- [Fixed] The agent tracker now values stock tokens using the official stock list.
- [Fixed] Oak no longer flags its own plan summaries as instruction-like text.
- [Fixed] A plan with two token approvals of the same amount, such as two buys with the same USDG input, now prepares instead of being refused.
- [Fixed] A plan with several swaps keeps each swap's five-minute window while Oak checks it, instead of expiring after one minute.
- [Fixed] Once a plan starts, Oak can sign its later steps until the time limit the summary states, instead of stopping when the summary itself expires.

## 0.3.9 — 2026-11-14 (published)

- [Changed] Public install examples and plugin configuration target 0.3.9. Reads are free; some actions carry an Oak fee, always shown before you say yes.

- [Changed] Direct Uniswap swaps (`uniswap_quote`, `uniswap_swap`, `uniswap_swap_batch`, and generic `quote`/`swap` when Uniswap wins) and official stock-token swaps (`priors_stock_quote`, `priors_stock_swap`) carry Oak's 0.25% fee, taken from the output; FOBO, Pons, and Hookr routes stay at 0.
- [Changed] Plain sends (`send`) carry a 0.25% Oak fee added on top so the recipient receives the full amount; dust under 400 base units and sends to or from the Oak treasury carry none.
- [Changed] Morpho bundle actions (`morpho_bundle`: `supply`, `withdraw`, `supplyCollateralAndBorrow`, `repayAndWithdrawCollateral`, and `migrateBorrowPosition`) carry a 0.25% Oak fee on the loan amount; collateral-only steps and ordinary Morpho actions carry none.
- [Added] Clanker token launches (`clanker_launch`) offer an optional `oakRewardShare: true` choice to share 10% of future distributable LP creator rewards with Oak, off unless chosen.

## 0.3.7 — 2026-11-13 (published)

- [Fixed] Sends check the recipient, token, balance and spending rules before asking for your yes. Oak checks stock-token contracts again before signing and saves allowance scans safely when several commands run at once.
- [Fixed] Approval summaries use verified stock names and show token addresses for each swap step. Multi-step swaps now track what arrived through both Uniswap v3 and v4 routes before continuing.
- [Fixed] Incoming token transfers appear in history when you use your own RPC, with coverage notes for the blocks searched.
- [Added] Find Merkl rewards for stock liquidity pools with the read-only `merkl_stock_lp_rewards` tool and a stock LP rewards playbook. Reading rewards does not deposit funds or claim them.
- [Changed] Pons v4 liquidity is unavailable in this release.

## 0.3.6 — 2026-11-11 (published)

- [Fixed] Sends, including official stock tokens, show the recipient and amount clearly. Receiving displays discovered tokens with coverage notes. Stock prices are estimates and the daily spending limit handles unpriced spends safely. CLI setup and signing flows are more reliable, and multi-step swaps have time for review.
- [Added] Hookr supports all 20 Hook Blocks: agents-only launches, six open advisory profiles, decoded fee and Holder Pot payments, optional arb recapture, and the full Pay Later vault workflow with a separate approval for each step: create, transfer, cancel, accept, release, accept back and withdrawals, plus a vault status read. Trade Hookr pools, manage positions, claim proceeds, link an agent, see a hook check before every v4 trade, and find paid jobs with reward and gas estimates.

## 0.3.5 — 2026-11-09 (published)

- [Fixed] Approved actions finish: Oak's own hosted-RPC hiccups no longer use up an approval, and Oak retries on its own within the window; every prepared action now has 15 minutes for review; actions work right after a restart; and the daily-limit question is asked once.
- [Fixed] `CHOP` and Chop: `CHOP` sells through KyberSwap or Velora when no safe Uniswap route exists; the Chop farm position is valued; `CHOP`, `chOAK` and `schOAK` show as verified; and unfarm quotes the live exit, suggests 1% minimums, and explains a too-high minimum.
- [Fixed] Clearer screens: one risk block appears per summary with the decision first; LP burns read as burning farm receipt tokens; receipts default to the latest 10 and say what was refused; tool search finds exits and hides one-way venues; Oak no longer flags its own summaries as outside text; stale plan and subscription wording was removed; and an internal developer note was removed from the customer playbooks.

## 0.3.4 — 2026-11-08 (published)

- [Added] Send issuer-verified official stock tokens such as NVDA and TSLA with exact transfers, recipient and balance checks, chat confirmation, and pinned proxy/implementation tracing; lookalikes and unverified tokens remain refused.
- [Fixed] First-run setup, command-line signing and hosted RPC: Base bridge-in previews work on a default install without configuring a separate Base RPC; identity registration saves progress once the mint transaction is mined, bounds verification during service outages, gives a 15-minute review window, and links an already-owned agent ID on both MCP and CLI paths; separate `oak call` CLI processes (including Linux file-protected keys) restore the approved public-RPC disclosure from the integrity-bound saved summary while refusing any changed disclosure, keep pinned swap quotes and shared hosted sessions across processes, name the specific signer check that failed, and ask to prepare actions again across client/server version changes instead of crashing; `account` answers from local wallet facts with a single next step when the server is slow, MCP lists tools before the saved-identity check finishes, passphrase wallets are refused at MCP startup with terminal migration guidance, `oak connect` checks that the configured entry can launch, daily spending limit refusals show rounded dollar amounts and release unsigned cap reservations, failed-attempt receipts name the action and reason, `oak_allowances` prints a progress line, `oak_prepare` and `oak_execute` carry MCP tool annotations so clients show native permission prompts alongside chat confirmation, hosted RPC refusals state the reason and reset time with 120-second session clock-skew tolerance, and older `0.2.7` clients receive a plain message to update Oak.
- [Fixed] Swaps, send/receive and balances: automatic Uniswap v4 routing selects only hookless static-fee pools so ETH and USDG quotes match the local signing guard and disclose partial or unavailable route discovery; unwrapping WETH to ETH binds wrap receipts and explains when the wallet holds no WETH; `balances` discovers tokens received from outside Oak's lists through bounded opt-in receipt log scans, labels them unverified, and includes coverage notes when discovery is skipped or incomplete; token lookalike checks match whole words and warn on long label containment; and Chop's rewards contract is pinned, confirmation screens share the address label book so verified `chOAK` logs are recognized, and `CHOP` is priced from its deepest Uniswap v4 `CHOP`/`WETH` pool for read-only valuation. KyberSwap and Velora routes are no longer hidden on a Robinhood Chain RPC that supports tracing (its call traces omit an empty output, which Oak's readiness check used to reject).
- [Added] FOBO launch referral detection and health checks: launch sign-in inspects FOBO's tool schema for an unambiguous referral parameter, sends Oak's referral code only when supported, and retries without attribution if rejected while keeping the sign-in message check unchanged; `oak_doctor` checks `https://mcp.fobo.fun/health` on Robinhood Chain mainnet and distinguishes confirmed service outages from unconfirmed health reads.
- [Fixed] Meridian Predict reads: restored the seven `meridian_predict_read` queries (`market`, `markets`, `redemptions`, `orderFilledEvents`, `ordersMatchedEvents`, `positionSplitEvents` and `positionsMergedEvents`) with complete GraphQL field selections.
- [Changed] Stock-token prices shown as estimates: official stock tokens read spot reference prices from validated Uniswap USDG pools, label those values as estimates (`"estimate, not a quote"`) across `price`, `balances`, `positions`, `oak_portfolio` and `oak_doctor` (verified against the issuer identity), and exclude spot estimates from spending-limit authorization.
- [Security] Server and protocol hardening: hardened anonymous and per-wallet hosted budget isolation, pre-validation request fences, embedded action-proof handling, checkout-local server bundle builds, and handle-bound request journal and stamp-issuer key reads; required fresh pinned-ruleset Agent Wormhole checks and parse-only `x402` challenge handling; upgraded `ws`, `underscore` and `minimatch` past security advisories; and tightened Raeto session-loss replay prevention and active-record status before a first statement, Factor producer clock-skew bounds, Gloam sweep reason codes, and Uniswap deposit calldata binding.
- [Removed] Paid-era code removed (Oak stays free): removed retired subscription, renewal, builder-grant redemption and grandfather tools, CLI verbs, server grant stores and subscription price notes (`oak_subscribe`, `oak_renew`, `oak_redeem` and `/v1/grants/redeem`); Oak remains free to use.

## 0.3.3 — 2026-11-08 (published)

- [Fixed] Accept FOBO's live sign-in challenge when the `Version: 1` line is omitted and timestamps are recorded in milliseconds from a clock about one second ahead.
- [Security] Allow `Version: 1` to be present or absent on FOBO sign-in challenges (never another version value) with up to 2 seconds of clock skew inside the 5-minute window, while still refusing any changed wallet address or statement.

## 0.3.2 — 2026-11-08 (published)

- [Fixed] Accept FOBO's updated sign-in challenge wording (`"sign in with your wallet"`, statement `"Sign in to FOBO. This is free: no transaction, no gas."`).
- [Fixed] Keep the reviewed transaction bytes for Morpho full repayment and measure current debt at execution so repaying a full balance no longer fails after interest moves.
- [Fixed] Keep ordinary swaps of other tokens working during a FOBO outage while routing coins known to be FOBO coins exclusively through FOBO.

## 0.3.1 — 2026-11-08 (published)

- [Added] FOBO on the Oak MCP for buying, selling, launching coins and managing limit orders and claims, with FOBO-only routing for FOBO coins at no Oak fee.
- [Fixed] Prepare flows for withdraw, borrow and claim actions, back-to-back action nonces, identity registration when a daily spending limit is active, and `oak_doctor` price reads.

## 0.3.0 — 2026-11-07 (published)

- [Changed] Oak is free to use. Holding `$OAK` gives no access perks. Actions require approval in chat, and the daily spending limit in USD is optional.
- [Changed] Actions use two steps: prepare and review the six-part summary, then call `oak_execute` with its `actionId` after a yes. Oak checks the terms and optional daily limit again before signing locally.
- [Added] `oak connect <claude|codex|cursor|gemini|grok>` connects Oak to an AI app.
- [Changed] Fee disclosures cover Oak's 0.25% swap and bridge fee; hood.ag's 5% registration and 4% resale referrals with matching buyer discounts and treasury payer/seller exceptions; and Borro's Bookrunners program. Borro charges a 10% performance fee on vault interest; on eligible deposits tagged with code `oak`, Borro pays Oak that fee for the first 12 months, then half, monthly in USDG. Deposits use on-chain `minShares` through `BorroBuilders` when eligible, with direct-vault fallback. Borro is an official Oak partner. Borro's own team runs its product and contracts; Oak didn't build them and doesn't run them.
- [Security] Hosted daily budgets and wallet/IP rate limits protect the free service. Agent Wormhole checks outside text returned through Oak tools; it cannot see pages, files or email the agent reads elsewhere. Unavailable or incomplete checks stay unknown.
- [Added] Upoch's two mainnet reads, `upoch_agent` and `upoch_explorer`, cover workflow roles, checkpoints, recovery history and on-chain Upoch Scores. Upoch is a project Oak reads from. Its score measures recovery policy and checkpoint activity; it does not rate trading performance or safety.
- [Changed] Relay and KyberSwap service keys stay on Oak's server. Default RPC connections include Robinhood Chain and Base, with hosted action checks and an own-RPC override for each chain.
- [Added] Agent 1's website tracker shows public positions, activity and thesis stamps, with explicit coverage gaps.
- [Deprecated] `oak_subscribe`, `oak_renew` and `oak_redeem` remain reachable for this release, report that Oak is free and sign nothing.
- [Fixed] Seven broken query operations inside `meridian_predict_read` are hidden from discovery and refused before HTTP.
- [Changed] Catalog totals from the integrated tool-surface tests: 737 mainnet / 50 testnet callable tools, 23 / 17 listed tools, 694 shared module-manifest tools, 695 server tools, 35 module factories and 34 projects excluding the `earn_options` helper.

## 0.2.7 — 2026-11-07 (published)

- [Added] Raeto model calls, web search and page reading, with USDG credit top-ups and local spending limits. Record pairing remains switched off pending pinned approval details. Oak integrates with Raeto. Raeto's own team runs its product and contracts; Oak didn't build them and doesn't run them.
- [Added] Factor's 11 agent-side tools for plain wallets: profiles, pay links, job discovery, applications, advances and work delivery. Factor is an official Oak partner. Factor's own team runs its product and contracts; Oak didn't build them and doesn't run them.
- [Fixed] A definite Gloam relay refusal fails only that plan's fresh notes without a transaction hash and reports the refusal's HTTP status.
- [Changed] Catalog totals from registration: 719 mainnet / 42 testnet callable tools, 110 / 22 listed tools, 691 hosted tools and 33 projects. Tool references regenerated from the integrated source.

## 0.2.6 — 2026-11-05 (published)

- [Added] Gloam private USDG payments (`gloam_status`, `gloam_shield`, `gloam_pay`, `gloam_claim`, `gloam_cash_out`) and the opt-in `@oakagentkit/gloam@0.2.6` engine. Notes, receive keys and proving stay on the user's computer; shield uses exact approvals and local signing, pay/claim/cash-out use proof authorization through the relay. Claim is free; all actions require a human even in auto mode. Gloam is an official Oak partner. Gloam's own team runs its product and contracts; Oak didn't build them and doesn't run them.
- [Added] Chop on Robinhood Chain (`chop_logs`, `chop_position`, `chop_quote_unwrap`, `chop_wrap`, `chop_unwrap`, `chop_farm`, `chop_unfarm`, `chop_harvest`): verified log discovery against the Chop factory, position and lock reads, unwrap quotes, wrapping, unwrapping, two-sided 50/50 LP farming, unfarming and `CHOP` reward harvesting with `positions` coverage, exact approvals, locally re-read confirmation floors and a 1,000,000 gas floor on `chop_harvest`. Oak x Chop. Chop's own team runs its product and contracts; Oak didn't build them and doesn't run them.
- [Added] Catalog totals from registration: 700 mainnet / 42 testnet callable tools, 105 / 22 listed tools and 31 projects. Tool references regenerated from the integrated source.
- [Changed] Agent Wormhole adds request-time token verdicts on swap and launch paths (fail-open on network errors, hard-refusal on high-confidence block verdicts with local snapshot provenance checks), offline third-party text scanning on untrusted descriptions, and an off-by-default x402 USDG micropayment scaffold. Agent Wormhole is an official Oak partner. Agent Wormhole's own team runs its product and contracts; Oak didn't build them and doesn't run them.
- [Fixed] Borro live-test fixes: align `borro_list`, `borro_deposit` and `borro_withdraw` with the live Morpho Vault V2 surface, add stock-token vault labels and locally verified share/asset floors, and tighten withdrawal cash-on-hand checks.
- [Changed] Official Oak partner disclosures across product surfaces, playbooks, documentation and website pages for Borro, Chop, Gloam, Agent Wormhole and HEY Research Lab.
- [Changed] Prepared install pins for 0.2.6 and updated project and tool counts across documentation, site and examples.

## 0.2.5 — 2026-11-05 (published)

- [Added] Borro on Robinhood Chain (`borro_list`, `borro_deposit`, `borro_withdraw`): lend and withdraw USDG and official stock tokens across Borro's Morpho Vault V2 contracts, verified on chain per request against the factory, Borro's 2-of-3 group wallet and Oak's asset list, with `positions` coverage and plain risk, fee and cash-on-hand lines. Borro is an official Oak partner. Borro's own team runs its product and contracts; Oak didn't build them and doesn't run them.
- [Added] Catalog totals from registration: 687 mainnet / 42 testnet callable tools, 99 / 22 listed tools and 29 projects. Tool references regenerated from the integrated source.
- [Security] `relay_bridge_in` recomputes Relay's v1 full-order hash locally and binds the origin input, destination chain and token, wallet recipient, minimum output floor, empty output calls, wallet refund terms and deadlines to the local request before any approval and on every rebuild.
- [Fixed] Successful action messages offer `oak_cleanup_allowances` only when that action itself left an unspent approval record behind, instead of repeating stale advice from older journal entries.
- [Fixed] `pendle_buy` and `pendle_sell` preserve upstream HTTP status codes and timeout classifications from Pendle's convert endpoint, and `pendle_sell` confirmation screens derive the PT input amount, receiver and token from the unsigned transaction and chain reads rather than hosted summary text.
- [Changed] `meridian_perps_deposit` discovery, preview and confirmation screens state that Oak cannot place perps orders or initiate perps withdrawals and point to Meridian's supported interface to manage or withdraw deposited margin; `meridian_browse` points to `meridian_buy` via `find_tool` and `run_tool`.
- [Changed] Confirmation screens label the unsigned signing hash as a technical audit reference, decline and timeout messages instruct the agent not to retry the same action and to ask the person what to change, and unlimited-approval and Permit2-expiry refusals add plain-language explanations.
- [Fixed] Re-pinned the upgraded Beefy concentrated-liquidity strategy on Robinhood Chain so the guarded Beefy CLM deposit and withdrawal checks match the live contract.
- [Changed] `uniswap_list_positions` pages Uniswap v3 holdings past 64 positions using a block-pinned `cursor` (`v3:<wallet>:<block>:<nextIndex>`), while `positions` stays bounded to the first page.
- [Fixed] `pons_holdings` forwards the portfolio reader's timeout options through the Pons positions wrapper, and HoodLock non-string amount refusals share the standard base-unit example message.
- [Added] `oak config check-rpc` checks whether your configured `OAK_RPC_URL` supports `debug_traceCall` with `callTracer` and `prestateTracer` for KyberSwap and Velora swaps without needing a wallet or printing your RPC URL.
- [Fixed] Release packaging normalizes file modes across builds and cache reuse and checks archive reproducibility across build layers.
- [Changed] Prepared install pins for 0.2.5 and updated project and tool counts across documentation and examples.

## 0.2.4 — 2026-11-04 (published)

- [Added] LayerBank on Robinhood Chain: `layerbank_list`, `layerbank_deposit`, `layerbank_withdraw` lend and withdraw USDG at the pinned pool with an exact approval; a withdrawal larger than the pool's cash on hand is refused and the smaller amount is offered only if you agree.
- [Added] Pendle on Robinhood Chain: `pendle_list`, `pendle_buy`, `pendle_sell`, `pendle_redeem` for fixed-term PT on USDG and stock-token markets; Oak decodes Pendle's calldata, checks it against the chain and refuses anything it cannot match, and ended terms are cashed out from a locally built call.
- [Added] Read-only `earn_options` compares LayerBank and Pendle side by side with live rates, the way out, one risk line and one cost line each, and says plainly when an amount is too small after costs.
- [Changed] Confirmation screens, receipts and ended-term notices for LayerBank and Pendle, including the cash-out screen that names the stock token for ended stock-token terms.
- [Added] The positions read reports staked ORBIO, claimable CREDIT and owned agent-vault stakes.
- [Changed] LayerBank fee estimates use gas measured on mainnet receipts, and the list and card share one wording for each risk line.
- [Changed] Merkl pool opportunities carry the liquidity-position warning, and discovery hints appear only for registered destinations.
- [Fixed] A direct-owner link proof older than 30 seconds is refused when it is consumed. This bounds late relinking; it does not detect an NFT transfer inside the 30 seconds.
- [Changed] Builder status text reads "Builder status by HEY Research Lab" and "Not on HEY Research Lab yet"; the privacy page says token scans run from your computer and only `getPartnerScanCard` is direct, and lists the Merkl bonus read and Pendle market list and quotes.
- [Changed] Uniswap v4 add and increase screens disclose leftover allowances and how to clean them up.
- [Added] Proof section on the token page, checked by a read-only script against the chain and npm.
- [Added] A farming playbook for USDG. Ask your agent to use Oak's farming skills: it reads lending and vault options in order, then the Merkl bonus rewards on them. Everything in it is a read until you choose, and rates, caps and bonuses are read again each time you ask.
- [Added] `oak_playbook`, a local read-only tool that gives you an Oak playbook by name, for clients that cannot read MCP resources. With no name it lists the playbooks; a long playbook comes in pages with a `nextOffset`. Startup step 8 now names it.
- [Added] Positions cover more holdings: Pons buyer holdings, Priors savings, stock collateral, backing stake and PRIORS, NetNet bond notes, Longbow NFT loans you borrowed against, and pinned Beefy vault positions that stay listed when Beefy's service is down.
- [Changed] In `positions`, `incomplete` now means a holdings read failed (an error, a timeout or a partial scan). Programs with no holdings reader are listed apart as `notIndexed`, each with its reason.
- [Added] Catalog totals from registration: 684 mainnet / 42 testnet callable tools, 97 / 22 listed tools and 28 projects. Tool references regenerated from the integrated source.
- [Fixed] Pons buys reuse an existing exact Permit2 approval and replace a different allowance with the exact input amount.
- [Fixed] `pons_profile` listed other wallets' launches; it now lists only the launches that wallet created. `pons_analytics` buyback holdings no longer show empty rows, and `pons_browse` describes its limit for each mode.
- [Fixed] `clanker_browse` no longer fails on the last page of a deployer or search query, and a malformed cursor is refused. Token symbols and text from KyberSwap, HoodLock, Hookr, Merkl and Clanker are quoted as untrusted text and capped in Oak's own sentences.
- [Fixed] Longbow NFT offers read again, and Longbow analytics offer only the views Longbow supports. Beefy concentrated-liquidity routes are hidden when their live check fails, the Beefy vault total is labelled `vaultTotalWant`, and share-token symbols are read from the chain.
- [Fixed] `relay_bridge_out` checks its arguments before it probes the RPC that bridging out needs. `pendle_list` shows no rate lines for ended terms, and a Pendle request that Oak's rate budget refuses is reported as busy instead of starting a chain scan. `earn_options` no longer calls an amount you do not hold "your USDG".
- [Fixed] `find_tool` sends everyday asks such as "how much do I own" and "buy ETH" to the right tool. Not-found results are reported as not found rather than "try again", missing Priors and ERC-8004 IDs say they do not exist, and Lighter funding rates no longer show float noise.
- [Fixed] HEY Research Lab cooldowns are honoured: Oak no longer retries a request the service asked it to wait on.
- [Changed] The trust, security and token pages and the threat model now say exactly when a burn cancels the 90-day sweep timer: when it spends at least 1% of the armed balance (rounded up) or the most one burn call may take, whichever is smaller. The privacy page lists the Orbio, HoodLock commerce, Meridian perps, Longbow, Pons and Beefy hosts and the local files Oak keeps, and the threat model gives the 300-second signing deadline, the file-key fallback and the 2,048-character text cap.
- [Changed] Uniswap v4 liquidity adds allow up to 0.5% headroom (rounded up to the next base unit) within caller caps to tolerate small price ticks; unused ETH is refunded in the same transaction.
- [Changed] Prepared install pins for 0.2.4, updated project lists and removed the connector count from the boundary diagrams.
- [Changed] `uniswap_list_positions` reads and names the wallet you pass, not only your own. It says when a wallet holds more than 64 Uniswap v3 positions and that the list is incomplete, and `tokenIds` limits the read to the positions you choose. A one-token `uniswap_pools` search now works on the public RPC.
- [Fixed] In `positions`, a Uniswap v3 portfolio over 64 positions shows as incomplete, never as complete. A position read that runs past its time limit is cancelled; the Pendle read stops at once.
- [Fixed] Meridian refuses a malformed page cursor before it sends a request.
- [Added] A quote on the pinned Uniswap route shows price impact against reference prices and warns above 2%; the trade is not blocked, and the quote says when no fresh reference price was available. Quote amounts with leading zeros are read correctly.
- [Changed] Clearer messages: input errors say what to send (base-unit amounts, whole-number agent IDs), basis points are explained (100 = 1%), identity and access messages name `oak_setup`, `account`, `oak_subscribe` and `oak_renew`, funding errors show readable amounts beside base units, allowance cleanup says so when nothing ran, and the Orbio credential prompt names what it authorizes.
- [Security] `merkl_claim` claims only for your own wallet, and a Relay deposit must name your wallet as the depositor. Invisible characters in confirmation fields are shown escaped. In auto mode, a deposit that would go over the daily cap asks you before its approval is sent, not after.

## 0.2.3 — 2026-11-03 (published)

- [Fixed] Merkl finder reads handle current opportunity and campaign responses and show hints for the matching type and destination.
- [Changed] Uniswap v4 liquidity adds allow up to 0.5% headroom (rounded up to the next base unit) within caller caps to tolerate small price ticks; unused ETH is refunded in the same transaction.
- [Fixed] Position adds no longer stop when only in-limit amounts or the new position's ID change before sending. The confirmed transaction bytes, recipients and approval limits stay bound.
- [Fixed] New wallets no longer see “Invalid, expired or replayed Oak request” because the identity check advanced the server clock during authentication.
- [Changed] A clearer message explains when a linked agent was replaced or unlinked and how to link it again.

## 0.2.2 — 2026-11-03 (published)

- [Changed] Published core and add-on 0.2.2; registry bytes match the frozen archives (SHA-256 core `57ae466c…`, add-on `b730a839…`). No contract redeployment. Install shortcuts, plugin pins and editor links pin 0.2.2.
- [Added] Catalog totals: 675 mainnet / 41 testnet callable tools, 90 / 21 listed tools, 11 local lifecycle tools and 26 projects.

- [Added] Agent Wormhole phase A: check a signed token metadata snapshot on Robinhood Chain, or scan untrusted text locally without uploading it. Missing or stale evidence stays unknown; neither read certifies a token or proves text safe.
- [Added] Hookr limit-order creation, cancellation, fills and bounty claims, with order, pool, quote and relay-receipt reads and trader-signed swap relaying.
- [Changed] HEY Research Lab context appears when you ask for it. Automatic checks are off by default; owners can opt in with `OAK_HEY_AUTO_CONTEXT`. Previously requested context can be shown again with its check time.
- [Added] Token facts, builder feed, follow list and position context reads from HEY Research Lab, only when you ask. Follow lists stay on your computer; selected position context is joined locally without sending wallet addresses or amounts to HEY Research Lab.
- [Added] Two proof-of-ship reads through `heyresearch_read`: `getProofOfShipShips` for dated ship receipts and `getProofOfShipTie` for the project's reported token association. Builder activity is not an endorsement, audit, rating or trading signal.

- [Fixed] Buy tokens whose only route is a verified pinned pool or Pons pool after the approval-history check, including native ETH inputs and outputs.
- [Fixed] Accept valid request proofs under small client/server clock differences while retaining single-use proofs and expiry limits.
- [Fixed] Reuse an existing exact Permit2 approval; replace surplus approvals with the exact input amount and preserve local swap input caps.
- [Fixed] List HEY Research Lab token facts, feed, follow and position context on the everyday tool menu alongside the access-code tool.
- [Fixed] Label indexed feed figures as addresses, and leave unread figures marked as not read.
- [Fixed] Preserve HEY Research Lab's exact status label and help text; agents must repeat the returned status line word for word.

## 0.2.1 — 2026-11-02 (published)

- [Changed] Published core and add-on 0.2.1; registry bytes verified at 15:56Z against frozen archives (SHA-256 core `b920b73f…`, add-on `9b2166da…`). No contract redeployment.
- [Added] Catalog totals: 660 mainnet / 40 testnet callable tools, 85 / 20 listed tools, and 10 local lifecycle tools; read-only examples list 83.

- [Changed] Accept private keys without a `0x` prefix when the owner restores a wallet in their own terminal; explain 12-word recovery without echoing recovery words.
- [Changed] Let prepared actions reach confirmation after slow access checks. Rebuild expired actions before simulation and approval while keeping the 12-second preview reuse limit.
- [Changed] Start approval discovery from the recorded creation point for a new Oak wallet, and retry interrupted discovery automatically.
- [Changed] Resolve official stock tickers to the issuer's listed token across quotes, prices and Priors stock tools. Refuse look-alike tickers; during a stock-list outage, keep unrelated address-based quotes available and pause stock identities that cannot be checked.
- [Changed] Keep a local approval receipt log for transaction, typed-data and gateway decisions. Add the read-only `oak_receipts` tool and `oak receipts` list, verify and JSON/CSV export commands.
- [Changed] Put the exact decision first in confirmation forms, with amounts, recipients, minimum received and bounded permissions where available; label official stock tokens clearly.
- [Changed] Add the MCP Registry identity `io.github.OakAgentKit/oak`, its registry descriptor, the Claude Code plugin marketplace and editor install links. Install shortcuts pin the verified published 0.2.1 archives; the official MCP Registry listing is pending.
- [Changed] License the plugin files and recipe format/schema under MIT; the core and add-on implementation license remains “Free to use, no copying.”
- [Changed] Allow Node.js 22.12.0 or newer in the published package manifests; contributor and release builds remain on Node 22. Installation, MCP startup and the add-on suite pass on Node 22.23.4, 24.22.2 and 25.9.0; workspace builds remain on Node 22.

## 0.2.0 - 2026-11-02

- Publish core and add-on 0.2.0 and the live mainnet token, oracle, burner and subscription deployment records with receipt hashes.
- Publish the funded OakTeamVesting lock, its source and tests: 365 days linear from 2027-02-01, beneficiary launch wallet, no additional cliff.

- Include the identity and subscription lifecycle for paid actions, while keeping read tools available without a subscription. Hosted actions now use the verified launch deployment in paid mode; phase still controls available plans.
- Pin the OAK token, oracle, burner, subscription and ETH/USDG pool per chain. Refuse missing pins or discovery/configuration disagreements before signing.
- Verify short approval-census log pages against block receipts before recording coverage; pause actions when completeness cannot be established.
- Budget aggregator swap gas for forwarded execution and replay the ordered bundle at the final limits before signing. Refuse bundles that cannot fit the local or affordable gas ceiling.

## 0.1.9

- Flag token-level default approvals separately, so Oak does not mistake them for approvals you made or recommend revoking them.
- Show Orbio CREDIT remaining after a tool call without subtracting its charge twice.
- Explain that Orbio tool payloads belong in `args`; keep `arguments` as the outer `run_tool` wrapper.
- Internal cleanup, no behaviour change.

- Fix KyberSwap previews that rejected valid swaps because a pool emitted an anonymous log; keep rejecting malformed transfers involving your wallet.

- Expand the project tools and guided workflows, with a short everyday tool list and `find_tool` / `run_tool` access to the full catalog.
- Incorporate fixes from live tests with real funds across swaps, lending, deposits, liquidity, bridges and identity. These tests cover recorded journeys, not every tool or future execution.
- Default automatic signing to a 50 USD budget per local calendar day when the owner selects auto mode. Spending above the remaining budget, missing fresh USD values or unavailable usage records requires human approval; explicitly approved spending is not capped by this budget.
- Strengthen exact approval checks, delegate allowance discovery and cleanup, launch recipient checks, receipt minimums and confirmation binding. Reuse finalized approval discovery so ordinary swaps stay usable while older history catches up.
- Fix slow swap confirmations and quote expiry handling, preserve quoted minimum outputs and improve reference-price and fee guidance.
- Keep the reviewed aggregator swap through its approval: the swap you review is the swap that is sent. Fast and slow answers no longer waste approvals because of changed gas estimates or cached quote expiry; changed execution terms still need review.
- Retain journal entries for unconfigured chains while allowing other configured chains to proceed. Signing on the unconfigured chain stays paused until its RPC is configured.
- Make Orbio credit status a read without creating a credential. Explicit account authentication explains that its credential can spend activated CREDIT; status reuses the cached local credential and labels CREDIT correctly.
- Show Relay's provider-selected slippage and the minimum returned in its quote; Oak does not send a slippage parameter for that quote.
- Improve Relay funding setup, ERC-20 bridge flows and pending status; correct Orbio credit and gateway status and minimum-output checks.
- Restore Meridian buy and sell journeys, accept settlement acknowledgements, bind RFQ terms and preserve sale floors. External settlement still needs its own status check.
- Improve Beefy, HoodLock, Uniswap, NetNet, Longbow, Morpho, Priors, hood.ag and research workflows, error messages and agent playbooks.
- Clarify local wallet key protection and keep recovery words and private-key export in the owner's terminal.

## 0.1.2

- [Changed] The send tool is not offered in this version, and direct calls are refused.
- [Changed] Longbow deposits are enabled after fork verification of deposits, full withdrawals and zero leftover allowance. Meridian buys remain coming soon and are refused before signing.
- [Added] Startup instructions and project playbooks ship as MCP resources in the add-on.
- [Changed] Confirmation and signing guards are unchanged from 0.1.1. Discovery still lists 102 mainnet tools and 16 testnet tools.

## 0.1.1 (2026-10-30)

Oak now asks before signing an action by default. Review the MCP confirmation
form, or answer the terminal prompt for renewal and cancellation. The local wallet
checks what a transaction spends and who it calls, then simulates it again before
signing. Transaction results show whether they were submitted or mined and include
hashes; confirmations can take longer with the new 30-confirmation default.
Hosted access remains team-only.
Automatic first-start wallet creation already shipped in 0.1.0.

Technical changes:

- [Added] Default human confirmation through MCP forms before transaction and typed action signatures; decline, timeout and unavailable forms stop signing.
- [Security] Validate swap terms, module destinations, approval spenders and wallet outflows locally; refuse unlimited or incremental grants, unsupported permits and blanket operator approvals.
- [Security] Re-simulate exact transaction bytes after confirmation and refuse changed transfers or approvals before signing.
- [Changed] Owner-selected auto mode retains local checks; default-mode renewal can require human confirmation.
- [Changed] Use 30 canonical confirmations for transaction finality.
- [Added] Terminal y/N confirmation for `oak renew` and `oak cancel`; TTY-only selection of `confirm auto`; `confirm ask` restores prompts without requiring a TTY.
- [Security] Read post-state allowances, pin transaction callees, and bound fee/gas refresh before signing.
- [Changed] Confirmation authorization remains valid for 300 seconds.
- [Fixed] Resume identity registration after interruption without minting again.
- [Fixed] Priors and HEY integration behavior, small-swap rounding, and Velora fee-schema handling.
- [Fixed] Allow quoting when a reference price is unavailable; price-impact comparison remains unavailable in that case.
- [Changed] Lead action results with Submitted/Mined status and transaction hashes.
- [Changed] CLI discovery exposes 102 mainnet tools, including four local lifecycle tools (16 on testnet).
- [Added] Illustrated repository overview, plain-English introduction, docs index and launch-access guide.
- [Changed] Attribute the oracle tick conversion to its MIT-licensed Uniswap v4-core source and strengthen differential, boundary, monotonicity, mutation-control and exhaustive tests.

## 0.1.0 - 2026-10-29

- [Added] Released the local-custody Oak MCP, CLI, ERC-8004 identity lifecycle, subscription lifecycle, and 25 Robinhood Chain ecosystem modules.
- [Added] Published the Oak subscription, oracle, and burner contracts with Foundry tests, deployment scripts, ABIs, examples, and operator documentation.
- [Added] Added automatic local wallet creation, preview-before-signing, finite approval validation, payment journaling, public repository checks, and runnable Node.js examples.
- [Fixed] Required holder-plan renewals to retain the recorded post-burn OAK count before any USDG payment is collected.
