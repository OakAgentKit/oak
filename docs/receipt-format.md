# Oak receipt format and verification

Oak 0.6.5 · Robinhood Chain mainnet (4663)

A receipt lets you check who signed, what was paid and whether the supplied files match. A later transaction from the same wallet can stamp the receipt by recording a fingerprint of the log. You can check it without a wallet or shop account. Builders can [implement the checks](#how-to-return-the-four-results) without Oak.

**What it cannot show.** A match says nothing about quality, human review or purchases left out of the log. A signature alone cannot prove payment. A stamp cannot prove that a swap succeeded. Only the selected purchase or job is checked. Treat other rows as the holder’s own notes.

## Read a receipt

Ask your agent “Check this receipt” and give it the local file path. The agent can find `oak_verify_receipt` and use `run_read_tool` with that path. This checks the bundle alone. To include the original content or both halves of a job, use the command for the files you received. Keep the original bytes, including spaces and line endings.

```sh
oak verify bundle.json
oak verify bundle.json --files ./purchase
oak verify bundle.json --report ./report.json ./report.txt
oak verify payer.json worker.json --report ./report.txt
```

- A download needs its unpacked folder. A Marketplace check needs the original JSON and the rendered text, in that order. A Tokyo Futuro job needs the exact report text. Without the separate files, content is missing even if the files sit beside the bundle.
- A job has two halves. Either file can go first. One half can show a payment, but you need both to show that both parties signed. Read the ending to see who released the money.
- A missing file, a pending confirmation or an unavailable connection can prevent verification. Keep the originals and retry unavailable reads. If evidence conflicts, check with the sender before relying on it.

For public chain evidence, `oak verify` uses `OAK_RPC_URL_4663` first, then `OAK_RPC_URL`. If neither is set, it uses the public RPC at `https://rpc.mainnet.chain.robinhood.com`. The provider sees and can correlate transaction and block requests. Rows, signatures, notes and file contents stay on the verifier’s computer. Use a provider you trust. The bundle cannot choose an endpoint, signer or file path.

## Share one purchase or job

Ask your agent “Show me my receipts” for recent activity, or “Show me my purchase receipts” to find your codes. Then say **“Share my receipt for CHK-…”** with the real code. The preview goes into your chat, where your app or model provider may keep it. To keep the preview on your computer, use the terminal instead.

1. Find the download code (`OAK-…`) or paid check code (`CHK-…`) in Purchases, or use `JOB-<jobId>` for a finished job. Your agent uses `find_tool` to find `oak_share_receipt`, then `run_tool` with the code. The terminal alternative is `oak receipts export bundle <code>`. Use `--wallet <address>` to choose between links in a shared log. Purchases can sometimes recover a missing delivery. Never pay again to repair evidence.
2. Oak checks the saved evidence and looks for the first confirmed stamp that covers the purchase. Neither a direct download payment nor a facilitator’s check payment supplies that stamp. Export waits until a later eligible transaction stamps its approval. There is no deadline and no need to make another trade.
3. **Read the preview before agreeing.** It includes the selected link, every intervening row and the covering approval, plus the manifest’s file names for a download. Unrelated actions, other purchase codes, fees, amounts, addresses and agent notes can be visible, even across wallets that use the same log. A transaction can repeat a decision and its note from before the selected range. Treat notes as unverified text. Cancel if anything is private. Removing or redacting a row breaks the proof.
4. In chat, say yes to save or no to stop. Only after a yes does the agent call `oak_execute` with the action ID. If your log changes, ask for a fresh summary. Confirmation saves one private JSON file in `~/.oak/receipt-bundles/`. Nothing is shared automatically. Give the recipient that file and, only when permitted, the separate original content. Anyone with a copy can read and keep it. A full accounting export is unnecessary.

For the owner, `oak_receipts {"operation":"proof","code":"<purchase code>"}` checks saved evidence. A `stampHash` alone checks stamp coverage. `oak receipts verify` checks local log integrity offline.

## How to return the four results

Use the [bundle and row formats](#bytes-on-disk-and-on-chain) and the [chain rules](#chain-evidence-and-payment) for both paths. For a purchase, check the [signed fields](#signed-checkout-and-delivery) and the [download](#download-content) or [paid check](#paid-check-content). For a [job](#tokyo-futuro-job-receipts), reconstruct the outcome on chain. Both paths use the same [stamp format](#stamp-coverage).

Start `signatures`, `payment`, `content` and `stamp` at `couldn’t check`. Leave a check there if a prerequisite fails. Use `match` for agreement, `mismatch` for a contradiction, `missing` for absent evidence and `waiting` for a pending transaction or too few confirmations. An unavailable read stays `couldn’t check`.

1. **Read the files.** Validate the bundle, record shape and any embedded manifest before checking the rows. Malformed files, noncanonical bytes, invalid field values or an invalid combination of files can fail before the verifier returns results. Two files must be opposite sides of a job.
2. **Check each log slice.** An invalid line, sequence, reference, hash, first link or final approval sets only `stamp` to `mismatch`. Stop. For example, changing a note without recomputing the row hash stops here.
3. **Check the local signatures and link.** Match the selected link to the record, including the code, chain, purchase kind, wallet, record hash and payment hash. Check the signed relationships below. For a job, check the worker link’s delivery time if supplied. When both files are present, compare their terms and transaction references. Failure sets only `signatures` to `mismatch`. Stop.

**For a Marketplace purchase**, set `signatures` to `match`. Check payment and content independently. Present the purchase facts as paid only after payment matches. If the link’s `deliveredAt` differs from the signed delivery instant, set `stamp` to `mismatch`. Otherwise check the stamp only after payment matches.

**For a job**, fetch the four transactions and board state. If a transaction is missing, pending or unavailable, set only `payment` and stop. An unavailable board read leaves all four unchecked. Contradictory inclusion, failed execution, bad log metadata, an impossible reconstruction, a wrong role, status or approval sender, or disagreement with the signed records or board deliverable sets **both** `signatures` and `payment` to `mismatch`. Stop on any of these contradictions.

Once the job reconstruction agrees, set `signatures` to `match` for two halves or `missing` for one. A different board bond, board delivery time or payer link delivery time now fails only `payment`. Check confirmation depth last. An unavailable head leaves payment unchecked. If payment does not match, stop. Otherwise check content and each supplied stamp independently. Report the worst stamp result in descending order of severity, `mismatch`, `couldn’t check`, `missing`, `waiting`, `match`. Keep the coverage of each successful side.

**Compatibility.** For a newer bundle or record version (>1), newer integer row version (>2), unknown nonempty record or link kind, unrecognized job board address, unknown nonempty outcome or unknown seller key ID, leave all four unchecked and say “This file needs a newer Oak. Update Oak and check again.” An unknown stamp route with a valid commitment uses that notice for the stamp alone. A known key outside its validity period or a malformed known call is a mismatch.

Full verification requires four matches and, if requested, a verified review. `oak verify` returns `verified: true` and exit 0 on full success. Otherwise it exits 1, with one exception. With only a payer file and a review request, a verified review and matching stamp give exit 0 while the job remains `verified: false`.

## Signed checkout and delivery

Use EIP-712 domain `{"name":"Oak Market","version":"2","chainId":4663}` without `verifyingContract`. Use version `"1"` only for `Order`. Each primary type below gives the exact field set and signing order. Recover the buyer from the checkout and the shop from the delivery and, for downloads, the order. A separate transaction or authorization moves money.

```text
Order(bytes16 orderId,string sellerId,uint32 listing,string version,bytes32 releaseSha256,address buyer,uint8 asset,address token,address payTo,uint256 amount,uint256 priceUsdg,uint16 discountBps,uint256 rateE18,uint64 issuedAt,uint64 expiresAt,uint64 startBlock,string orderCode,bytes32 termsSha256)
Checkout(bytes16 orderId,bytes32 orderDigest,string orderCode,string sellerId,uint32 listing,string version,bytes32 releaseSha256,address buyer,address token,address payTo,uint256 amount,uint64 expiresAt)
CheckCheckout(string sellerId,uint32 listing,string version,bytes32 inputSha256,address buyer,address token,address payTo,uint256 amount,bytes32 authorizationNonce,uint64 expiresAt,string jobCode,bytes32 reportSha256)
Receipt(bytes16 orderId,string orderCode,bytes32 checkoutDigest,string sellerId,address buyer,uint64 acceptedAt,bytes32 txHash,uint64 blockNumber,bytes32 blockHash,uint32 logIndex,uint64 paidAt,bytes32 releaseSha256,uint64 deliveredAt,string status)
CheckReceipt(string jobCode,bytes32 checkoutDigest,string sellerId,address buyer,uint64 acceptedAt,bytes32 inputSha256,bytes32 reportSha256,uint256 amount,bytes32 authorizationNonce,bytes32 txHash,uint64 paidAt,uint64 deliveredAt,string status)
```

### Match the signed fields

- Seller `oak` uses local pin `r1`, `0x6684244062e779013b2b6365D952a31CB5788a41`, from Unix second 1797588960 with no end date. Check the order key at `issuedAt` and delivery key at `deliveredAt`, including either validity boundary. Never trust a key supplied by the shop or bundle. The [synthetic replay](#replay-a-synthetic-repo-check) has its own test pin.
- Require the same buyer, seller and shared fields throughout. The shop signs the full buyer EIP-712 digest as `checkoutDigest`, `status = paid_delivered` and the link’s code and payment transaction. Require `acceptedAt < expiresAt`, `acceptedAt ≤ paidAt + 5` and `deliveredAt ≥ max(acceptedAt, paidAt)`. The shop and block clocks can differ.
- Use a positive uint32 listing and a version matching `^[0-9]+\.[0-9]+\.[0-9]+$`. Reserve these listings for checks only.

| Report kind | injection | audit | quantum | skill | repo |
| --- | --- | --- | --- | --- | --- |
| Listing | 1 | 2 | 3 | 4 | 12 |

For a check, require USDG to the treasury, `paidAt < expiresAt` and the same `inputSha256`, `amount` and `authorizationNonce` on both sides. For a new request the checkout has `jobCode = ""` and an all-zero `reportSha256`. The delivery supplies the actual code and nonzero hash. For an existing ready report, both fields must already match the delivery.

For a download, take **the stored `termsSha256` unchanged** when hashing the order. The three source strings are absent. If you separately have them, compare SHA-256 of UTF-8 `license + "\n" + refund + "\n" + support`. A receipt alone cannot recover that wording.

Replace only the stored asset name with its numeric ID for signing. Require `orderDigest` to equal the full order digest and every other checkout field to equal its order field. Match the delivery’s order ID, code and release hash. Require `issuedAt ≤ acceptedAt` and signed `blockNumber > startBlock`.

### Assets and quote arithmetic

The treasury is `0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf`. The burn address is `0x000000000000000000000000000000000000dEaD`.

| Asset and ID | `token` | `payTo` | `expiresAt − issuedAt` | `discountBps` |
| --- | --- | --- | ---: | ---: |
| `usdg` 0 | `0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168` | treasury | 1800 s | 0 |
| `eth` 1 | `0x0000000000000000000000000000000000000000` | treasury | 120 s | 0 |
| `oak` 2 | `0x6511c233790Ec10f7d673c64DC82C3F941D57828` | burn | 120 s | 1000 |

Use integer base units (6 decimals for USDG, 18 for ETH and OAK). `priceUsdg` and check `amount` are positive decimal strings of at most 12 digits. For USDG downloads, `rateE18 = "0"` and `amount = priceUsdg`. Otherwise require a positive rate and use `step = 10^12` for ETH or `10^18` for OAK.

```text
amount = step × ceil(priceUsdg × 10^30 × (10000 − discountBps) / (rateE18 × 10000 × step))
```

Check this arithmetic against the signed price and rate. The receipt cannot establish the market rate independently.

Old clients and direct legacy checkouts can have a paid receipt only. The v1 payment evidence cannot supply a missing buyer signature or attest to a later delivery. An older shop without checkout support cannot complete a new v2 purchase. Upgrade all apps sharing one log together. Oak 0.6.2 reads v1 rows. After the first v2 row, 0.6.0 and 0.6.1 reject the log and receipt-writing actions stop. Preserve every row and use a compatible version.

## Bytes on disk and on chain

**Records and bundles.** Canonical JSON uses UTF-8, recursive key ordering by UTF-16 code unit, JSON string escaping, safe integer numbers, array order preserved, no extra whitespace and no trailing newline. Reject duplicate or unknown fields. Addresses are checksummed. Encode every uint256, including the job ID, and each block number as a decimal string. Other numeric fields use JSON numbers. Signed timestamps are integer Unix seconds. `recordSha256` is `0x` followed by the lowercase SHA-256 of the canonical record bytes.

- The private Marketplace record has exactly `version: 1`, `purchase` (`download` or `check`), `chainId`, `terms`, `buyerSignature` and `attestation` containing `receipt`, `keyId`, `signature`. Downloads add `order` containing `order`, `keyId`, `signature`. Container versions are independent of EIP-712 versions.
- The bundle has `version: 1`, `record`, `rows` (an array of exact log-line strings) and `stampHash` (the public transaction hash). Downloads add `manifest` as the exact manifest text. A bundle excludes the purchased files and the report itself. The recipient still sees the order or job code, price, signed terms and hashes. Limit each canonical bundle to 54 MiB. Require at least two rows and at most 16 MiB of UTF-8 row bytes counting one LF per row. There is no row count ceiling for export or verification.

Use nonzero checksummed addresses for signers. In a record, encode bytes as `0x` plus lowercase hex of the declared width. Signatures are 65 bytes ending in `1b` or `1c`. Require nonzero v2 checkout and delivery hashes and nonces except the new-check placeholder. Require nonblank key IDs. Download and check codes use `OAK-` or `CHK-` followed by six characters from `23456789ABCDEFGHJKLMNPQRSTUVWXYZ`.

Use uint64 for `startBlock` and `blockNumber`. Decimal strings have no sign or redundant leading zeros and must fit their declared types. Use 1–99,999,999,999 for checkout, delivery and job times. Order `issuedAt` can be zero before applying key validity rules.

Read named regular files without following symlinks at the file or within the supplied tree. Allow hard links and group-writable files. Never run supplied content.

### Exact log rows

Each row is a compact `JSON.stringify` string in **writer order**, without its terminating LF. Reconstruct the permitted body, hash its UTF-8 bytes with SHA-256, append `hash` last and compare the complete serialized line byte for byte. Both `previousHash` and `hash` are 64 lowercase hex digits without `0x`. Sorting the keys changes the proof.

Use this field order. Fields ending in a question mark are optional. Omit absent fields.

```text
header       version, sequence, id, time, event
v2 link      chainId, purchase, code, buyer, recordSha256, paymentHash, deliveredAt
v2 result    chainId, decisionId, transactionHash, status, blockNumber, blockHash
v1 context   chainId, tool, kind, contracts, amounts?, oakFee?, oakFees?, oakFeeUsdEstimate?, agentReason?, tokenFacts?
v1 decision  context…, module, summary, decision, actor, usdEstimateE18, reason, decisionId, transactionHash
v1 transaction  same as decision
trailer      previousHash, oakFeeActuals?, hash
```

- Put the header and trailer around one event. Use positive consecutive safe integers for `sequence`. Accept the first `previousHash` as opaque, then require the previous row’s hash. Require unique lowercase UUIDv4 IDs (variant `8`, `9`, `a` or `b`). `time` and `deliveredAt` must round-trip as ECMAScript `Date.toISOString()`. Row times are local statements. They need not sort or agree with block times.
- Start with the selected `link`. End with an `approved` or `auto_approved` decision of kind `transaction` on 4663. A link is unique by purchase kind, code and buyer. Job codes are `JOB-` plus the positive uint256 decimal ID, and delivery is after epoch at an integral second. Download and job links use 4663. Intervening check links can also use 5042 or 8453.
- A `decision` has null `decisionId` and `transactionHash`. Its decision is `approved`, `auto_approved`, `declined`, `timed_out` or `refused`. Actors are `human_form`, `auto_mode`, `terminal`, `guard`, `notification_code` or `system_dialog`. `usdEstimateE18` is null or a decimal string. `reason` is null or one of the codes below.
- A `transaction` names the prior approval UUID and a transaction hash. Repeat the approval’s context, decision, actor and dollar estimate exactly. Require null reason. Only transactions may add `oakFeeActuals`, **after** `previousHash`.
- A `result` uses chain 4663, status `success` or `reverted` and a uint64 block number. Allow one result per transaction hash. Match a transaction of kind `transaction` by chain, decision UUID and hash. A revert excludes actual fees. Check later transaction updates against an existing result too.
- If the slice starts above sequence 1, a transaction or result may reference a decision UUID absent so far. Reserve that ID so it cannot appear later as a row ID. Treat the first such transaction as the context for repeats. A result can lack its transaction only for a hidden decision. Links and results add no expenses.

```text
human_declined confirmation_timeout confirmation_unavailable local_guard_refused
insufficient_gas expired signing_failed action_failed access_denied rpc_disclosure_changed
terms_changed bytes_mismatch key_unavailable daily_limit auto_off auto_not_allowed
auto_recipient auto_slippage never_sell auto_eth_reserve auto_sale_failed auto_sale_partial
auto_sale_loss auto_question_required settings_confirmation_required
```

**V1 field rules**

- `chainId` is a positive safe integer. `tool` matches `^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)?$`, at most 64 characters with no run of 32 hex digits. `module` is the part before the first underscore or dot. `kind` is `transaction`, `typed_data` or `message`. Use the literal summary `Request <kind>: <tool>.` with `typed data` for `typed_data`.
- `contracts` contains up to 100 distinct checksummed addresses sorted by code unit. `amounts` contains up to 100 `{token, amount}` objects. Tokens here are checksummed addresses or `native`. V1 integer strings allow 1–78 digits, with no leading zero except `"0"`.
- Use at most one of `oakFee` or `oakFees` (1–20 entries). Each estimate has `{token, amount, recipient, bps, side}` with treasury recipient, 25 bps and side `input` or `output`. In fee fields spell the zero and all-e native aliases `native`. Only with an estimate may `oakFeeUsdEstimate` appear, a decimal string with 1–60 integer digits, no redundant leading zeros and optionally 1–18 fractional digits. Actuals are 1–20 `{token, amount, recipient}` entries with distinct estimated token/recipient pairs.
- `agentReason` allows up to 240 UTF-16 code units, including legacy escaped controls. Treat it as untrusted. `tokenFacts` contains 1–100 nonblank strings of at most 512 code units each, excluding Unicode categories Cc, Cf, Zl and Zp.

## Chain evidence and payment

Use an independent RPC on 4663. A connection to another chain means `couldn’t check`. For each transaction, including stamps, check the requested hash against both transaction and receipt, and the transaction chain ID if present. A missing transaction or receipt is `missing`. A null transaction block number is `waiting`.

Require the same sender, non-null destination, uint64 block number, block hash and nonnegative safe transaction index on both objects. Fetch the canonical block by number. Require matching number and hash, a positive timestamp and the same transaction hash at that index. Compare RPC hex by bytes. Require success except for stamps. Gas and the transaction nonce play no part.

Use a fresh head. After checking the evidence, require `head − blockNumber + 1 ≥ 30` for a purchase payment, all four job transactions and each wallet’s stamp. Use the payment head for its stamps. A stamp can still be waiting when payment matches.

### Marketplace payment

Require the payment block time to equal `paidAt`. Downloads must also match the signed block number and hash, come from the buyer and, for ETH or OAK, settle by `expiresAt + 120` inclusive. USDG downloads have no such payment cutoff.

- **ETH download.** Require signed `logIndex = 4294967295` only for ETH. Send the exact value to `payTo` with input `0x`. Ignore logs.
- **Token download.** Require the token contract as destination and zero native value. Match the transfer’s actual log index to the signed index. Reject any `AuthorizationUsed` for this buyer. Token calldata does not establish payment.
- **Paid check.** A facilitator can submit the payment. Use the token events, without constraining the sender, destination beyond inclusion, input or native value. Require exactly one `AuthorizationUsed` for this buyer and signed nonce, no matching cancellation and the payment transfer immediately next **among logs from this token**. Other contracts can intervene and the log indices can have gaps.

For token payments filter by signed token first. For jobs inspect all logs for metadata. In the selected set require no removed logs, matching transaction and block hashes, block number and transaction index, and strictly increasing nonnegative safe log indices in receipt order.

Use Keccak-256 of the exact event signature as topic 0. Require three topics for each of the following token events. A `Transfer(address,address,uint256)` has two 32-byte left-zero-padded address topics and one uint256 data word. Require exactly one buyer-to-payee transfer of the exact amount for a purchase.

Both `AuthorizationUsed(address,bytes32)` and `AuthorizationCanceled(address,bytes32)` have the padded authorizer and 32-byte nonce as topics and empty data. Validate recognized shapes even for unrelated parties. For job transfer sums, validate only Transfer events from the job token at acceptance and payout.

## Download content

The download bundle’s `manifest` string and the folder’s `OAK-MANIFEST.json` must reproduce the same bytes. Hash those exact UTF-8 bytes for `releaseSha256`. Validate the embedded copy even when the recipient supplies no folder.

- Serialize with `JSON.stringify(manifest, null, 2)` and **one final LF**. Use exactly `schema, number, slug, version, files` in that order. Set `schema` to `oak-manifest/v1`, `number` to the numeric listing, `version` to the signed version and require `slug` to match `^[a-z0-9]+(-[a-z0-9]+)*$`.
- `files` has 0–199 entries in strictly increasing UTF-8 path byte order. Each has exactly `path, sha256, bytes` in that order. Hash the raw file bytes as `0x` plus 64 lowercase SHA-256 hex digits. Match the nonnegative integer byte count. Limit the listed bytes together to 10 MiB and the manifest separately to 10 MiB.
- Paths are relative, slash-separated and at most 65,535 UTF-8 bytes. Reject drive prefixes, backslashes, U+0000–001F, U+007F, empty segments, `.` and `..`. Compare lowercase names to reject duplicates, file/directory conflicts and either reserved root filename.
- Walk the actual folder. Allow only directories needed by listed files, the exact files and the two reserved root files. Missing files give `missing`. Extras, wrong bytes or wrong sizes give `mismatch`. Never open a path just because the manifest names it.

For `ORDER.txt` replace `<code>` with the signed order code. Use UTF-8 with one LF after **each** line, including the second.

```text
Order code <code>
This code ties this copy to your order. It is not your wallet address.
```

## Paid check content

Require the original canonical JSON, its SHA-256 equal to the signed `reportSha256`, `inputFingerprint = inputSha256` and a byte-for-byte match to the rendering below. Limit each supplied report file, including a job report, to 2 MiB of valid UTF-8. A wrong content type or invalid report is a mismatch.

### Ready report schema

Use closed objects with all fields required unless marked optional. Text contains a non-whitespace character. A text list is an array of texts. Counts are nonnegative safe integers. Lines of source code start at 1.

- Require `kind` from the listing table, `guide` equal to that kind, `status = ready`, a nonempty string `rulesVersion`, `inputFingerprint`, `startedAt`, `finishedAt`, `subject`, arrays `lines`, `findings`, `aiNotes` and `warnings`, text lists `checked` and `notChecked`, `ai` and text `limits`. Only audits add `coverage` and `review`. Times are real UTC dates `YYYY-MM-DDTHH:mm:ssZ` with optional fractional seconds before `Z`. Require a round trip through seconds.
- All subject fields are optional except as specified for audits. Allow text `repo`, 40 hex digits `commit`, `token` and `contract` as `0x` plus 40 mixed-case hex digits, decimal string `asOfBlock` without redundant zeros, `app` from `claude-code, codex, gemini-cli, cursor`, and `keys` of 1–10 `{address, role}` entries using the same address syntax and text roles.
- A location is `{file, line}` with text file and positive safe integer line. A line entry is `{key, text, factIds, refs}` with text key and text, a text list and an array of locations. An AI note is `{text, file, line, quote, factIds}`. A warning is `{key, file, line, text}`. Quotes are text.
- A finding is `{id, source, severity, confidence, rule, title, location, quote, explanation, fix}`. IDs match `^F[1-9][0-9]*$`. Sources are `slither, semgrep, gitleaks, claude, both`. Severities are `high, medium, low, note`. Confidence is `likely` or `possible`. Title and explanation are text. Rule and fix are strings that can be empty.
- Refuse any string value matching `/\b(safe|secure|audited|guaranteed|certified|bug-free|passed|quantum-proof)\b/i`, using ECMAScript word boundaries.
- `ai` is null for injection and quantum. For repo it is null exactly when there is no commit and a trimmed `history` line matches `/^no commits\.?$/i`. Otherwise require `{model, inputTokens, outputTokens, pointsDropped, passes}` with counts and one `{name, model, inputTokens, outputTokens}` pass named for the kind. Audits add a second pass named `review`. Sum each token count over passes to match the top level. All models are `claude-opus-5-5` except skill’s `claude-haiku-5-5`.
- Audits require either repo and commit without contract, or contract and asOfBlock without repo or commit. In `coverage` require counts `projectFiles, readByClaude, linesRead, linesInScope` and text list `libraryFilesSkipped`. Require `readByClaude ≤ projectFiles` and `linesRead ≤ linesInScope ≤ 2 × linesRead`. In `review` require counts `reviewed, disproved, unresolved, listed` with `reviewed = disproved + unresolved + listed`. Require `listed` distinct findings with unique IDs and every line and note fact ID in that set.

### Reproduce the text

The 0.6.2 `renderReport` rules below use angle brackets for substitutions. Keep array order. Replace each run of CR, LF, U+2028 and U+2029 within a completed line with one space, trim the ends and join lines with LF. Add no final LF. Join list items with comma and space.

**Repo.** Accept only these unique keys, rendered in this order. Use each line’s text. For a missing key use `<label> — no details reported.`

| Key | Label | Key | Label |
| --- | --- | --- | --- |
| header | Repo Check | age | Age |
| authors | Authors | history | History |
| copied | Copied code | match | Token vs repo |
| control | Control | stealer | Key stealer patterns |
| ai_text | AI-aimed text | claude | Claude |
| footer | Limits | | |

If `ai` is null and there is just one line, return `No commits.` instead. Otherwise append `Model <first pass model>.` or `Claude did not run.` to the claude text (default empty). Start the footer with its text or `limits` if absent. Append `Not checked — <notChecked>.` if that list has items. Separate additions by one space. Stop here for repo.

**Evidence lines for all other kinds.** Emit findings, then AI notes, then warnings using these templates respectively.

```text
<id> <severity> (<confidence>, <source>) — <title> (<file>:<line>). <quote> <explanation> <fix>
<text> (<file>:<line>). <quote>
<text> (<file>:<line>).
```

**Injection, quantum and skill.** Emit each `lines` text, evidence lines, `Model <first pass model>.` if present, `Checked — <checked>.` and `Not checked — <notChecked>.` for nonempty lists, then `limits`.

**Audit.** Start with these two lines. Substitute the commit or `verified contract <contract> at block <asOfBlock>` for the revision.

```text
This is an AI first look. It does not replace a full audit. Claude, an AI made by Anthropic, and open source scanners reviewed <revision>. Claude made a second pass to check the draft for errors. They can miss bugs or make mistakes. No person reviewed this report. Check each listed point against the line it names.
First pass — Claude Opus 5.5. Second pass — Claude Opus 5.5. Reviewed <reviewed>, disproved <disproved>, unresolved <unresolved>, listed <listed>. Read <readByClaude> of <projectFiles> project files and <linesRead> of <linesInScope> lines. Sapling Review https://oakagentkit.org/audits.html
```

Add `Citations dropped — <pointsDropped>.` for a nonzero count. Remove the exact string `<projectFiles minus readByClaude> omitted files` from `notChecked`. For nonempty lists add `Not checked — <remaining items>.` and `Library files skipped — <libraryFilesSkipped>.` Then emit each `lines` text and the evidence lines.

## Stamp coverage

**Stamp.** Require exactly 34 bytes after the checked calldata. Decode that transaction’s own decision hash from hex in written order (32 raw bytes), then append marker `0x4f6b` (bytes `4f 6b`, ASCII `Ok`). The marker comes last. Read the digest from bytes `[-34:-2]`. Reject double suffixes.

Verify the destination and selector, then decode and re-encode the base call byte for byte. Match the digest to the last decision, whose contracts must include the actual destination. Require chain 4663 and the link wallet as sender. Require a later block than payment (payout for both job sides), or a higher transaction index in the same block with the same hash.

Oak 0.6.2 stamps only single-route Uniswap Universal Router swaps with an Oak fee and no pool hooks, and eligible swaps through the pinned KyberSwap router. Bridges, approvals, plain sends and testnet transactions do not qualify. The extra bytes can cost gas but require no separate transaction or extra Oak fee. Even a mined revert preserves the commitment.

The stamp covers rows through that decision, excluding its later transaction and result rows. Those wait for a subsequent stamp whose decision follows them, even when a plan records several approvals in advance.

### Verification constants for 0.6.2

| Check | Address or input | Rule on chain 4663 or in the exported file |
| --- | --- | --- |
| Uniswap | `0x204FAca1764B154221e35c0d20aBb3c525710498` | `0x3593564c` · `execute(bytes,bytes[],uint256)` · One route with a positive deadline, no hooks and the Oak output fee. V2/V3 use swap (`08`/`09` or `00`/`01`), pay portion (`06`), sweep (`04`). V4 uses `10` with actions `060c100f`, `070c100f`, `080c100f` or `090c100f`. Permit2 (`0a`) may precede the swap. For a V4 refund see the input rules below. |
| KyberSwap | `0x6131B5fae19EA4f9D964eAc0408E4408b66337b5` | `0xe21fd0e9` · `swap((address,address,bytes,(address,address,address[],uint256[],address[],uint256[],address,uint256,uint256,uint256,bytes),bytes))` · Call target `0x8F10B468b06c6FD214B65F87778827F7D113f996`, zero approval target, empty permit, flags `640`, fee receivers `[treasury]` and fee amounts `[25]`. |
| Oak swap fee | `0x856bb126188bDB5e425D3ac9D59E9ffBD12e6ECf` | `25` basis points. Uniswap gross output bound = `ceil(net minimum × 10000 / 9975)`. |
| JobBoardV2 | `0x77D33320f782Be4D84c7931F102D99228Beff5C4` | `post(address,uint8,bytes32,uint256,uint64)`, `accept(uint256,uint64,bytes)`, `deliver(uint256,bytes32)`, `jobOf(uint256)` |
| Funding event | `Posted(uint256,address,uint8,uint256,uint64,bytes32,address)` | Indexed job ID and poster, then kind, reward, deadline, params and token. |
| Board state | `jobOf(uint256)` return order | `address poster, address worker, uint256 reward, uint256 bond, uint64 created, uint64 deadline, uint64 deliveredAt, uint8 kind, uint8 status, bytes32 params, bytes32 deliverable, address token` |
| `bundleSha256` | Complete canonical bundle, including the original row strings | `0x` plus lowercase SHA-256 hex of the UTF-8 bytes. Exclude the outer fixture and any trailing newline. |
| JSON keys and strings | ECMAScript `JSON.stringify` | Escape double quotes and backslashes. Use `\b`, `\t`, `\n`, `\f`, `\r` and lowercase `\uXXXX` for remaining U+0000–001F controls and lone surrogates. Keep slashes and other Unicode characters literal, without normalization. |

A call to a listed router can still go through without a stamp. Skip a base that itself looks stamped (at least 38 bytes ending in `4f6b`). When scanning a shared log, Oak skips unstamped calls and stamps sent by other wallets. A stamp from your wallet that points to the wrong approval still gives a mismatch. If you supply a stamp hash, Oak checks the sender strictly and reports a mismatch for another wallet.

### Recognize a stamp route

An unknown destination/selector pair qualifies for the update notice only if the sender, suffix, approval digest and listed destination agree. A changed sender, unbound digest or invalid encoding of a known route still fails. The verifier checks the form of the call. It does not reconstruct a trade from the note, compare stamp value, inspect stamp logs or require the stamp time to follow a shop timestamp.

**Older Relay stamps.** At `0x4cD00E387622C35bDDB9b4c962C136462338BC31` accept only `depositNative(address,bytes32)` (`0x49290c1c`). The 68-byte base consists of the selector, a zero-padded address word and a bytes32 word. Decode and re-encode both arguments as supplied. Allow any address, bytes32 and native value.

**Uniswap input details.** Match each command byte to one canonical ABI input. Use 2–6 distinct path currencies, positive input cap and positive net minimum. For exact input take `(cap, gross) = (amount, limit)`. For exact output reverse that pair. Pay portion encodes `(address output,address treasury,uint256 bps)` using the fee above.

- V2/V3 swap input is `(address,uint256,uint256,path,bool,uint256[])` with recipient address 2, amount, limit, path, true and an empty array. Use `address[]` for V2, or packed `bytes` of address then repeated uint24 fee (≤1,000,000) and address for V3. Reverse V3 exact-output paths. Exclude zero and all-e addresses. Sweep `(address,address,uint256)` names output, recipient and net minimum. The stamp reader takes the recipient from the sweep. It does not compare this argument to the sender.
- V4 input is `(bytes,bytes[])` with four action parameters. Single hops (`06` and `08`) encode one tuple `((address,address,uint24,int24,address),bool,uint128,uint128,uint256,bytes)` with currencies in ascending numeric order, fee, spacing, hooks, zero-for-one direction, amount, limit, zero and empty data.
- Multiple hops (`07` and `09`) encode one tuple `(address,(address,uint24,int24,address,bytes)[],uint256[],uint128,uint128)` with exact currency, 1–5 hops (next currency, fee, spacing, hooks, empty data), empty prices, amount and limit. For both V4 forms use positive spacing and zero hooks throughout. `08` and `09` are exact output, so a multihop path starts at the output.
- The next three V4 parameters are settle `(address input,uint256 cap)`, pay portion and take `(address output,uint256 minimum)`. Only an exact-output swap with zero-address **input** needs the trailing sweep of zero address to the named recipient with minimum zero.
- Optional Permit2 input is `(((address,uint160,uint48,uint48),address,uint256),bytes)`. Require nonzero input token, exact cap, expiration equal to signature deadline, nonce, router spender, signature deadline at least the call deadline and a 65-byte signature.

## Replay a synthetic Repo Check

This synthetic example uses a Relay deposit to test compatibility with existing proofs. Oak 0.6.2 can verify the supplied stamp but sends Relay deposits without one.

Use `receipt-vector.json` from the public documentation folder. In the source checkout the file is in `public-repo/docs/`. The outer fixture holds the bundle, separate content, expected values and recorded RPC replies. Only canonicalize its `bundle` member for the verifier. Write `content.json` and `content.text` as their literal UTF-8 string contents without a trailing newline.

**Offline replay.** The stock verifier must give the update notice for `test-seller-1` before any RPC request. In an isolated test harness only, pin seller `oak`, ID `test-seller-1`, to the test address below for all fixture times (no date restriction) and match each request by method and parameters to an entry in `rpc`. Refuse unrecorded requests.

Use `oak verify bundle.json --report report.json report.txt` with the three files above. A live lookup cannot reproduce this synthetic purchase. For a real purchase use the original export, the shipped key and current chain evidence.

1. The synthetic buyer paid 1,000,000 USDG base units (1 USDG) for `CHK-4M9XTB`, listing 12. Recompute the signed check digests and recover the buyer and seller. The seller’s signature binds the buyer’s digest and the delivered report. The report text is `No commits.`.

```text
buyer                0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF
checkoutDigest       0xcf5907721f7f77c00fa3989ea4cc2a8b4b02ba5632ca26c5fdd8b39b8e3f21f1
buyerSignature       0x884078ff8f34afded7ca39575b65e46faafc8a4697ce13533b86d334e5f8b0092dd3154193af8c581e022e6bb4791363ac774397541067781ffba0ee0f869ce61b
testSeller           0x7E5F4552091A69125d5DfCb7b8C2659029395Bdf
receiptDigest        0x426549a19ca3d5deb72e09530569d66e75a55c7e1bdc541b265322fd1555c06d
sellerSignature      0x23c97642989fd2b6d42087fcf92df3cf11b7c8d7efe9b134db0e60805c5655445956e4984f631d3434a5f38bf6dffa97e7d1363f5159934fd86a063aa4a621171c
paymentHash          0x662e46af0e1ea535cd44cafcb28e5ac6f2f2721d99dfb591d058594ba1b853b1
reportSha256         0x8bb405b4da8905e73e4fc3eae22f06eddfa761871ea5a7bb781c7506de1572ce
recordSha256         0x69aa8aee6b7beb44c4de4c48f006b954112269ecfb810286f75c56c9d1fe0d18
bundleSha256         0xa1c5f9efaba8bd114a6221ff79b6073792dc829bea44c8963b57c62d48a3beda
```

2. Select the link at row 3. The facilitator’s successful transaction at block 100 has USDG authorization and transfer logs at indices 0 and 1. At head 180 it has 81 confirmations. Compare the canonical record hash, code, buyer and payment transaction. Hash the four original line strings as specified above. Row 4 repeats an earlier approval’s note, “Check the kit before installing it.” Row 5 is a refusal. Both must stay in the slice. Row 6 is the auto-approved Relay decision.

```text
3  ae36e40f2ec78340e14c3251a9aa89bb7ac9b6c3e14583af6f9fab1b9896a8a9
4  3feb671ab6b5ed7c615eeb00762ea51145158f3101280c8f8ad0ae1e999b415a
5  2d624b9f98525f131a37ba18db64ebfc5ae9377d9e64321c0f81bd4bc4669e14
6  7c8e014ab8181abf79fc6be0eb8ca5f96b8155d10eb770c68ec4bc3e0e4945f9
```

3. The buyer’s transaction at block 140 targets the Relay depository `0x4cD00E387622C35bDDB9b4c962C136462338BC31`. Compare the 68-byte Relay base call and the final 34 bytes. The last hash above goes directly before `4f6b`. The result is 102 bytes in total.

```text
stampHash            0x0000000000000000000000000000000000000000000000000000000000002329
base                 0x49290c1c0000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf0000000000000000000000000000000000000000000000000000000000000001
suffix               0x7c8e014ab8181abf79fc6be0eb8ca5f96b8155d10eb770c68ec4bc3e0e4945f94f6b
input                0x49290c1c0000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf00000000000000000000000000000000000000000000000000000000000000017c8e014ab8181abf79fc6be0eb8ca5f96b8155d10eb770c68ec4bc3e0e4945f94f6b
```

4. The replay returns `linkSequence: 3`, `coveredSequence: 6` and `verified: true`. Change only the capital N in the text file to make `no commits.` while leaving the JSON untouched. The report still hashes to the signed value, but the rendition now differs.

| Replay | signatures | payment | content | stamp |
| --- | --- | --- | --- | --- |
| Original | match | match | match | match |
| Changed letter | match | match | mismatch | match |
| No content supplied | match | match | missing | match |
| RPC unavailable | match | couldn’t check | match | couldn’t check |

## Tokyo Futuro job receipts

A Tokyo Futuro job has two independent records. The payer signs the funded job terms. The worker signs the outcome after payout. Delivery can precede payment. Use EIP-712 domain `{"name":"Oak Job Receipt","version":"1","chainId":4663}` with no `verifyingContract`. The pinned JobBoardV2 address is in the terms.

```text
JobTerms(address board,uint256 jobId,address payer,address token,uint256 reward,uint8 kind,bytes32 params,uint64 deadline,bytes32 fundingTx)
JobReceipt(bytes32 termsDigest,uint256 jobId,address worker,bytes32 acceptTx,bytes32 deliverTx,bytes32 deliverable,uint64 deliveredAt,bytes32 payoutTx,uint64 blockNumber,bytes32 blockHash,uint64 paidAt,uint256 rewardPaid,uint256 bondReturned,string outcome)
```

Both job records use the same canonical JSON rules and have `version: 1`, `purchase: "job"`, `chainId: 4663` and `terms`. The payer adds `side: "payer"` and `payerSignature`. The worker adds `side: "worker"`, `receipt` and `workerSignature`.

Require positive `jobId` and `reward`, `kind` 255 and a 32-byte `params` commitment (zero allowed). Pin USDG or ZENI (`0x6354a37799e96ed6CCaeCfFbE1c100FA7F30cec8`). Require nonzero `termsDigest`, `deliverable` and payout block hash. Require `deliveredAt ≤ paidAt`. The receipt’s `termsDigest` is the full EIP-712 digest of `JobTerms`. Each wallet keeps its own half under `~/.oak/jobs/`. Report text stays separate.

Collect and approval wait up to four seconds for the payout to reach 30 confirmations, in addition to the time for chain reads. Oak checks the blocks again before signing after a wait. If payment arrived but confirmations are still short, the worker can run `tokyofuturo_collect` again to sign without sending another transaction. The payer can check `tokyofuturo_orders` to finish the record using the saved signed terms. Never approve again to get a receipt.

If the payout moves, Oak can rebuild the worker’s private copy from current evidence before it has a log link or an export. Oak keeps a single record per side and leaves linked records and existing bundles intact.

### Join the evidence

The payer’s original signed terms can accompany **every ending below**, including voucher and silence. No additional payer signature is needed. Only `approved` proves payer approval and can support a review. Expired or cancelled jobs without paid delivery have no receipt.

Use the [board ABI](#verification-constants-for-062) and the common chain rules. For each side use the local signer as link `buyer`, its own record hash, the job code and the delivery block time. The payer link’s `paymentHash` is `fundingTx`. The worker link uses `payoutTx`. Keep the two log chains separate.

1. Require identical canonical terms. The payer bundle adds an unsigned `transactions` object with exactly `acceptTx, deliverTx, payoutTx`. Match all three against the worker receipt if present. With only a worker half use its receipt. Require four distinct nonzero transaction hashes including funding. Recover the payer’s signature over `JobTerms` and the worker’s over `JobReceipt` whenever supplied.
2. Require four successful zero-value calls to the pinned board in strict (block number, transaction index) order, with positive block numbers, nonzero block hashes and senders, and nondecreasing timestamps. Same-block calls must share hash and time. Read `jobOf(jobId)` at latest. Ignore `created`.
3. **Funding.** Decode exactly one matching `Posted` event from the board for the job ID. Rebuild `JobTerms` from this event, board and funding hash. Match poster to sender, signed payer and board poster. Match token, reward, kind, params and deadline to the signed and board values. Use the event’s reward independently of any fee. Neither funding calldata nor a funding transfer sets the terms.
4. **Acceptance.** Require `accept` for the same ID from the board worker, distinct from the payer. Sum the job token’s transfers from worker to board for the bond. Compare with `jobOf.bond`. The other accept arguments do not enter the receipt.
5. **Delivery.** Require that worker to call `deliver` (`0xd9b42a7f`) for the same ID. Match its nonzero bytes32 argument with the board deliverable and its block time with `jobOf.deliveredAt`.
6. **Payout.** Decode the method and require the same job ID. Only `approve` requires a particular sender in the receipt check. For every other method rely on successful board execution, including calls from third parties. Sum transfers of the job token from board to worker. Require at least the locked bond, set `bondReturned` to that bond and subtract it from the sum for `rewardPaid`. Compare the rebuilt worker receipt field for field, including job ID, worker, transactions, delivery hash and time, payout block number, hash and time, outcome and amounts.

| Board call | Outcome and meaning | `jobOf.status` | Worker reward excluding bond |
| --- | --- | --- | --- |
| `approve(uint256)` from payer | `approved` by payer | 3 | Full |
| `claimWithVoucher(uint256,uint64,bytes)` | `voucher` from Tokyo Futuro | 3 | Full |
| `claimAfterSilence(uint256)` | `silence` after 72 hours without an answer | 3 | Full |
| `settleRejection(uint256)` | `settled` after rejection | 3 or 6 | Zero through full |
| `claimEscalated(uint256)` | `escalated` after seven days without a ruling | 3 or 6 | Zero through full |
| `resolve(uint256,bool)` with true | `resolved` by referee | 3 | Full |
| `resolve(uint256,bool)` with false | `resolved` by referee | 6 | Zero or floor(reward / 10) |

For either ruling (`0x52a34b05`), also sum board-to-payer refunds in the job token. Require refund plus worker reward to equal the promised reward. The verifier does not infer historical house funding or referee permissions from today’s state. The method identifies the ending without a separate clock or voucher-signature check.

**Job content.** Compute Keccak-256 over the exact nonempty UTF-8 report text. Even `0x`-prefixed text is literal. Compare with the reconstructed deliverable. A job’s `params` commitment alone cannot tell you the original request.

### Receipt-backed ERC-8004 review

Only a job can establish the link to the rated agent. The positive-reward job must be paid, the reviewer must be the payer, and the worker must own the agent or be its verified payment wallet. The reviewer cannot be either of those addresses or an approved operator. Review publication requires its own approval. It permanently identifies the job and fingerprints the payer’s private record. The receipt, report and notes stay separate. Revocation leaves the event visible.

The following single line is the exact canonical `oak-review/1` file from the synthetic job fixture. Exclude the code fence and final newline. `agentId`, `value` and `valueDecimals` are numbers, `createdAt` is UTC to the second, and addresses use `eip155:4663:` plus their checksummed spelling. Omit empty `tag1`, `tag2` and `endpoint`. No other fields are allowed.

```json
{"agentId":4242,"agentRegistry":"eip155:4663:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432","clientAddress":"eip155:4663:0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF","createdAt":"2026-12-21T20:00:00Z","oak":{"format":"oak-review/1","job":{"board":"eip155:4663:0x77D33320f782Be4D84c7931F102D99228Beff5C4","jobId":"900001"},"recordSha256":"0x2a62e7b57b898264804fbc44219e79fbc91ab068af0aa1d1c0fe4b8c6bf46aba"},"tag1":"starred","value":95,"valueDecimals":0}
```

Set `feedbackURI` to `data:application/json;base64,` plus standard base64 of the file bytes (2,048 characters maximum for the complete URI). Compute `feedbackHash` as Keccak-256 of the decoded file bytes. Hashing the URI string gives the wrong value. The embedded `recordSha256` uses SHA-256 of the complete canonical **payer** record.

Use `oak verify payer.json --review <feedbackTxHash>`. The transaction hash locates the public review event. A list of feedback entries alone lacks the file hash. A Marketplace receipt cannot establish a job role.

Require exactly one `NewFeedback` event from the pinned ReputationRegistry in a successful canonical transaction. Decode the event URI and verify the hash, canonical spelling and pinned identity registry. Compare the client, agent, rating, decimals, tags and endpoint with the event. Match the payer’s signed and approved job, board, job ID and record fingerprint.

Check whether the worker owned the agent or controlled its verified payment wallet at the event block. If historical state or the current revocation flag is unavailable, the review couldn’t be checked. Read the revocation flag with `readFeedback` and report a revoked review separately. When counting reviews, only the earliest unrevoked review per payer and job counts.

### Synthetic job 900001

The [paired job example](#paired-job-example) uses a reward of 5,000,000 and a returned bond of 250,000 USDG base units. For `approved` the worker receives 5,250,000. These values exercise the local format and recorded evidence only.

```text
payer                0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF
worker               0x6813Eb9362372EEF6200f3b1dbC3f819671cBA69
report               Synthetic report for job 900001: all three endpoints answered at 2026-12-21T18:00:00Z.
termsDigest          0x33032c84bb85fed360c3998aaa4e70088a159d98bf6ab5ed8af2c4a48c63e3bf
deliverable          0xe20a5706dda5f0e97c830afdb58a484f5255e3ee03a40d4f3ba073cffefb5623
receiptDigest        0x0c69153c09b2c76f129dd72e44945741d3c23c7ed70a33011a6b289984771201
payerRecordSha256    0x2a62e7b57b898264804fbc44219e79fbc91ab068af0aa1d1c0fe4b8c6bf46aba
workerRecordSha256   0x6155199bddf1c49299f869b33baae64b37cf536c19db19b341af782160c7ea1b
feedbackHash         0x0cfb5e88199f41bdf9cfe3d4cd8c46a0ca4bd90ff3d6c12176827ebd9c0aadf3
reviewBytes          449
```

Changing `three` to `thrEe` in the supplied report changes the deliverable digest. Changing a digit of the record fingerprint changes the review file hash. Neither edited input verifies against its original evidence.

## Paired job example

For job 900001, save `payerBundle` and `workerBundle` as canonical JSON in `payer.json` and `worker.json`. Write the literal UTF-8 `report` string to `report.txt` without a trailing newline. Replay the recorded `rpc` replies and supply `eth_blockNumber` with empty parameters and the synthetic tip `0x88788b0` (143100080) for the confirmation check. Substitute the fixture’s `reviewTx` in this command.

```sh
oak verify payer.json worker.json --report report.txt --review <reviewTx>
```

Both signatures, payment, content and stamp coverage should match. The payer’s review should verify. Change `three` to `thrEe` in the report to see a content mismatch.

<details>
<summary>Job vector with both bundles and recorded replies (JSON)</summary>

```json
{
  "description": "Synthetic job 900001 on chain 4663. Save payerBundle and workerBundle as separate canonical JSON files and report as UTF-8 without a newline. Replay rpc by method and params for oak verify payer.json worker.json --report report.txt --review <reviewTx>. No live transactions.",
  "payerBundle": {
    "version": 1,
    "record": {
      "version": 1,
      "purchase": "job",
      "side": "payer",
      "chainId": 4663,
      "terms": {
        "board": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
        "jobId": "900001",
        "payer": "0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
        "token": "0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168",
        "reward": "5000000",
        "kind": 255,
        "params": "0xbb62f932aa1b0270eca54da3b948de5f46826dbe3a89f842dd80c1908f52ebde",
        "deadline": 1798000000,
        "fundingTx": "0xb5f71cb46872c20fb35f9d31e2c25b797d168e8fe5f20d9dcc46b9db826c9f24"
      },
      "payerSignature": "0x105d19e93efb91fceaf593520832e986b3c8f3a543621eea89862ee7c3c4dcad6ff4185df2506dee0efc310fd33e790ad5961c5ffb5089000ccdc61fd2a97f8b1b"
    },
    "transactions": {
      "acceptTx": "0xd62031d7d89e7572e78e29d754541d12f83668c2a226381f5e25b0776c0c1903",
      "deliverTx": "0xad2ae50adda179e7758482d8950d90920bd4289cf1f8b5919c559df1c25ab885",
      "payoutTx": "0xed9036323487c7653f71b255668b517b2b45a23795d34b63a5a03205869d7ad7"
    },
    "rows": [
      "{\"version\":2,\"sequence\":1,\"id\":\"db77e2af-8cd1-4425-9b38-2a92466a8741\",\"time\":\"2026-12-23T02:40:01.000Z\",\"event\":\"link\",\"chainId\":4663,\"purchase\":\"job\",\"code\":\"JOB-900001\",\"buyer\":\"0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF\",\"recordSha256\":\"0x2a62e7b57b898264804fbc44219e79fbc91ab068af0aa1d1c0fe4b8c6bf46aba\",\"paymentHash\":\"0xb5f71cb46872c20fb35f9d31e2c25b797d168e8fe5f20d9dcc46b9db826c9f24\",\"deliveredAt\":\"2026-12-23T01:40:00.000Z\",\"previousHash\":\"0000000000000000000000000000000000000000000000000000000000000000\",\"hash\":\"b47271feeda21759e7f4c225c3a16c885f442b9eca0e97f0bc76e1b8ba9576b7\"}",
      "{\"version\":1,\"sequence\":2,\"id\":\"8024bad5-1172-4177-9043-a17619d77775\",\"time\":\"2026-12-23T02:40:02.000Z\",\"event\":\"decision\",\"chainId\":4663,\"tool\":\"relay_bridge_out\",\"kind\":\"transaction\",\"contracts\":[\"0x4cD00E387622C35bDDB9b4c962C136462338BC31\"],\"agentReason\":\"Synthetic stamp for payer.\",\"module\":\"relay\",\"summary\":\"Request transaction: relay_bridge_out.\",\"decision\":\"auto_approved\",\"actor\":\"auto_mode\",\"usdEstimateE18\":null,\"reason\":null,\"decisionId\":null,\"transactionHash\":null,\"previousHash\":\"b47271feeda21759e7f4c225c3a16c885f442b9eca0e97f0bc76e1b8ba9576b7\",\"hash\":\"d8b7e3db4b31013a102c0c863c87493d5506318ef2a9c01371597fb6e8a30acf\"}"
    ],
    "stampHash": "0x8a828c20ae67fb573450c95198ff227884385f0aadc7f163f1e486dc2cb0cd49"
  },
  "workerBundle": {
    "version": 1,
    "record": {
      "version": 1,
      "purchase": "job",
      "side": "worker",
      "chainId": 4663,
      "terms": {
        "board": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
        "jobId": "900001",
        "payer": "0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
        "token": "0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168",
        "reward": "5000000",
        "kind": 255,
        "params": "0xbb62f932aa1b0270eca54da3b948de5f46826dbe3a89f842dd80c1908f52ebde",
        "deadline": 1798000000,
        "fundingTx": "0xb5f71cb46872c20fb35f9d31e2c25b797d168e8fe5f20d9dcc46b9db826c9f24"
      },
      "receipt": {
        "termsDigest": "0x33032c84bb85fed360c3998aaa4e70088a159d98bf6ab5ed8af2c4a48c63e3bf",
        "jobId": "900001",
        "worker": "0x6813Eb9362372EEF6200f3b1dbC3f819671cBA69",
        "acceptTx": "0xd62031d7d89e7572e78e29d754541d12f83668c2a226381f5e25b0776c0c1903",
        "deliverTx": "0xad2ae50adda179e7758482d8950d90920bd4289cf1f8b5919c559df1c25ab885",
        "deliverable": "0xe20a5706dda5f0e97c830afdb58a484f5255e3ee03a40d4f3ba073cffefb5623",
        "deliveredAt": 1797990000,
        "payoutTx": "0xed9036323487c7653f71b255668b517b2b45a23795d34b63a5a03205869d7ad7",
        "blockNumber": "143100000",
        "blockHash": "0x175718ac98b78be21e898b56cc0bae27e9031335dc1d4418a1bee2b6923fcdcf",
        "paidAt": 1797993600,
        "rewardPaid": "5000000",
        "bondReturned": "250000",
        "outcome": "approved"
      },
      "workerSignature": "0xc2517f4a6a2fc678c71f0b28a3f9e117171736141dac10442504b5fa4f00bdbe2e454b408ad25dcc67bcfec72dd2a3ac0945f3ffbe2b37c57c98f6b3d8f2df981c"
    },
    "rows": [
      "{\"version\":2,\"sequence\":1,\"id\":\"db77e2af-8cd1-4425-9b38-2a92466a8741\",\"time\":\"2026-12-23T02:40:01.000Z\",\"event\":\"link\",\"chainId\":4663,\"purchase\":\"job\",\"code\":\"JOB-900001\",\"buyer\":\"0x6813Eb9362372EEF6200f3b1dbC3f819671cBA69\",\"recordSha256\":\"0x6155199bddf1c49299f869b33baae64b37cf536c19db19b341af782160c7ea1b\",\"paymentHash\":\"0xed9036323487c7653f71b255668b517b2b45a23795d34b63a5a03205869d7ad7\",\"deliveredAt\":\"2026-12-23T01:40:00.000Z\",\"previousHash\":\"0000000000000000000000000000000000000000000000000000000000000000\",\"hash\":\"931e31556a8bfe8c0e56f11381af078fe2907206b456d1e6c58bcdb0e11d837d\"}",
      "{\"version\":1,\"sequence\":2,\"id\":\"8024bad5-1172-4177-9043-a17619d77775\",\"time\":\"2026-12-23T02:40:02.000Z\",\"event\":\"decision\",\"chainId\":4663,\"tool\":\"relay_bridge_out\",\"kind\":\"transaction\",\"contracts\":[\"0x4cD00E387622C35bDDB9b4c962C136462338BC31\"],\"agentReason\":\"Synthetic stamp for worker.\",\"module\":\"relay\",\"summary\":\"Request transaction: relay_bridge_out.\",\"decision\":\"auto_approved\",\"actor\":\"auto_mode\",\"usdEstimateE18\":null,\"reason\":null,\"decisionId\":null,\"transactionHash\":null,\"previousHash\":\"931e31556a8bfe8c0e56f11381af078fe2907206b456d1e6c58bcdb0e11d837d\",\"hash\":\"4731d5615789c874fec17acb9228a647130a86db394bb742fc613dec507e2ca5\"}"
    ],
    "stampHash": "0xf3bd6b4c55f8958d7bdbcf6caf58197e597d6b69f57bf5be41572b2ca7ea2b9e"
  },
  "report": "Synthetic report for job 900001: all three endpoints answered at 2026-12-21T18:00:00Z.",
  "reviewTx": "0x7feecf9be0d73678bdce64d7e3d7753dd53ddc46dad86162d2c98f8626217962",
  "review": {
    "file": {
      "agentId": 4242,
      "agentRegistry": "eip155:4663:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432",
      "clientAddress": "eip155:4663:0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
      "createdAt": "2026-12-21T20:00:00Z",
      "oak": {
        "format": "oak-review/1",
        "job": {
          "board": "eip155:4663:0x77D33320f782Be4D84c7931F102D99228Beff5C4",
          "jobId": "900001"
        },
        "recordSha256": "0x2a62e7b57b898264804fbc44219e79fbc91ab068af0aa1d1c0fe4b8c6bf46aba"
      },
      "tag1": "starred",
      "value": 95,
      "valueDecimals": 0
    },
    "bytesLength": 449,
    "uriLength": 629,
    "feedbackURI": "data:application/json;base64,eyJhZ2VudElkIjo0MjQyLCJhZ2VudFJlZ2lzdHJ5IjoiZWlwMTU1OjQ2NjM6MHg4MDA0QTE2OUZCNGEzMzI1MTM2RUIyOWZBMGNlQjZEMmU1MzlhNDMyIiwiY2xpZW50QWRkcmVzcyI6ImVpcDE1NTo0NjYzOjB4MkI1QUQ1YzQ3OTVjMDI2NTE0ZjgzMTdjN2EyMTVFMjE4RGNDRDZjRiIsImNyZWF0ZWRBdCI6IjIwMjYtMTItMjFUMjA6MDA6MDBaIiwib2FrIjp7ImZvcm1hdCI6Im9hay1yZXZpZXcvMSIsImpvYiI6eyJib2FyZCI6ImVpcDE1NTo0NjYzOjB4NzdEMzMzMjBmNzgyQmU0RDg0Yzc5MzFGMTAyRDk5MjI4QmVmZjVDNCIsImpvYklkIjoiOTAwMDAxIn0sInJlY29yZFNoYTI1NiI6IjB4MmE2MmU3YjU3Yjg5ODI2NDgwNGZiYzQ0MjE5ZTc5ZmJjOTFhYjA2OGFmMGFhMWQxYzBmZTRiOGM2YmY0NmFiYSJ9LCJ0YWcxIjoic3RhcnJlZCIsInZhbHVlIjo5NSwidmFsdWVEZWNpbWFscyI6MH0=",
    "feedbackHash": "0x0cfb5e88199f41bdf9cfe3d4cd8c46a0ca4bd90ff3d6c12176827ebd9c0aadf3"
  },
  "expected": {
    "termsDigest": "0x33032c84bb85fed360c3998aaa4e70088a159d98bf6ab5ed8af2c4a48c63e3bf",
    "deliverable": "0xe20a5706dda5f0e97c830afdb58a484f5255e3ee03a40d4f3ba073cffefb5623",
    "receiptDigest": "0x0c69153c09b2c76f129dd72e44945741d3c23c7ed70a33011a6b289984771201",
    "payerRecordSha256": "0x2a62e7b57b898264804fbc44219e79fbc91ab068af0aa1d1c0fe4b8c6bf46aba",
    "workerRecordSha256": "0x6155199bddf1c49299f869b33baae64b37cf536c19db19b341af782160c7ea1b",
    "feedbackHash": "0x0cfb5e88199f41bdf9cfe3d4cd8c46a0ca4bd90ff3d6c12176827ebd9c0aadf3",
    "payerBundleSha256": "0xb97bdca004dc83b66e7544265560ffba194e7efcb958d3f004eacf2f68214203",
    "workerBundleSha256": "0x3317b53e10daf8330f4f0514b3ef9f46ff8c87dda4fbc7b5fef652eb6a8d8503",
    "checks": {
      "signatures": "match",
      "payment": "match",
      "content": "match",
      "stamp": "match"
    },
    "review": "verified"
  },
  "changed": {
    "report": "Synthetic report for job 900001: all thrEe endpoints answered at 2026-12-21T18:00:00Z.",
    "deliverable": "0x78cada865a6690a466b526af09b85cec8ccfda46784a5c5c5a918e467e66dfb8",
    "feedbackHash": "0x451b9781bde935c9dfbb73d673a2d00976767a4d8ccf684f972f36e4fb0e103e"
  },
  "rpc": [
    {
      "method": "eth_chainId",
      "params": [],
      "result": "0x1237"
    },
    {
      "method": "eth_getTransactionByHash",
      "params": [
        "0xb5f71cb46872c20fb35f9d31e2c25b797d168e8fe5f20d9dcc46b9db826c9f24"
      ],
      "result": {
        "blockNumber": "0x8878842",
        "blockHash": "0xd77081e75f09495ba3d535a230883e7fc57a577b6542a415063fdd37cda89397",
        "transactionIndex": "0x0",
        "from": "0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
        "to": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
        "hash": "0xb5f71cb46872c20fb35f9d31e2c25b797d168e8fe5f20d9dcc46b9db826c9f24",
        "input": "0x380cff590000000000000000000000005fc5360d0400a0fd4f2af552add042d716f1d16800000000000000000000000000000000000000000000000000000000000000ffbb62f932aa1b0270eca54da3b948de5f46826dbe3a89f842dd80c1908f52ebde00000000000000000000000000000000000000000000000000000000004c4b400000000000000000000000000000000000000000000000000000000000002800",
        "value": "0x0",
        "chainId": "0x1237"
      }
    },
    {
      "method": "eth_getTransactionReceipt",
      "params": [
        "0xb5f71cb46872c20fb35f9d31e2c25b797d168e8fe5f20d9dcc46b9db826c9f24"
      ],
      "result": {
        "blockNumber": "0x8878842",
        "blockHash": "0xd77081e75f09495ba3d535a230883e7fc57a577b6542a415063fdd37cda89397",
        "transactionIndex": "0x0",
        "from": "0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
        "to": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
        "transactionHash": "0xb5f71cb46872c20fb35f9d31e2c25b797d168e8fe5f20d9dcc46b9db826c9f24",
        "status": "0x1",
        "logs": [
          {
            "blockNumber": "0x8878842",
            "blockHash": "0xd77081e75f09495ba3d535a230883e7fc57a577b6542a415063fdd37cda89397",
            "transactionIndex": "0x0",
            "transactionHash": "0xb5f71cb46872c20fb35f9d31e2c25b797d168e8fe5f20d9dcc46b9db826c9f24",
            "logIndex": "0x0",
            "removed": false,
            "address": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
            "topics": [
              "0xba8d5f25bd71a2b4b87e7015b74d331c010c4bae3e078592921e67729c2b7780",
              "0x00000000000000000000000000000000000000000000000000000000000dbba1",
              "0x0000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf"
            ],
            "data": "0x00000000000000000000000000000000000000000000000000000000000000ff00000000000000000000000000000000000000000000000000000000004c4b40000000000000000000000000000000000000000000000000000000006b2b4d80bb62f932aa1b0270eca54da3b948de5f46826dbe3a89f842dd80c1908f52ebde0000000000000000000000005fc5360d0400a0fd4f2af552add042d716f1d168"
          }
        ]
      }
    },
    {
      "method": "eth_getBlockByNumber",
      "params": [
        "0x8878842",
        false
      ],
      "result": {
        "number": "0x8878842",
        "hash": "0xd77081e75f09495ba3d535a230883e7fc57a577b6542a415063fdd37cda89397",
        "timestamp": "0x6b2b2580",
        "transactions": [
          "0xb5f71cb46872c20fb35f9d31e2c25b797d168e8fe5f20d9dcc46b9db826c9f24"
        ]
      }
    },
    {
      "method": "eth_getTransactionByHash",
      "params": [
        "0xd62031d7d89e7572e78e29d754541d12f83668c2a226381f5e25b0776c0c1903"
      ],
      "result": {
        "blockNumber": "0x887884c",
        "blockHash": "0x91e4d2035ba74f5e997fe250666c90bb206ef769c60d863af408a5fd58685f34",
        "transactionIndex": "0x0",
        "from": "0x6813Eb9362372EEF6200f3b1dbC3f819671cBA69",
        "to": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
        "hash": "0xd62031d7d89e7572e78e29d754541d12f83668c2a226381f5e25b0776c0c1903",
        "input": "0x86e6da7a00000000000000000000000000000000000000000000000000000000000dbba1000000000000000000000000000000000000000000000000000000006b2b4d80000000000000000000000000000000000000000000000000000000000000006000000000000000000000000000000000000000000000000000000000000000011100000000000000000000000000000000000000000000000000000000000000",
        "value": "0x0",
        "chainId": "0x1237"
      }
    },
    {
      "method": "eth_getTransactionReceipt",
      "params": [
        "0xd62031d7d89e7572e78e29d754541d12f83668c2a226381f5e25b0776c0c1903"
      ],
      "result": {
        "blockNumber": "0x887884c",
        "blockHash": "0x91e4d2035ba74f5e997fe250666c90bb206ef769c60d863af408a5fd58685f34",
        "transactionIndex": "0x0",
        "from": "0x6813Eb9362372EEF6200f3b1dbC3f819671cBA69",
        "to": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
        "transactionHash": "0xd62031d7d89e7572e78e29d754541d12f83668c2a226381f5e25b0776c0c1903",
        "status": "0x1",
        "logs": [
          {
            "blockNumber": "0x887884c",
            "blockHash": "0x91e4d2035ba74f5e997fe250666c90bb206ef769c60d863af408a5fd58685f34",
            "transactionIndex": "0x0",
            "transactionHash": "0xd62031d7d89e7572e78e29d754541d12f83668c2a226381f5e25b0776c0c1903",
            "logIndex": "0x0",
            "removed": false,
            "address": "0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168",
            "topics": [
              "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
              "0x0000000000000000000000006813eb9362372eef6200f3b1dbc3f819671cba69",
              "0x00000000000000000000000077d33320f782be4d84c7931f102d99228beff5c4"
            ],
            "data": "0x000000000000000000000000000000000000000000000000000000000003d090"
          }
        ]
      }
    },
    {
      "method": "eth_getBlockByNumber",
      "params": [
        "0x887884c",
        false
      ],
      "result": {
        "number": "0x887884c",
        "hash": "0x91e4d2035ba74f5e997fe250666c90bb206ef769c60d863af408a5fd58685f34",
        "timestamp": "0x6b2b25f8",
        "transactions": [
          "0xd62031d7d89e7572e78e29d754541d12f83668c2a226381f5e25b0776c0c1903"
        ]
      }
    },
    {
      "method": "eth_getTransactionByHash",
      "params": [
        "0xad2ae50adda179e7758482d8950d90920bd4289cf1f8b5919c559df1c25ab885"
      ],
      "result": {
        "blockNumber": "0x8878856",
        "blockHash": "0xac823389d4f3093f3cc8ecd40b52a1cc3bec7382e79cb47affa28a3bd7bad3d5",
        "transactionIndex": "0x0",
        "from": "0x6813Eb9362372EEF6200f3b1dbC3f819671cBA69",
        "to": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
        "hash": "0xad2ae50adda179e7758482d8950d90920bd4289cf1f8b5919c559df1c25ab885",
        "input": "0xd9b42a7f00000000000000000000000000000000000000000000000000000000000dbba1e20a5706dda5f0e97c830afdb58a484f5255e3ee03a40d4f3ba073cffefb5623",
        "value": "0x0",
        "chainId": "0x1237"
      }
    },
    {
      "method": "eth_getTransactionReceipt",
      "params": [
        "0xad2ae50adda179e7758482d8950d90920bd4289cf1f8b5919c559df1c25ab885"
      ],
      "result": {
        "blockNumber": "0x8878856",
        "blockHash": "0xac823389d4f3093f3cc8ecd40b52a1cc3bec7382e79cb47affa28a3bd7bad3d5",
        "transactionIndex": "0x0",
        "from": "0x6813Eb9362372EEF6200f3b1dbC3f819671cBA69",
        "to": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
        "transactionHash": "0xad2ae50adda179e7758482d8950d90920bd4289cf1f8b5919c559df1c25ab885",
        "status": "0x1",
        "logs": []
      }
    },
    {
      "method": "eth_getBlockByNumber",
      "params": [
        "0x8878856",
        false
      ],
      "result": {
        "number": "0x8878856",
        "hash": "0xac823389d4f3093f3cc8ecd40b52a1cc3bec7382e79cb47affa28a3bd7bad3d5",
        "timestamp": "0x6b2b2670",
        "transactions": [
          "0xad2ae50adda179e7758482d8950d90920bd4289cf1f8b5919c559df1c25ab885"
        ]
      }
    },
    {
      "method": "eth_getTransactionByHash",
      "params": [
        "0xed9036323487c7653f71b255668b517b2b45a23795d34b63a5a03205869d7ad7"
      ],
      "result": {
        "blockNumber": "0x8878860",
        "blockHash": "0x175718ac98b78be21e898b56cc0bae27e9031335dc1d4418a1bee2b6923fcdcf",
        "transactionIndex": "0x0",
        "from": "0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
        "to": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
        "hash": "0xed9036323487c7653f71b255668b517b2b45a23795d34b63a5a03205869d7ad7",
        "input": "0xb759f95400000000000000000000000000000000000000000000000000000000000dbba1",
        "value": "0x0",
        "chainId": "0x1237"
      }
    },
    {
      "method": "eth_getTransactionReceipt",
      "params": [
        "0xed9036323487c7653f71b255668b517b2b45a23795d34b63a5a03205869d7ad7"
      ],
      "result": {
        "blockNumber": "0x8878860",
        "blockHash": "0x175718ac98b78be21e898b56cc0bae27e9031335dc1d4418a1bee2b6923fcdcf",
        "transactionIndex": "0x0",
        "from": "0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
        "to": "0x77D33320f782Be4D84c7931F102D99228Beff5C4",
        "transactionHash": "0xed9036323487c7653f71b255668b517b2b45a23795d34b63a5a03205869d7ad7",
        "status": "0x1",
        "logs": [
          {
            "blockNumber": "0x8878860",
            "blockHash": "0x175718ac98b78be21e898b56cc0bae27e9031335dc1d4418a1bee2b6923fcdcf",
            "transactionIndex": "0x0",
            "transactionHash": "0xed9036323487c7653f71b255668b517b2b45a23795d34b63a5a03205869d7ad7",
            "logIndex": "0x0",
            "removed": false,
            "address": "0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168",
            "topics": [
              "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
              "0x00000000000000000000000077d33320f782be4d84c7931f102d99228beff5c4",
              "0x0000000000000000000000006813eb9362372eef6200f3b1dbc3f819671cba69"
            ],
            "data": "0x00000000000000000000000000000000000000000000000000000000004c4b40"
          },
          {
            "blockNumber": "0x8878860",
            "blockHash": "0x175718ac98b78be21e898b56cc0bae27e9031335dc1d4418a1bee2b6923fcdcf",
            "transactionIndex": "0x0",
            "transactionHash": "0xed9036323487c7653f71b255668b517b2b45a23795d34b63a5a03205869d7ad7",
            "logIndex": "0x1",
            "removed": false,
            "address": "0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168",
            "topics": [
              "0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
              "0x00000000000000000000000077d33320f782be4d84c7931f102d99228beff5c4",
              "0x0000000000000000000000006813eb9362372eef6200f3b1dbc3f819671cba69"
            ],
            "data": "0x000000000000000000000000000000000000000000000000000000000003d090"
          }
        ]
      }
    },
    {
      "method": "eth_getBlockByNumber",
      "params": [
        "0x8878860",
        false
      ],
      "result": {
        "number": "0x8878860",
        "hash": "0x175718ac98b78be21e898b56cc0bae27e9031335dc1d4418a1bee2b6923fcdcf",
        "timestamp": "0x6b2b3480",
        "transactions": [
          "0xed9036323487c7653f71b255668b517b2b45a23795d34b63a5a03205869d7ad7"
        ]
      }
    },
    {
      "method": "eth_getTransactionByHash",
      "params": [
        "0x8a828c20ae67fb573450c95198ff227884385f0aadc7f163f1e486dc2cb0cd49"
      ],
      "result": {
        "blockNumber": "0x887886a",
        "blockHash": "0x6b01827612f43b96ebc1cf7ef1259bed7f15951a80a8f8af855dae33ea4a8863",
        "transactionIndex": "0x0",
        "from": "0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
        "to": "0x4cD00E387622C35bDDB9b4c962C136462338BC31",
        "hash": "0x8a828c20ae67fb573450c95198ff227884385f0aadc7f163f1e486dc2cb0cd49",
        "input": "0x49290c1c0000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf0000000000000000000000000000000000000000000000000000000000000001d8b7e3db4b31013a102c0c863c87493d5506318ef2a9c01371597fb6e8a30acf4f6b",
        "value": "0x1",
        "chainId": "0x1237"
      }
    },
    {
      "method": "eth_getTransactionReceipt",
      "params": [
        "0x8a828c20ae67fb573450c95198ff227884385f0aadc7f163f1e486dc2cb0cd49"
      ],
      "result": {
        "blockNumber": "0x887886a",
        "blockHash": "0x6b01827612f43b96ebc1cf7ef1259bed7f15951a80a8f8af855dae33ea4a8863",
        "transactionIndex": "0x0",
        "from": "0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
        "to": "0x4cD00E387622C35bDDB9b4c962C136462338BC31",
        "transactionHash": "0x8a828c20ae67fb573450c95198ff227884385f0aadc7f163f1e486dc2cb0cd49",
        "status": "0x1",
        "logs": []
      }
    },
    {
      "method": "eth_getBlockByNumber",
      "params": [
        "0x887886a",
        false
      ],
      "result": {
        "number": "0x887886a",
        "hash": "0x6b01827612f43b96ebc1cf7ef1259bed7f15951a80a8f8af855dae33ea4a8863",
        "timestamp": "0x6b2b348a",
        "transactions": [
          "0x8a828c20ae67fb573450c95198ff227884385f0aadc7f163f1e486dc2cb0cd49"
        ]
      }
    },
    {
      "method": "eth_getTransactionByHash",
      "params": [
        "0xf3bd6b4c55f8958d7bdbcf6caf58197e597d6b69f57bf5be41572b2ca7ea2b9e"
      ],
      "result": {
        "blockNumber": "0x8878874",
        "blockHash": "0xcefa00e532c5bf26ddb5a52a7bc2a202efb5b38283b072613a8a9ed1cab73647",
        "transactionIndex": "0x0",
        "from": "0x6813Eb9362372EEF6200f3b1dbC3f819671cBA69",
        "to": "0x4cD00E387622C35bDDB9b4c962C136462338BC31",
        "hash": "0xf3bd6b4c55f8958d7bdbcf6caf58197e597d6b69f57bf5be41572b2ca7ea2b9e",
        "input": "0x49290c1c0000000000000000000000006813eb9362372eef6200f3b1dbc3f819671cba6900000000000000000000000000000000000000000000000000000000000000014731d5615789c874fec17acb9228a647130a86db394bb742fc613dec507e2ca54f6b",
        "value": "0x1",
        "chainId": "0x1237"
      }
    },
    {
      "method": "eth_getTransactionReceipt",
      "params": [
        "0xf3bd6b4c55f8958d7bdbcf6caf58197e597d6b69f57bf5be41572b2ca7ea2b9e"
      ],
      "result": {
        "blockNumber": "0x8878874",
        "blockHash": "0xcefa00e532c5bf26ddb5a52a7bc2a202efb5b38283b072613a8a9ed1cab73647",
        "transactionIndex": "0x0",
        "from": "0x6813Eb9362372EEF6200f3b1dbC3f819671cBA69",
        "to": "0x4cD00E387622C35bDDB9b4c962C136462338BC31",
        "transactionHash": "0xf3bd6b4c55f8958d7bdbcf6caf58197e597d6b69f57bf5be41572b2ca7ea2b9e",
        "status": "0x1",
        "logs": []
      }
    },
    {
      "method": "eth_getBlockByNumber",
      "params": [
        "0x8878874",
        false
      ],
      "result": {
        "number": "0x8878874",
        "hash": "0xcefa00e532c5bf26ddb5a52a7bc2a202efb5b38283b072613a8a9ed1cab73647",
        "timestamp": "0x6b2b3494",
        "transactions": [
          "0xf3bd6b4c55f8958d7bdbcf6caf58197e597d6b69f57bf5be41572b2ca7ea2b9e"
        ]
      }
    },
    {
      "method": "eth_getTransactionByHash",
      "params": [
        "0x7feecf9be0d73678bdce64d7e3d7753dd53ddc46dad86162d2c98f8626217962"
      ],
      "result": {
        "blockNumber": "0x887887e",
        "blockHash": "0x39a45b37441357914224fe0c4df0881af370e258f26a970fe944acf0b0a19fa1",
        "transactionIndex": "0x0",
        "from": "0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
        "to": "0x8004BAa17C55a88189AE136b182e5fdA19dE9b63",
        "hash": "0x7feecf9be0d73678bdce64d7e3d7753dd53ddc46dad86162d2c98f8626217962",
        "input": "0x3c036a7e0000000000000000000000000000000000000000000000000000000000001092000000000000000000000000000000000000000000000000000000000000005f000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000016000000000000000000000000000000000000000000000000000000000000001800cfb5e88199f41bdf9cfe3d4cd8c46a0ca4bd90ff3d6c12176827ebd9c0aadf300000000000000000000000000000000000000000000000000000000000000077374617272656400000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000275646174613a6170706c69636174696f6e2f6a736f6e3b6261736536342c65794a685a32567564456c6b496a6f304d6a51794c434a685a32567564464a6c5a326c7a64484a35496a6f695a576c774d5455314f6a51324e6a4d364d4867344d444130515445324f555a434e47457a4d7a49314d544d32525549794f575a424d474e6c516a5a454d6d55314d7a6c684e444d7949697769593278705a5735305157526b636d567a63794936496d5670634445314e546f304e6a597a4f6a42344d6b493151555131597a51334f54566a4d4449324e5445305a6a677a4d54646a4e3245794d5456464d6a453452474e4452445a6a52694973496d4e795a5746305a57524264434936496a49774d6a59744d5449744d6a46554d6a41364d4441364d4442614969776962324672496a7037496d5a76636d316864434936496d3968617931795a585a705a5863764d534973496d70765969493665794a69623246795a434936496d5670634445314e546f304e6a597a4f6a42344e7a64454d7a4d7a4d6a426d4e7a6779516d553052446730597a63354d7a46474d54417952446b354d6a4934516d566d5a6a56444e434973496d7076596b6c6b496a6f694f5441774d444178496e3073496e4a6c593239795a464e6f595449314e694936496a42344d6d45324d6d5533596a5533596a67354f4449324e4467774e475a69597a51304d6a45355a5463355a6d4a6a4f544668596a41324f47466d4d4746684d575178597a426d5a5452694f474d32596d59304e6d466959534a394c434a3059576378496a6f6963335268636e4a6c5a434973496e5a686248566c496a6f354e537769646d4673645756455a574e7062574673637949364d48303d0000000000000000000000",
        "value": "0x0",
        "chainId": "0x1237"
      }
    },
    {
      "method": "eth_getTransactionReceipt",
      "params": [
        "0x7feecf9be0d73678bdce64d7e3d7753dd53ddc46dad86162d2c98f8626217962"
      ],
      "result": {
        "blockNumber": "0x887887e",
        "blockHash": "0x39a45b37441357914224fe0c4df0881af370e258f26a970fe944acf0b0a19fa1",
        "transactionIndex": "0x0",
        "from": "0x2B5AD5c4795c026514f8317c7a215E218DcCD6cF",
        "to": "0x8004BAa17C55a88189AE136b182e5fdA19dE9b63",
        "transactionHash": "0x7feecf9be0d73678bdce64d7e3d7753dd53ddc46dad86162d2c98f8626217962",
        "status": "0x1",
        "logs": [
          {
            "blockNumber": "0x887887e",
            "blockHash": "0x39a45b37441357914224fe0c4df0881af370e258f26a970fe944acf0b0a19fa1",
            "transactionIndex": "0x0",
            "transactionHash": "0x7feecf9be0d73678bdce64d7e3d7753dd53ddc46dad86162d2c98f8626217962",
            "logIndex": "0x0",
            "removed": false,
            "address": "0x8004BAa17C55a88189AE136b182e5fdA19dE9b63",
            "topics": [
              "0x6a4a61743519c9d648a14e6493f47dbe3ff1aa29e7785c96c8326a205e58febc",
              "0x0000000000000000000000000000000000000000000000000000000000001092",
              "0x0000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf",
              "0xd6be4ef8f6e81499fcacb6176a8acae193c21b062774e32379bf3b823e83bd19"
            ],
            "data": "0x0000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000005f000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000016000000000000000000000000000000000000000000000000000000000000001800cfb5e88199f41bdf9cfe3d4cd8c46a0ca4bd90ff3d6c12176827ebd9c0aadf300000000000000000000000000000000000000000000000000000000000000077374617272656400000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000275646174613a6170706c69636174696f6e2f6a736f6e3b6261736536342c65794a685a32567564456c6b496a6f304d6a51794c434a685a32567564464a6c5a326c7a64484a35496a6f695a576c774d5455314f6a51324e6a4d364d4867344d444130515445324f555a434e47457a4d7a49314d544d32525549794f575a424d474e6c516a5a454d6d55314d7a6c684e444d7949697769593278705a5735305157526b636d567a63794936496d5670634445314e546f304e6a597a4f6a42344d6b493151555131597a51334f54566a4d4449324e5445305a6a677a4d54646a4e3245794d5456464d6a453452474e4452445a6a52694973496d4e795a5746305a57524264434936496a49774d6a59744d5449744d6a46554d6a41364d4441364d4442614969776962324672496a7037496d5a76636d316864434936496d3968617931795a585a705a5863764d534973496d70765969493665794a69623246795a434936496d5670634445314e546f304e6a597a4f6a42344e7a64454d7a4d7a4d6a426d4e7a6779516d553052446730597a63354d7a46474d54417952446b354d6a4934516d566d5a6a56444e434973496d7076596b6c6b496a6f694f5441774d444178496e3073496e4a6c593239795a464e6f595449314e694936496a42344d6d45324d6d5533596a5533596a67354f4449324e4467774e475a69597a51304d6a45355a5463355a6d4a6a4f544668596a41324f47466d4d4746684d575178597a426d5a5452694f474d32596d59304e6d466959534a394c434a3059576378496a6f6963335268636e4a6c5a434973496e5a686248566c496a6f354e537769646d4673645756455a574e7062574673637949364d48303d0000000000000000000000"
          }
        ]
      }
    },
    {
      "method": "eth_getBlockByNumber",
      "params": [
        "0x887887e",
        false
      ],
      "result": {
        "number": "0x887887e",
        "hash": "0x39a45b37441357914224fe0c4df0881af370e258f26a970fe944acf0b0a19fa1",
        "timestamp": "0x6b2b4290",
        "transactions": [
          "0x7feecf9be0d73678bdce64d7e3d7753dd53ddc46dad86162d2c98f8626217962"
        ]
      }
    },
    {
      "method": "eth_call",
      "params": [
        {
          "data": "0xbbd89b9b00000000000000000000000000000000000000000000000000000000000dbba1",
          "to": "0x77D33320f782Be4D84c7931F102D99228Beff5C4"
        },
        "latest"
      ],
      "result": "0x0000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf0000000000000000000000006813eb9362372eef6200f3b1dbc3f819671cba6900000000000000000000000000000000000000000000000000000000004c4b40000000000000000000000000000000000000000000000000000000000003d090000000000000000000000000000000000000000000000000000000006b2b2580000000000000000000000000000000000000000000000000000000006b2b4d80000000000000000000000000000000000000000000000000000000006b2b267000000000000000000000000000000000000000000000000000000000000000ff0000000000000000000000000000000000000000000000000000000000000003bb62f932aa1b0270eca54da3b948de5f46826dbe3a89f842dd80c1908f52ebdee20a5706dda5f0e97c830afdb58a484f5255e3ee03a40d4f3ba073cffefb56230000000000000000000000005fc5360d0400a0fd4f2af552add042d716f1d168"
    },
    {
      "method": "eth_call",
      "params": [
        {
          "data": "0x6352211e0000000000000000000000000000000000000000000000000000000000001092",
          "to": "0x8004A169FB4a3325136EB29fA0ceB6D2e539a432"
        },
        "0x887887e"
      ],
      "result": "0x0000000000000000000000006813eb9362372eef6200f3b1dbc3f819671cba69"
    },
    {
      "method": "eth_call",
      "params": [
        {
          "data": "0x003395090000000000000000000000000000000000000000000000000000000000001092",
          "to": "0x8004A169FB4a3325136EB29fA0ceB6D2e539a432"
        },
        "0x887887e"
      ],
      "result": "0x0000000000000000000000000000000000000000000000000000000000000000"
    },
    {
      "method": "eth_call",
      "params": [
        {
          "data": "0x232b081000000000000000000000000000000000000000000000000000000000000010920000000000000000000000002b5ad5c4795c026514f8317c7a215e218dccd6cf0000000000000000000000000000000000000000000000000000000000000001",
          "to": "0x8004BAa17C55a88189AE136b182e5fdA19dE9b63"
        },
        "latest"
      ],
      "result": "0x000000000000000000000000000000000000000000000000000000000000005f000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000a000000000000000000000000000000000000000000000000000000000000000e00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000773746172726564000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
    }
  ]
}
```

</details>
