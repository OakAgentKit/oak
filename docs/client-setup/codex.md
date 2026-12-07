# Codex Setup

Install Oak and connect the MCP below. The wallet creates itself on first use; your agent calls `account`, asks once whether you want a daily spending limit in USD, asks you to fund the wallet address with ETH on the named network, then re-checks `balances`. See [shared setup](README.md#shared-prerequisites-do-this-once) for identity registration, chat confirmation and optional backup guidance.

## 1. Add Oak to `~/.codex/config.toml`

Add the `oak` MCP server section to `~/.codex/config.toml`:

```toml
[mcp_servers.oak]
command = "oak"
args = ["mcp"]
```

## 2. Verify in Codex

Start a new Codex session and test a read and a previewed action:

1. **Read test:** *"Call `account`, `balances`, and `positions`."*
2. **Action test (`find_token` → `quote` → `swap` (prepare) → chat yes → `oak_execute`):** *"Verify TSLA with `find_token`, quote `10000000` USDG (`10 USDG`) to TSLA with `50` bps slippage, prepare `swap`, show its summary, `actionId` and expiry, and wait for my yes before `oak_execute`."*

## Safety & Custody Reminders

- Never invoke `oak init` or `oak export` from inside an agent shell tool call. Run wallet initialization, key export, and external-owner identity link signing exclusively in your own terminal.
- Outside auto mode, every action prepares a six-part summary and asks for your yes or no in chat (calling a listed action tool or `oak_prepare`, then calling `oak_execute` with `{"actionId": "<actionId>"}` after you say yes) before signing locally.

## Confirmation and current access

Oak has no subscription; reads are free, and some actions carry an Oak fee, always shown before you say yes. Hosted actions require a verified ERC-8004 identity (except the free `gloam_claim` action).
Outside auto mode, before signing an action, the agent prepares it (with a listed action tool or `oak_prepare`) and shows the six-part summary, `actionId`, and UTC expiry in chat; saying yes runs `oak_execute` with `{"actionId": "<actionId>"}`, which re-simulates, checks terms and your optional daily spending limit in USD (`oak_spending_limit`), and signs locally.
Read [shared confirmation guidance](README.md#confirmation-support) and [per-client MCP tool annotations](README.md#per-client-mcp-tool-annotations-and-approval-prompts) (`readOnlyHint: true` on `oak_prepare`, `destructiveHint: true` on `oak_execute`; `--dangerously-bypass-approvals-and-sandbox` / `--yolo`, `--ask-for-approval never`, or `--approve-for-me` skip Codex CLI's pre-tool prompt while chat confirmation remains required) before testing an action.

Auto mode in 0.5.2 uses a confirmed daily spending limit and Oak's fixed self-recipient list; sends and off-list actions still ask in chat. Read `skill/auto-mode` before automatic runs and `skill/daily-report` for the daily summary. See the [auto mode limits and responsibility notice](README.md#auto-mode-in-052).
