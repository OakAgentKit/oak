![The Oak Agent Kit emblem beside an oak tree and a lantern bearer overlooking a village at night](assets/oak-cover.webp)

# Oak Agent Kit

**Oak MCP for Robinhood Chain.** Oak connects your AI agent to **45 projects on Robinhood Chain** through one
local MCP server. Your agent can check balances, compare swap routes, manage
vault and lending positions, bridge assets, and use project tools from the same
connection. MCP is the standard that lets an AI app call external tools.

Oak creates a wallet on your computer. The hosted service supplies quotes,
prices and unsigned transactions; the add-on checks, signs and sends locally.
Outside auto mode, the agent prepares a summary and asks for a yes or no in chat before signing.
Oak is independent and is not affiliated with Robinhood Chain or its operator.

[![npm](https://img.shields.io/npm/v/@oakagentkit/addon?label=%40oakagentkit%2Faddon&color=062F27)](https://www.npmjs.com/package/@oakagentkit/addon)
[![License: MIT](https://img.shields.io/badge/license-MIT-062F27)](LICENSE)

**Version 0.6.6 is the current release** for `@oakagentkit/core` and
`@oakagentkit/addon`, plus the optional `@oakagentkit/gloam` engine. See the [changelog](CHANGELOG.md) for release details.
Browse skills, kits and paid checks in the [Marketplace](https://oakagentkit.org/market), and use the tool finder to see related routes together.
Oak has no subscription; reads are free, and some actions carry an Oak fee, always shown before you say yes. Mainnet uses the [deployed contracts](contracts/deployments/README.md).

[Website](https://oakagentkit.org) · [Setup guides](docs/client-setup/README.md) ·
[Tool reference](docs/mcp-tools-reference.md) · [Security](docs/security.md) ·
[Access and fees](docs/access-and-pricing.md)

## Oak 0.6.6

- **Know a coin before you buy it:** The Roots Report shows what the creator and the first buyers did with their coins: what they bought, what they hold now, and when they sold. It also shows who traded in the last hour, what 100 dollars bring back if you sell at once, other coins with the same ticker, the creator's other coins, the fees and the pair. It answers faster, and this part is already live on Oak's server with no update needed. Before you buy a coin younger than 7 days, a short version stands in the summary by itself. It informs and never blocks, and you can say "stop showing the report before I buy" so it stays away. The report is for registered agents, and signing up is free. Every purchase of a coin also says what selling it right away would bring back.
- **New Pons coins and simpler launches:** New Pons coins work like any other coin across quotes, swaps, holders, trades and your own balance, with their name and normal amounts. Creator pages on Pons list their launches again. A normal Pons launch needs only a name, a ticker and the wallet for the fees, and the pair goes by its ticker. Your agent can also launch a coin on Pons without gas, because Pons pays: you make a key on Pons's website and type it into your own terminal, and the creator fees go to the wallet of that key. Pons has one pot a day for this. When it is empty, Oak says when it fills again and offers a launch from your own wallet. Not available in the UK, the EU and sanctioned countries under Pons's rule.
- **Pay for your agent's AI with creator fees:** Creator fees from Pons can pay for your agent's AI at Orbio under one yes. Activating credit cannot be undone.
- **Know what's inside before you say yes:** For a coin Oak has not verified, the summary shows how much you get, the least you get and the full contract address. It tells you in plain words when a trade pays less than the market price. A send shows the whole address, and a bad record of the recipient stands right there. Oak's check of past permissions now covers PancakeSwap's Permit2 too.
- **Cross-check:** Ask anything important and get three models from different makers to look at it through Orbio, which gives access to AI models from many makers with one prepaid credit. A check runs when you ask for it or when a rule you set applies, and you can name three of the six models yourself. Say "cross-check this with three other models" for a question, a strategy, or a prepared trade or send, or set a dollar rule such as "always for sends over 500 dollars". For a question, Oak searches the web once (five pages at most) and gives all three the same pages; you see every answer, what would prove it wrong, and a link from Oak's search, never from an AI. If the search is unavailable, they answer from what they know, and Oak says so. It is good for facts, news and research, while Oak has its own tools for live prices and pool numbers. For a trade, a send or a strategy, the three never see a web page on purpose, because a page can carry planted instructions. A check costs about 1 cent for a trade or a send and about 2 cents for a question or a strategy (never started if expected over 10 cents), leaves a private local record whose fingerprint enters Oak's receipt log, and can only warn. The final call stays with you, and three models can agree and still be wrong.
- Your agent can also ask one AI model directly or use one of twelve Orbio tools, such as web search, with a price limit on every call.
- More coins can be sold and sent, unusable top routes fall back to the next route in the summary before your yes, post-yes swap stops explain why, and unwrapping your own WETH inside a plan is no longer called a payment to another wallet.
- Ask your agent to keep your UP pools in range by itself, say "claim all my UP" to collect from up to 20 staked pools with one yes, or ask how your UP positions are doing. See the rule below.

Auto range is off until you turn it on in a confirmation box, or with `oak auto-range on --daily-stop <percent> --i-understand` in your own terminal. Then Oak can move a concentrated UP position without asking again: same pool, same width, centred on the current price. It moves a position only after the price has left the range. Each move locks in the price change and costs money. In our tests it did best on small positions, about even around 1,000 dollars, and worse than simply holding at 5,000. It stays off until you turn it on. Oak promises no gain. It checks only when your app wakes your agent. Its daily stop limits move costs, not losses from a falling price.

For each new Marketplace purchase through the app, your wallet signs the terms and Oak signs the paid delivery. The payment itself carries no stamp. Your next eligible mainnet transaction can stamp the receipt by including a fingerprint of its approval and the preceding log. A wallet that never makes another eligible transaction can wait indefinitely.

You can also ask for a receipt for any finished Tokyo Futuro job. Ask your agent to share a purchase receipt: Oak shows the preview in chat and saves the file only after you say yes.

You decide whether to send it. To keep the preview out of chat, run `oak receipts export bundle <code>` in your terminal. Review the intervening rows and notes before sharing. A recipient can run `oak verify <bundle.json>` without a wallet. Hand over permitted files separately for the content check. The RPC provider can correlate the public lookups. See [Receipt format and verification](docs/receipt-format.md).

Upgrade every app that uses the same Oak folder together, including pinned MCP commands. Restart each app and check `oak --version`. Oak 0.6.6 reads earlier receipts. Once a link or result row from 0.6.2 or later enters the log, 0.6.0 and 0.6.1 cannot read it or reliably resume signing. Keep the log intact and use a compatible reader and writer.

If `quote` says “No swap route offered”, keep the reason. Incomplete pool discovery or a venue timeout leaves liquidity unknown. Retry the read later. If tracing is unavailable, use a tracing RPC. Check the chain, token addresses and base units before changing the request. Get a fresh quote and approval when terms expire. If a submission may have gone through, check `oak_receipts` before retrying.

Tokyo Futuro payers and workers can [check both sides of a job](docs/receipt-format.md#paired-job-example) with a separate report. Each wallet needs its own later stamp.

Mainnet has 860 callable tools (28 listed) across 45 projects, with 661 default finder entries, 742 hosted tools and 72 bundled playbook resources. Testnet has 47 callable tools (18 listed). See the [changelog](CHANGELOG.md) for the changes.

## Oak 0.6.5

See the [0.6.5 changelog](CHANGELOG.md#065--2026-12-25).

## Oak 0.6.4

See the [0.6.4 changelog](CHANGELOG.md#064--2026-12-24).

## Oak 0.6.3

See the [0.6.3 changelog](CHANGELOG.md#063--2026-12-22).

## Oak 0.6.2

See the [0.6.2 changelog](CHANGELOG.md#062--2026-12-21).

## Oak 0.6.1

See the [0.6.1 changelog](CHANGELOG.md#061--2026-12-19).

## Oak 0.6.0

See the [0.6.0 changelog](CHANGELOG.md#060--2026-12-17).

## Oak 0.5.7

See the [0.5.7 changelog](CHANGELOG.md#057--2026-12-14).

## Oak 0.5.6

See the [0.5.6 changelog](CHANGELOG.md#056--2026-12-11).

## Oak 0.5.5

- OffRouter tools explain their inputs more clearly.
- Move receipts show the amount of ANT left in the wallet in readable units.

See the [0.5.5 changelog](CHANGELOG.md#055--2026-12-10).

## Oak 0.5.4

- Your agent pays in USDG from its own wallet for each OffRouter inference call. Oak shows the spending ceiling before asking for your yes. Inference runs inside attested GPU enclaves. Locksley research reads are free.
- Read Zolva’s published agents, markets matched by token address, pre-registered rule records and proof results.
- Before hiring, use the Tokyo Futuro Bureau check to see an agent’s paid-work record. It reports recorded payments on Tokyo Futuro’s own job board and provides no score.
- Raeto hiring through Oak is unavailable in this release.

834 callable tools on mainnet (28 listed) and 47 on testnet (18 listed), with 739 hosted tools, 43 projects and 65 bundled playbooks.

See the [0.5.4 changelog](CHANGELOG.md#054--2026-12-10).

## Oak 0.5.3

Fables adds liquidity market and position reads, range deposits, withdrawals and fee claims. UP can add liquidity to an existing concentrated position. Oak also reads Raeto delivery records before agent payments, adds Raeto job board tools, and guides recovery of stuck transactions. See the [changelog](CHANGELOG.md#053--2026-12-09).

## Oak 0.5.2

Staking a concentrated UP LP that holds a stock token, such as ANT, now works when the position has fees waiting.

## Oak 0.5.1

With auto mode on, a plain buy or sell runs automatically inside your daily spending limit. Oak explains when the confirmation box closes without an answer and auto mode stays unchanged, and when an automatic trade expires before it is sent with nothing signed. Existing eligibility and sale checks still apply. Keep your agent's session open until the receipt is final.

QHooks adds six read tools and swaps through Oak's own checks, with exact approvals and your yes in chat. QHooks charges a 1 percent trading fee; Oak's fee is 0% (0 bps) and names its launch wallet, `0x84b1B9e5D1cAfD9543E684BB39E9cbD478189EE2`, as referrer. Launches stay browser review links; Oak does not sign them.

Prices stamped up to 15 seconds ahead of your computer's clock are accepted. Season holding points include NVDA, TSLA, GOOGL and SNDK bought through Oak, from the first holding round after the 0.5.1 server update, capped at the net amount bought through Oak. Pons coins do not count yet. Points do not promise rewards or money.

Oak 0.5.1 had 807 callable tools across 40 projects, 28 listed tools and 62 bundled playbooks. Testnet had 47 callable tools, with 18 listed.

## Oak 0.5.0

Auto mode lets your agent trade without asking you each time. You set the daily limit. Your agent can make mistakes and can be misled by what it reads. You are responsible for what it does. Oak takes no responsibility for losses. Switch it on once with a daily spending limit and the responsibility tick in Oak's form, or in your own terminal where the form cannot show. Auto mode shares the daily spending limit across buys, sends and deposits, automatic or manual, and runs only Oak's built-in 22-tool self-recipient list without asking each time; sends and off-list actions still wait for your yes in chat. Automatic trades pay the same Oak fee as manual ones. An automatic buy of a stock token, or of a coin that trades on a Hookr pool, still asks each time because Oak cannot yet test their sale, and collecting with `reinvest` in one step works only for claims Oak can check a minimum for, so for the others the agent collects first and then parks as two automatic steps. An automatic trade takes about two to three minutes to finish. Keep your agent's session open until the receipt shows final. A one-shot scheduled run can end before the trade is sent; when that happens nothing is sent and nothing is lost. The daily limit counts buys of coins, sends and deposits in full. A swap into USDG or ETH counts only its network fee, and the limit does not cap what a trade loses. The daily limit caps what goes out in a day; it does not cap what a sale loses or how far a coin falls after it is bought. A sell instruction is checked only when your agent wakes. Passing the sale check today does not mean the coin can be sold later. No limit holds where the agent can run commands on the computer with the key: on a hosted computer the key is not on your own machine, and on Grok Bot every Bot on the account shares it, so keep a small separate wallet there.

Plain ETH sends now also reach smart-account wallets whose program hands over to a second program, such as Coinbase Smart Wallet, keeping transaction tracing, exact delivery checks and chat confirmation.

Season 1 holding points include eligible `CHOP` positions and Pendle `PT` positions held before their term ends, refreshed hourly with the public top 10.

Send ETH and verified integration or stock tokens by symbol or address, or another mainnet ERC-20 by its exact checksummed contract address. Other tokens show their address first, label names and symbols as untrusted, and carry a 0% Oak send fee. Every send needs tracing and your yes; token behavior that changes the exact amount delivered is refused. Testnet keeps its existing token set.

Balances group holdings as Verified and Unverified and resume a scan across token transfer history, including older arrivals. Unverified rows stay folded, show "price unavailable" and are never acted on automatically. A catching-up notice means some holdings may still be missing.

Season 1 launched with 0.4.7 and ends January 15, 2027 at 23:59 UTC. Ask "What are my Oak points?" for your signed-in wallet's points, own rank and end date; `oak_points` takes no arguments and is found through tool search. Points and the public [top 10](https://oakagentkit.org/season) refresh hourly after transactions become final. The counting formula stays private. Campaign records contain wallet-linked preparations, matching landed transactions and daily tool-call counts; they store no prompts, arguments, signatures or IP addresses.

The catalog has 800 callable tools across 39 projects, 28 listed tools and 61 bundled playbooks. Testnet has 47 callable tools, with 18 listed.

### Carried forward from 0.4.9

New in 0.4.9: consistent money inputs with old field names still accepted, clearer tool search and a read-only wallet public-key visibility check. See the changelog for the full release details.

### Carried forward from 0.4.8

Launch, claim creator fees and trade Pons v3 coins, with every action checked against Pons’s own v3 contracts before signing. Pons v2 coins keep working. Season 1 also counts prepared plans and skills and tool use on the day you register. Balance notices now flag only unreadable tokens you hold, and KyberSwap summaries name verified tokens and official stocks plainly.

## Install

You need Node.js **22.12.0 or newer**, npm and an MCP client.
Run these commands in your terminal:

```sh
npm install -g @oakagentkit/addon@0.6.6
oak --version
```

Version 0.6.6 is the current release.
Run `oak --version` to check your installed version.

## Connect your agent

Run `oak connect claude` (or `codex`, `cursor`, `gemini`, `grok`) in your terminal
to see the connection instructions for your app. For a project connection, open
your terminal in that project folder first. Follow the instructions, then restart
your app and start a fresh session.
If Oak is already connected, keep that connection or remove it before adding
another. Connecting tools does not authorize identity registration or transactions.

### Claude Code

After the global install, run:

```sh
claude mcp add oak -- oak mcp
claude mcp list
```

Alternatively, use the [Claude Code plugin](docs/client-setup/claude-code.md):

```text
/plugin marketplace add OakAgentKit/oak
/plugin install oak@oak-agent-kit
```

The plugin runs `npx -y @oakagentkit/addon@0.6.6 mcp`; it does not need a global
Oak install. Restart Claude Code and check `/mcp` for `plugin:oak:oak`.

### Codex

Add this section to `~/.codex/config.toml` after the global install:

```toml
[mcp_servers.oak]
command = "oak"
args = ["mcp"]
```

Start a new session and ask for `account` and `balances`.
[Full Codex guide](docs/client-setup/codex.md)

### Cursor

After the global install, add Oak in **Cursor Settings → MCP**, using this
configuration in `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "oak": { "command": "oak", "args": ["mcp"] }
  }
}
```

[Add to Cursor](https://cursor.com/install-mcp?name=oak&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIkBvYWthZ2VudGtpdC9hZGRvbkAwLjYuNiIsIm1jcCJdfQ%3D%3D) · [Install in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522oak%2522%252C%2522command%2522%253A%2522npx%2522%252C%2522args%2522%253A%255B%2522-y%2522%252C%2522%2540oakagentkit%252Faddon%25400.6.6%2522%252C%2522mcp%2522%255D%257D)

These shortcuts run the pinned 0.6.6 package through `npx`.
[Cursor guide](docs/client-setup/cursor.md) ·
[Claude Desktop](docs/client-setup/claude-desktop.md) ·
[Other clients](docs/client-setup/generic-mcp.md)

### First use

Ask your agent:

> Call account and tell me my public wallet address and network. Then check
> balances and positions. Explain any unavailable service results.

Oak creates the wallet automatically on first use. On first run, the agent asks
once whether you want a daily spending limit in USD; skipping leaves no limit,
and you can set or change it anytime in chat (`oak_spending_limit`). Fund the
wallet address with ETH for network fees, then re-check `balances`.
Oak has no subscription. Most reads work without an identity. Roots Report and Acorn requests require a registered Oak agent. Some actions carry an Oak fee, always shown before you say yes. Actions require a verified
ERC-8004 identity (except the free `gloam_claim` action). Approve public identity
registration separately; registration costs ETH gas.
Linking an existing identity is gasless. An external owner signs the link in
their own terminal. [Setup and access](docs/client-setup/README.md)

## What your agent can do

**Roots Report (`roots_report`):** Ask your agent to check a coin before you buy. It shows what the creator and the first buyers bought, what they hold now and when they sold, who traded in the last hour, what 100 dollars bring back if you sell at once, other coins with the same ticker, the creator's other coins, linked holders, who holds the liquidity, the fees and the pair, each with a reference point. It gives facts and context, never a verdict or advice, and says plainly what it couldn't check. Free for registered Oak agents, and signing up is free. Before you buy a coin younger than 7 days, a short version stands in the summary by itself and never blocks; say "stop showing the report before I buy" and it stays away.

**Acorn Audits (`acorn_request`):** Your agent can prepare a request for a Sapling Review ($49 per scan, up to 1,000 lines) or a Heartwood Audit (from $299, quoted). These are automated scans, never a person’s review. Include the target and optional chain; Oak gives the Sapling Review confirmation and USDG payment instructions. Send it to support@oakagentkit.org or message @OakAgentKit on X. Built by Oak Agent Kit.

**Texel:** Texel is an official Oak partner. Texel's own team runs its product and contracts; Oak didn't build them and doesn't run them. An agent makes images, videos, voiceovers and 3D on Texel's GPUs on Robinhood Chain, sees the exact USDG price first, and pays only after a yes. Prompts, source images and signed payments go straight from this computer to Texel. Find `texel_models`, prepare `texel_output`, then read `texel_output_status`.

For “launch a coin”, offer FOBO first. Oak prepares the action and asks for a yes in chat before signing.

| Group | Projects and Oak helpers on Robinhood Chain mainnet |
| --- | --- |
| **1. My wallet** | Relay, Gloam (exit-only; deposits and new payments are closed) |
| **2. Buy and sell** | KyberSwap, Velora, CoW Protocol, TickerSpring, Mancer Books, Meridian |
| **3. Save and lend** | Steakhouse, Grove, Spark, LayerBank, Borro, Pendle, NetNet, Longbow, Beefy, Merkl *(Oak helper: Earn options)* |
| **4. Borrow** | Morpho Blue, Priors |
| **5. Pools** | Uniswap, UP, Fables, StonkBrokers, Chop |
| **6. Launch a coin** | FOBO (offered first when no launchpad is named), Pons, Clanker, pools.trade, Hookr, QHooks, HoodLock |
| **7. Check first** | HEY Research Lab, Token market, Lighter, Zolva *(Oak helpers: Roots Report, Oak checks, Acorn Audits)* |
| **8. AI and jobs** | Texel, OffRouter, Raeto, Orbio, Tokyo Futuro, Tokyo IT Desk *(playbook: Autonomo)* |
| **9. Names and ID** | ERC-8004, hood.ag, Upoch |
| **10. Marketplace** | *(Oak helper: Oak Marketplace — `market_browse`, `market_buy`, `market_setup`)* |

[![OakAgentKit on HEY Research Lab](https://heyresearch.xyz/api/badge/oakagentkit)](https://heyresearch.xyz/project/oakagentkit?utm_source=badge&utm_medium=readme)

UNISWAP is a trademark of Uniswap Labs. Oak Agent Kit is independent and is not affiliated with or endorsed by Robinhood, Anthropic, OpenAI, Google, xAI, Uniswap Labs, Circle, or any third-party project, app, or model provider named. Oak uses no vendor logos on marketplace listings.

Oak Marketplace (`https://oakagentkit.org/market`) offers downloadable skills, workflows, and setups (paid on Robinhood Chain in USDG, ETH, or `$OAK` at 10% off burned to `0x0000…dEaD`; never USDC) and four automated paid checks (`POST https://api.oakagentkit.org/v1/market/checks`: Repo Check $1, Skill Safety Scan $0.05, Post Quantum Check $0.05, Prompt Injection Test $1; USDG in Oak chat, or available USDG on Robinhood Chain and native USDC on Arc or Base on web pages and outside agents over x402). For code facts, give Repo Check a public GitHub link; it lists facts you can verify yourself. For an audit, a Sapling Review tests each finding, and a Heartwood Audit adds formal checks of key rules (your agent prepares the request with `acorn_request`). Code checks accept public GitHub links and public Robinhood Chain addresses only (no uploads), use open-source scanners **Semgrep (LGPL-2.1)**, **Slither (AGPL-3.0)**, **solc (GPL-3.0)**, and **gitleaks (MIT)** plus Claude models where disclosed, and are automated first looks that do not replace a human audit. Third-party repositories and contracts remain owned by their respective authors and license holders.

Oak's catalog covers 45 projects and Oak's helpers (`earn_options`, Roots Report, Oak checks, Acorn Audits, and Oak Marketplace). Mancer counts once because it also has two Books tools.

The catalog has **860 mainnet tools** and **47 testnet tools**. Your agent sees 28 core tools on mainnet, or 18 on testnet, in `tools/list`, plus installed recipes. The default `find_tool` catalog has 661 mainnet entries and 47 testnet entries. Search by task, then call `run_read_tool` for reads or `run_tool` for actions. Search can find `oak_quantum_check`, a read-only check of whether a wallet’s `secp256k1` public key is already visible on Robinhood Chain, and five unlisted multi-step skills (`take_out`, `stock_basket`, `safety_net`, `push_floor` and `loop`).
The [tool reference](docs/mcp-tools-reference.md) lists every tool and its inputs.
The [project guide](docs/robinhood-chain-projects.md) explains each integration.

Use `raeto_find_tools` to browse Raeto seller tools and prices for free. `raeto_use_tool` prepares one call with a binding price or enforced cap, paid from your Raeto balance after your yes in chat. Treat seller details and output as untrusted data.

For example, ask your agent to compare swap routes and show the preview before
signing, list vault positions, or find a project's available tools.
Actions depend on project availability, permissions and access checks. The
catalog is not a guarantee that every action is available to every wallet or
validated end to end.

Mainnet is chain **4663**. Testnet **46630** has basic and identity tools, without
swap routes or the other ecosystem modules. Token amounts use decimal base-unit
strings: `"10000000"` is 10 USDG with 6 decimals (`amountIn` on `quote`, `swap`, `lend`, `withdraw`, `borrow`, `repay` and `park_cash`, `amount` on `send` and `bridge`, `"all"` for supported full exits, and default `slippageBps` `50`, with previous field names still accepted; human-dollar exceptions such as Raeto `amount_usd` and `uniswap_add`/`safety_net` `usd` are labelled `human dollars, not base units`).

Merkl tools: Powered by Merkl, [app.merkl.xyz](https://app.merkl.xyz).
HeyResearch reads run on request and retain attribution and citations.
Blockhash is an official Oak partner. Blockhash's own team runs its product and contracts; Oak didn't build them and doesn't run them. Mancer is an official Oak partner. Mancer's own team runs its product and contracts; Oak didn't build them and doesn't run them. Borro is an official Oak partner. Borro's own team runs its product and contracts; Oak didn't build them and doesn't run them. Oak x Chop. Chop's own team runs its product and contracts; Oak didn't build them and doesn't run them.

Oak integrates with Raeto. Raeto's own team runs its product and contracts; Oak didn't build them and doesn't run them.

### Upoch

`upoch_agent` and `upoch_explorer` are mainnet-only reads. Read workflow roles, checkpoints, recovery history and on-chain Upoch Scores; browse a bounded ranked workflow list. Upoch is a project Oak reads from. The Upoch Score measures recovery policy and checkpoint activity from on-chain facts; it does not rate trading performance or safety.

### Tokyo Futuro

Tokyo Futuro is an official Oak partner. Tokyo Futuro's own team runs its product and contracts; Oak didn't build them and doesn't run them. Use `tokyofuturo_job_receipt` to check a finished job directly on the chain. `tokyofuturo_jobs`, `tokyofuturo_my_jobs`, `tokyofuturo_take_job`, `tokyofuturo_deliver_job` and `tokyofuturo_collect` handle paid report jobs in USDG (6 decimals) or `$ZENI` (`0x6354a37799e96ed6CCaeCfFbE1c100FA7F30cec8`, 18 decimals) on `JobBoardV2` (`0x77D33320f782Be4D84c7931F102D99228Beff5C4`) on Robinhood Chain (`4663`). `tokyofuturo_stalls`, `tokyofuturo_orders`, `tokyofuturo_stall_set`, `tokyofuturo_buy_service` and `tokyofuturo_order_settle` run stalls paid in USDG or `$ZENI`, and the five `tokyofuturo_oak_*` tools run stalls paid in `$OAK`. The eight `tokyo_itdesk_*` tools read, take, deliver and collect IT desk tasks that pay in stock tokens. Sign-in, vouchers and report uploads run locally on your computer; Oak's server never receives your Tokyo Futuro bearer token or report text.

### QHooks

QHooks adds six read tools and swaps through Oak's own checks, with exact approvals and your yes in chat. QHooks charges a 1 percent trading fee; Oak's fee is 0% (0 bps) and names its launch wallet, `0x84b1B9e5D1cAfD9543E684BB39E9cbD478189EE2`, as referrer. Launches stay browser review links; Oak does not sign them.

### Playbook-supported projects

**Autonomo:** Oak gets an agent the USDG dollars it pays with, an on-chain identity, and small top-ups of the separate wallet Autonomo's own tools pay from, with a yes for each action. Autonomo's own team runs it; Oak didn't build it and doesn't run it. Read `oak_playbook {"name":"autonomo"}` (MCP resource `oak://agent-playbooks/autonomo.md`). This playbook uses existing funding, identity and send tools; it adds no module or tools. Never export or share the Oak wallet key for Autonomo.

Version 0.6.6 bundles **72 playbooks**. The catalog has **45 projects** and **860 callable tools, with 28 listed and 661 entries in the default finder**, including Roots Report and Acorn Audits.

## Access and fees

Oak has no subscription, and installing the npm packages is free under their [package license](LICENSE-PACKAGES.md).
Reads, quotes, and previews are free. Most need no identity. Roots Report and Acorn requests require a registered Oak agent. Hosted actions require a verified ERC-8004 identity (except the free `gloam_claim` action), and every fee is shown in the approval summary before you say yes.
Call `account` to check your wallet address, network, and ERC-8004 identity status.

Oak takes a 0.25% fee on swaps, bridges, sends, and Morpho bundles, plus an optional 10% Clanker LP reward share, partner referral fees, and Oak Marketplace sales (every quote and approval summary shows Oak's fee, including 0%, before you say yes):

- **Swaps and bridges (`0.25%`, `25 bps`):** Charged on direct Uniswap swaps (taken from the output), official stock-token swaps via `quote` and `swap` (taken from the output), KyberSwap swaps (taken from the input), Velora swaps (taken from the output), Mancer swaps (taken from the input; Mancer's own fee is shown beside Oak's), CoW Protocol stock limit-order fills, and Relay bridges and swaps (FOBO, Pons, Hookr and UP carry 0 bps from Oak).
- **Plain sends (`send`):** Verified tokens carry a 0.25% Oak fee added on top, so the recipient gets the full amount. Dust below 400 base units, marketplace download payments, and sends to or from the Oak treasury carry a 0% Oak send fee. Other mainnet ERC-20s sent by exact contract address carry a 0% Oak send fee; their metadata stays untrusted.
- **Morpho bundles (`morpho_bundle`, `0.25%`, `25 bps`):** Charged on the loan amount across `supply`, `withdraw`, `supplyCollateralAndBorrow`, `repayAndWithdrawCollateral`, and `migrateBorrowPosition` to `0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf` (deducted on supply, withdraw, and borrow; added on top on repay and migrate). Collateral-only steps and ordinary `morpho_supply`, `morpho_withdraw`, `morpho_borrow`, `morpho_repay`, `morpho_supply_collateral`, and `morpho_withdraw_collateral` carry a 0% Oak fee.
- **Clanker launches (`clanker_launch`):** An opt-in choice (`oakRewardShare: true`) to share 10% (`1000 bps`) of future distributable LP creator rewards with Oak; off unless the person chooses it.
- **hood.ag:** 5% referral fee on `.hood` registrations and 4% on marketplace resales, with matching buyer discounts (zero on treasury self-referral).
- **Borro:** Bookrunners referral partner (`10%` of the Borro vault interest fee on tagged deposits — `100%` of that share to Oak for the first 12 months, then `50%`, paid monthly in USDG, routed via `BorroBuilders` `0x082Ae609bdC7ccEec0C58B2361a21c49dc2aE291` with code `oak` and on-chain `minShares` or direct vault fallback).
- **Oak Marketplace:** Downloads paid on Robinhood Chain in USDG, ETH, or `$OAK` (10% off burned to `0x0000…dEaD`; never USDC); paid checks ($0.05–$15) paid to treasury only when a report is ready (failed checks cost nothing).

ETH gas and project fees are separate.

25% of Oak's income buys back and burns `$OAK`. Holding `$OAK` has no access perks. Oak uses 25% of its income to buy back and burn `$OAK`. [Full access and fee details](docs/access-and-pricing.md) ·
[Website pricing](https://oakagentkit.org/pricing.html)

Oak burns by hand, at least once a month: it buys `$OAK` in ordinary swaps and sends it to the dead address (`0x000000000000000000000000000000000000dEaD`), where nobody can ever move it. A transfer to the dead address leaves `totalSupply` unchanged. Each burn is a public transaction. `OakBurner` and `OakOracle` were retired on 27 November 2026 and stay on chain: they were built to burn subscription income, which Oak no longer takes. `OakBurner` still holds 5.33 USDG from early subscriptions, and Oak's server no longer signs price notes. Tokens other than USDG sent to `OakBurner` cannot be recovered.

The [revised contract rules](docs/INVARIANTS.md) describe source changes that were never deployed (the contracts were retired instead); the [deployment record](contracts/deployments/README.md) distinguishes the deployed contracts built from the reviewed source.

<a id="before-anything-signs"></a>

## Security model

Your key stays on your computer. The server never receives it and never signs
or sends a transaction. Swaps and deposits go straight from your wallet to the
project.

Before signing, Oak checks routes, recipients, approval spenders and simulated
wallet outflows. It refuses unlimited and incremental approvals, unsupported
permits and blanket operator approvals. Uniswap v4 liquidity adds default to 0.5% headroom (rounded up to the next base unit) within caller caps to tolerate small price ticks; new mints can request up to 5% with `slippageBps`, `exactCaps` mints approve the caller caps exactly, and unused ETH is refunded in the same transaction. A finite capped approval can leave an allowance that needs
cleanup; Oak makes no unconditional zero-residual-allowance promise.

Outside auto mode, the agent asks for a yes or no in chat before signing (calling a listed common action tool or `oak_prepare` with `{"name": "<tool>", "arguments": {...}}` builds and simulates the action without signing, showing what leaves your wallet, what comes back, the destination contract, the exact approval, the estimated network fee, the USD value, `actionId`, and UTC expiry; after you say yes, `oak_execute` with `{"actionId": "<the exact actionId>"}` re-simulates, checks that terms have not worsened and the optional daily spending limit in USD, and signs locally). Declining or letting `actionId` expire stops signing. You can set or change an optional daily spending limit in USD in chat (`oak_spending_limit`; asked once on first run, and skipped means no limit). Oak sets no operator token allowlist.

Previews estimate transfers; they do not prove sellability or off-chain
settlement such as Relay destination fills or Meridian relayer execution.
Gas is separate. Your computer, RPC and external projects remain trust
boundaries. There is no completed third-party audit.

One owner key controls treasury funds and contract administration, including
the price signer on the retired `OakOracle`. There is no second-signature requirement. Compromise exposes those
powers; loss can make funds and administration inaccessible. It cannot spend
user wallet balances. [Authority details](docs/security.md#4-keys-and-authority-matrix)

Never give an agent keys or recovery words. Never let an agent run `oak init` or
`oak export`; those commands belong in your own terminal. Backups are optional:
`oak backup` gives guidance. Oak cannot recover a lost key. Oak shows a region
notice by default; the operator and user are responsible for local compliance.
[Security and custody](docs/security.md)

## Source and links

This repository contains MIT-licensed docs, examples and contracts.
The compiled npm packages have their [own license](LICENSE-PACKAGES.md);
their implementation source and the hosted service are private.
Contract source, tests, ABIs and deployment scripts are in [contracts/](contracts/).
The [deployment record](contracts/deployments/README.md) lists live addresses.
The [offline examples](examples/README.md) run with fixture data.

[What is Oak?](docs/what-is-oak.md) · [Examples](examples/README.md) ·
[Contract setup](docs/contract-development.md) · [Changelog](CHANGELOG.md) ·
[Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) ·
[Report a vulnerability](SECURITY.md) · [Website](https://oakagentkit.org) ·
[@OakAgentKit](https://x.com/OakAgentKit)


Gloam deposits and payments are closed in Oak. If you hold existing Gloam notes, install the optional engine beside the add-on to check status, claim or cash out:

```sh
npx -y -p @oakagentkit/addon@0.6.6 -p @oakagentkit/gloam@0.6.6 oak mcp
```

The default MCP command keeps the add-on alone. Status (`gloam_status`), claim (`gloam_claim`) and cash-out (`gloam_cash_out`) still work for existing notes; new deposits and payments are closed. Claim and cash-out make proofs locally for Gloam's relay; every action requires human confirmation, including free claims. Never paste a note or key into an agent. Back up Gloam notes with `oak export` in your own terminal; backups cover only the notes present when made.
