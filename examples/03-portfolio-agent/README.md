# 03 — Read a portfolio across projects

Goal: make only `balances` and `positions` calls, preserve each token's address,
symbol, decimals, chain ID and base-unit amount, and display human amounts using
integer arithmetic. An `unavailable` balance stays `unavailable`, with its token
metadata and any explanation preserved; it is never displayed as zero.
Positions retain their project/module and any error rows.
Oak 0.5.1's MCP `structuredContent` exposes balances under `items`; the example
also accepts the older array text form. Setup next steps and funding summaries
remain visible when the balance response includes them.

Prerequisites: Node 22 and the [packed-package installation](../README.md).
Fixtures need no wallet, RPC or funds. Optional live reads require a local
mainnet wallet and published service URL; no ERC-8004 identity is required for
these reads. Oak has no subscription; reads are free, and some actions carry an Oak fee, always shown before you say yes. Project coverage depends on the installed release.
Hosted `positions` cannot read Gloam notes because Gloam has no positions reader; use local `gloam_status` for those notes.

From the installed examples directory:

```sh
npm run portfolio
node --test 03-portfolio-agent/example.test.mjs
```

Measured 0.5.1 fixture output: 25 USDG (`25000000` base units), positions
labelled `steakhouse`, `morpho` and `uniswap`, and a warning that UP holdings
could not be read. The fixture seeds HOOKR as a known-held token, but 0.5.1
reports its failed balance read in the balance response’s `discoveryNotice`
and omits the HOOKR row. The example preserves that notice verbatim:
`1 balance could not be read; try again.` Tests check the notice and omitted row.
This fixture's RPC also lacks transfer-log support, so the notice includes
`This RPC connection cannot read token transfer logs; discovered holdings may be incomplete.`
Synthetic unavailable-row coverage remains for responses that supply such rows.
The tests also
serve explicit zero ZENI and FOBO wallet balances (omitted by Oak), a failed
HOOKR balance read, and an unavailable project whose warning survives.
Coverage fields
`incomplete`, `notIndexed` and per-program status remain visible even when the
reader supplies no error position row. Missing coverage is never counted as a
successful empty portfolio. Live positions
and module availability will differ; this is an inventory, not a valuation or
an investment recommendation. No model API, deposits, swaps or rebalancing run.

This example stays read-only. To act on a portfolio, use the separate
[swap approval example](../02-preview-sign-swap/): prepare the proposed action,
read its plain summary, ask the person for yes or no, and only after yes call
`oak_execute` with the exact prepared `actionId`. Reading a portfolio does not
give permission to rebalance it.

With 0.5.1, the local holdings scan and FOBO reads make three `getBlock`,
three `getChainId` and six `readContract` calls in this fixture. Four contract
reads are batched holdings probes; the others are FOBO `orderCount` and
`getOrder`. Quote state uses a disposable fixture HOME; holdings checkpoints
stay in memory, and fixture close removes its own temporary directory.
