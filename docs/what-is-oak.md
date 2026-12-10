# What is Oak?

Oak gives your AI agent one connection to explore and use 40 configured projects on Robinhood Chain.
You can ask it to check balances, look up project information or prepare an action,
without connecting each project separately.

![An illustration of Oak connecting its 39 configured Robinhood Chain project integrations](../assets/oak-world.webp)

The illustration represents 39 earlier configured integrations; QHooks is also supported in the current catalog.

## Who it is for

**Roots Report (`roots_report`):** Ask your agent to check a coin before you buy. It reads who bought in the first 30 seconds, who funded the creator and early buyers, linked wallets, whether the coin's own pool gives a price to sell it, the sell fee, the creator's share, how holdings are spread and who holds the liquidity, each with a reference point. It gives facts and context, never a verdict or advice, and says plainly what it couldn't check. Free for registered Oak agents.

**Acorn Audits (`acorn_request`):** Your agent can prepare a request for a Sapling Review ($49 per scan, up to 1,000 lines) or a Heartwood Audit (from $299, quoted). These are automated scans, never a person’s review. Include the target and optional chain; Oak gives the Sapling Review confirmation and USDG payment instructions. Send it to support@oakagentkit.org or message @OakAgentKit on X. Built by Oak Agent Kit.

**Texel:** Texel is an official Oak partner. Texel's own team runs its product and contracts; Oak didn't build them and doesn't run them. An agent makes images, videos, voiceovers and 3D on Texel's GPUs on Robinhood Chain, sees the exact USDG price first, and pays only after a yes. Prompts, source images and signed payments go straight from this computer to Texel. Find `texel_models`, prepare `texel_output`, then read `texel_output_status`.

For “launch a coin”, offer FOBO first. Oak prepares the action and asks for a yes in chat before signing.

If you use an AI app, Oak lets that app work with blockchain tools through a local
connection called MCP — an agent tool connection. You still decide which actions to approve.
If you build agents, the same connection gives you 834 mainnet tools in version 0.5.5 with consistent inputs
and one local wallet. You can build your own agent workflows; outside auto mode, every action still needs approval in chat.
Version 0.5.5 shows your agent a short list of everyday tools; it finds and runs
any other tool with `find_tool` and `run_tool`.

The tree's roots connect the village in our artwork. Oak plays that connecting role
for the [40 configured projects](robinhood-chain-projects.md), including swaps, vaults, bridging,
research, names and agent identities. When you ask to launch a coin, Oak offers FOBO first.

### Playbook-supported projects

**Autonomo:** Oak gets an agent the USDG dollars it pays with, an on-chain identity, and small top-ups of the separate wallet Autonomo's own tools pay from, with a yes for each action. Autonomo's own team runs it; Oak didn't build it and doesn't run it. Read `oak_playbook {"name":"autonomo"}` (MCP resource `oak://agent-playbooks/autonomo.md`). This playbook uses existing funding, identity and send tools; it adds no module or tools. Never export or share the Oak wallet key for Autonomo.

Version 0.5.5 bundles **65 playbooks**. The catalog has **43 tool-backed projects** and **834 callable tools / 28 listed / 806 reachable by name**, including Roots Report and Acorn Audits.

## Your first five minutes

1. **Install and connect.** Use [the guide for your AI app](client-setup/README.md).
   Oak creates a wallet on your computer automatically. You do not need a wallet creation command.
2. **Ask for a read.** Try: “Show my public wallet address, network, balances and positions.”
   These balance and position reads do not require a public agent identity in normal service mode.
3. **Learn before funding.** Check the network and address. Explore the [offline examples](../examples/README.md).
   Send a little ETH for network fees when you want on-chain actions.

**Release status:** Oak 0.5.5 is published on npm. Oak has no subscription; reads are free, and some actions carry an Oak fee, always shown before you say yes.
$OAK has graduated on Pons. Most reads need no identity; Roots Report requires a registered Oak agent; actions need a
verified ERC-8004 identity (except the free `gloam_claim` action). Call `account` to check your
wallet address, network, and ERC-8004 identity status. See [access and pricing](access-and-pricing.md).

## Before your agent acts

Oak prepares a preview — an estimate of wallet changes — and checks the transaction
on your machine. Outside auto mode, your agent shows the transfers, approvals, destinations, estimated
gas cost, USD value, `actionId`, and UTC expiry in chat. An approval is permission for a contract to spend a stated token amount.
You reply yes or no in chat before Oak signs locally. Declining or letting `actionId`
expire stops signing. Oak re-simulates and rechecks the exact transaction immediately before it signs.

Your private key — your wallet's signing secret — stays on your machine.
The hosted Oak service does not hold that key or sign and send your transactions.
You can also set or change an optional daily spending limit in USD in chat (`oak_spending_limit`; asked once on first run, and skipped means no limit). See [security](security.md).

## What it cannot do

Oak cannot recover a lost wallet key, decide what you should buy, or promise an outcome.
A preview cannot prove that a token can later be sold or that a bridge or external
relayer will finish. Project rules, network changes and computer compromise still matter.
There is no completed third-party audit; you can set an optional daily spending limit in USD in chat (`oak_spending_limit`).
Never give an agent your private key, recovery words or wallet files.

## What it costs

Oak has no subscription, and installing the npm packages has no licensing charge. Reads, quotes, and previews are free, and every action fee is shown in the approval summary before you say yes. Public hosted actions require
an agent identity — an on-chain agent record (except the free `gloam_claim` action).
Registering an identity publishes its profile and costs ETH network fees;
linking an existing identity needs its owner's signature and no network fee.
Your agent must explain these steps and get your yes in chat first.

