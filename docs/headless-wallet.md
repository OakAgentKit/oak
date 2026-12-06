# Headless wallet support

Oak creates a wallet automatically when `oak mcp`, `oak address`, or another wallet command first runs. There are no recovery-word challenges or passphrase prompts. The agent calls `account`, relays the public address and selected network, asks you to fund it with a little ETH for gas and USDG, then calls `balances` again after you fund it.

The private key stays local in `~/.oak/wallet.enc` (AES-256-GCM, `0600`, inside `~/.oak` at `0700`). A random encryption key is stored in macOS Keychain, Linux persistent Secret Service, or Windows Credential Manager when available. Otherwise Oak saves a random file key in the same owner-only directory (`wallet-key-<id>`, `0600`). This fallback relies on your OS account and filesystem permissions: someone who can read both files can unlock the wallet. No passphrase is requested. Keep only the funds your agent needs.

Later runs reuse the wallet. A corrupt wallet or unavailable existing keychain never creates a replacement. Existing keychain and passphrase wallets keep their format; legacy passphrase wallets still need terminal unlock and cannot run piped MCP.

Backups are optional. When you hold more than pocket change, run `oak export` **in your own terminal, never through the agent** and keep the exported key offline. `oak backup` prints guidance without unlocking or exporting anything. Automatic wallets have no recovery phrase. `oak init --recover` accepts an exported private key or a legacy 24-word phrase, hidden in your terminal; `--replace` preserves the previous encrypted wallet. Oak cannot recover a lost key.

## Existing passphrase wallets and optional migration

An existing keychain wallet needs access to its original persistent OS keychain. New automatic wallets also support owner-only file storage.
On Linux, install and unlock Secret Service in the same user and D-Bus session as the MCP client.
macOS uses Keychain; Windows uses Credential Manager.
Verify `oak address` in your own terminal before connecting your MCP client.
A passphrase-only wallet supports interactive CLI use in your terminal; it cannot start a piped `oak mcp` process.

Run `oak init`, recovery and `oak export` yourself in your own terminal, never through an agent or agent-allocated PTY.
Never put a passphrase, private key or recovery words in tool arguments, environment variables or chat.
To migrate a passphrase wallet, configure a persistent keychain, then run `oak init --recover --replace` yourself.
Confirm the recovered address, keep the encrypted backup, and store your recovery words offline.
Recovery restores the same wallet and sends no transaction. Oak cannot recover a lost key.

Starting `oak mcp` reconciles pending transactions and checks ERC-8004 identity status.
Oak has no subscription; reads are free, and some actions carry an Oak fee, always shown before you say yes. There is no subscription renewal.
Use the [client setup prerequisites](client-setup/README.md) before connecting a host.

## Signing confirmations and daily spending limit

Outside auto mode, headless wallet creation does not skip chat confirmation.
Outside auto mode, every action is prepared first with a listed common action tool or `oak_prepare`.
The agent shows the six-part summary, `actionId`, and UTC expiry in chat
and asks for a yes or no. After you say yes, it calls `oak_execute` with
`{"actionId": "<the exact actionId>"}`. Oak re-simulates, checks that terms
have not worsened, checks your optional daily spending limit in USD, and
signs locally with the [local transaction guards](security.md).
You can set, change or clear the optional daily spending limit in chat (raising or removing it requires your confirmation)
with `oak_spending_limit`. Skipping the first-run question leaves no limit.

Auto mode in 0.5.0 uses a confirmed daily spending limit and Oak's fixed self-recipient list; sends and off-list actions still ask in chat. Read `skill/auto-mode` before automatic runs and `skill/daily-report` for the daily summary. See the [auto mode limits and responsibility notice](security.md#auto-mode-in-050).