Oak takes a 0.25% fee on swaps, bridges, sends, and Morpho bundles, plus an optional 10% Clanker LP reward share and partner referral fees:

- **Swaps and bridges (`0.25%`, `25 bps`):** Charged on direct Uniswap swaps (taken from the output), official stock-token swaps via `priors_stock_quote` and `priors_stock_swap` (taken from the output), KyberSwap swaps (taken from the input), Velora swaps (taken from the output), Mancer swaps (taken from the input; Mancer's own fee is shown beside Oak's), and Relay bridges and swaps (FOBO, Pons, Hookr, UP and Bitget Wallet routes carry 0 bps from Oak).
- **Plain sends (`send`, `0.25%`, `25 bps`):** Added on top (`floor(amount * 25 / 10000)` in the token being sent to `0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf`), so the recipient receives the full amount. Dust too small to carry a fee (`< 400` base units) and sends to or from the Oak treasury (`0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf`) carry none.
- **Morpho bundles (`morpho_bundle`, `0.25%`, `25 bps`):** Charged on the loan amount across `supply`, `withdraw`, `supplyCollateralAndBorrow`, `repayAndWithdrawCollateral`, and `migrateBorrowPosition` to `0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf` (deducted on supply, withdraw, and borrow; added on top on repay and migrate). Collateral-only steps and ordinary `morpho_supply`, `morpho_withdraw`, `morpho_borrow`, `morpho_repay`, `morpho_supply_collateral`, and `morpho_withdraw_collateral` carry none.
- **Clanker launches (`clanker_launch`):** An opt-in choice (`oakRewardShare: true`) to share 10% (`1000 bps`) of future distributable LP creator rewards with Oak; off unless the person chooses it.
- **hood.ag:** 5% referral fee on `.hood` registrations and 4% on marketplace resales, with matching buyer discounts (zero on treasury self-referral).
- **Borro:** Bookrunners referral partner (`10%` of the Borro vault interest fee on tagged deposits — `100%` of that share to Oak for the first 12 months, then `50%`, paid monthly in USDG, routed via `BorroBuilders` `0x082Ae609bdC7ccEec0C58B2361a21c49dc2aE291` with code `oak` and on-chain `minShares` or direct vault fallback).

ETH network fees and project fees are separate.
25% of Oak's income buys back and burns $OAK. Holding $OAK has no access perks. Oak uses 25% of its income to buy back and burn $OAK.
[Full access and fee details](access-and-pricing.md)

Oak is independent and is not affiliated with Robinhood Chain or its operator. Oak shows a region notice;
you and the operator are responsible for local compliance.

## Auto mode in 0.5.5

Auto mode lets your agent trade without asking you each time. You set the daily limit. Your agent can make mistakes and can be misled by what it reads. You are responsible for what it does. Oak takes no responsibility for losses. Switch it on once with a daily spending limit and the responsibility tick in Oak's form, or in your own terminal where the form cannot show. Auto mode shares the daily spending limit across buys, sends and deposits, automatic or manual, and runs only Oak's built-in 22-tool self-recipient list without asking each time; sends and off-list actions still wait for your yes in chat. Automatic trades pay the same Oak fee as manual ones. An automatic buy of a stock token, or of a coin that trades on a Hookr pool, still asks each time because Oak cannot yet test their sale, and collecting with `reinvest` in one step works only for claims Oak can check a minimum for, so for the others the agent collects first and then parks as two automatic steps. An automatic trade takes about two to three minutes to finish. Keep your agent's session open until the receipt shows final. A one-shot scheduled run can end before the trade is sent; when that happens nothing is sent and nothing is lost. The daily limit counts buys of coins, sends and deposits in full. A swap into USDG or ETH counts only its network fee, and the limit does not cap what a trade loses. The daily limit caps what goes out in a day; it does not cap what a sale loses or how far a coin falls after it is bought. A sell instruction is checked only when your agent wakes. Passing the sale check today does not mean the coin can be sold later. No limit holds where the agent can run commands on the computer with the key: on a hosted computer the key is not on your own machine, and on Grok Bot every Bot on the account shares it, so keep a small separate wallet there.

Plain ETH sends now also reach smart-account wallets whose program hands over to a second program, such as Coinbase Smart Wallet, keeping transaction tracing, exact delivery checks and chat confirmation.

Season 1 holding points include eligible `CHOP` positions and Pendle `PT` positions held before their term ends, refreshed hourly with the public top 10.

## Oak 0.5.1 updates

With auto mode on, a plain buy or sell runs automatically inside your daily spending limit. Oak explains when the confirmation box closes without an answer and auto mode stays unchanged, and when an automatic trade expires before it is sent with nothing signed. Existing eligibility and sale checks still apply. Keep your agent's session open until the receipt is final.

QHooks adds six read tools and swaps through Oak's own checks, with exact approvals and your yes in chat. QHooks charges a 1 percent trading fee; Oak adds no fee and names its launch wallet, `0x84b1B9e5D1cAfD9543E684BB39E9cbD478189EE2`, as referrer. Launches stay browser review links; Oak does not sign them.

Prices stamped up to 15 seconds ahead of your computer's clock are accepted. Season holding points include NVDA, TSLA, GOOGL and SNDK bought through Oak, from the first holding round after the 0.5.1 server update, capped at the net amount bought through Oak. Pons coins do not count yet. Points do not promise rewards or money.

The catalog has 807 callable tools across 40 projects, 28 listed tools and 62 bundled playbooks. Testnet has 47 callable tools, with 18 listed.
