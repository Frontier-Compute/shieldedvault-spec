# Shielded Prediction Market Protocol Specification

**Version:** 0.1.0
**Status:** DRAFT
**Author:** Zk-nd3r (Frontier Compute)
**Date:** 2026-04-11
**License:** CC-BY-4.0
**Depends on:** ZAP1 On-Chain Protocol v3.0.0, ShieldedVault Spec v0.1.0

## 1. Overview

This specification defines a prediction market protocol where bets are placed, resolved, and settled through Zcash Orchard shielded transactions, with every lifecycle event attested on-chain via ZAP1.

No prediction market with transaction-level privacy exists today. Existing platforms (Kalshi, Polymarket, Metaculus) expose bet sizes, portfolio composition, and P&L to counterparties, operators, or chain observers. This protocol eliminates that exposure by routing all value transfers through the Orchard shielded pool and encoding market operations as structured ZAP1 memo commitments.

**Privacy guarantee.** No counterparty, observer, or chain analyst can determine a participant's bet sizes, portfolio composition, side selection, or cumulative P&L. Only the bettor and the settlement system know the bettor's position.

**Verification guarantee.** Every market creation, outcome resolution, and settlement batch is attested to the ZAP1 Merkle tree and anchored on Zcash mainnet. Anyone can verify that a resolution occurred and that the stated outcome matches the attested evidence hash, without learning which bettors participated or how much they wagered.

**Execution model.** The protocol is designed for autonomous agent execution. A ShieldedVault-conformant agent can discover markets, evaluate risk gates, place bets, track positions, and collect settlements without human intervention. Human bettors interact through the same memo format via any Orchard-capable wallet.

## 2. Actors

### 2.1 Bettor

An agent or human that holds a ShieldedVault (or any Orchard-capable wallet) and places bets on market outcomes. The bettor:

- Sends shielded transactions with structured BET_PLACE memos
- Tracks positions locally in encrypted storage (ShieldedVault policy-bound state)
- Receives shielded payouts on winning bets
- Never reveals bet size, side, or portfolio to any other party

### 2.2 Oracle

A designated entity (human committee, data feed, or agent) that resolves market outcomes. The oracle:

- Creates markets by posting MARKET_CREATE attestations
- Resolves outcomes by posting MARKET_RESOLVE attestations with evidence hashes
- Operates under FROST 2-of-3 threshold signing: no single oracle signer can unilaterally resolve a market
- Is publicly identified by its FROST group key (Zcash unified address)

### 2.3 Market Maker (optional)

Provides liquidity to markets by posting bets on both sides. The market maker:

- Uses the same BET_PLACE memo format as any bettor
- May operate automated spread algorithms
- Receives no special protocol privileges; its edge comes from pricing, not access

### 2.4 Verifier

Any party that checks attestation proofs. The verifier:

- Reconstructs leaf hashes from public resolution data
- Walks ZAP1 Merkle proofs to confirm anchor inclusion
- Confirms anchor transactions on Zcash mainnet
- Requires no trust in the oracle, market maker, or protocol operator

## 3. Event Type Registry

This protocol allocates five new ZAP1 event types in the range 0x10-0x14. Types 0x0A-0x0C are reserved for Crosslink staking (per ONCHAIN_PROTOCOL.md v3.0.0) and are not reused. Types 0x0D-0x0F are left as a buffer for future Crosslink extensions.

| Type | Name | Description | Status |
|------|------|-------------|--------|
| `0x10` | `MARKET_CREATE` | Oracle posts a new prediction market | Draft |
| `0x11` | `BET_PLACE` | Bettor places a shielded bet | Draft |
| `0x12` | `MARKET_RESOLVE` | Oracle attests the market outcome | Draft |
| `0x13` | `BET_SETTLE` | Settlement of a resolved bet position | Draft |
| `0x14` | `CALIBRATION_REPORT` | Oracle calibration score publication | Draft |

All event types follow the ZAP1 wire format:

```
ZAP1:{type_hex}:{payload_hash_hex}
```

Payload hashes use BLAKE2b-256 with personalization `FrontierPM_` (12 bytes, padded). Tree node hashing uses `FrontierPM_MRK`. This separates prediction market leaves from the existing `NordicShield_` domain used by the base ZAP1 deployment.

## 4. Bet Lifecycle

### 4.1 Market Creation

The oracle creates a market by broadcasting a shielded transaction containing a MARKET_CREATE memo.

```
payload = BLAKE2b-256("FrontierPM_", 0x10 || market_id || len(question_hash) || question_hash || resolution_ts_be || oracle_pubkey)
```

The full market descriptor (question text, resolution criteria, resolution source URLs, expiry) is published off-chain (IPFS, operator API, or any content-addressed store). The `question_hash` is SHA-256 of the canonical market descriptor document. The on-chain commitment binds the market parameters without storing them in the memo.

A MARKET_CREATE leaf is inserted into the Merkle tree. The market becomes active when the leaf's anchor transaction is mined.

### 4.2 Bet Placement

A bettor places a bet by sending a shielded Orchard transaction to the market's escrow address. The transaction amount IS the bet amount. The memo contains:

```
payload = BLAKE2b-256("FrontierPM_", 0x11 || market_id || side_byte || len(commitment_hash) || commitment_hash || amount_zat_be)
```

Fields:
- `market_id`: 16-byte market identifier
- `side_byte`: `0x01` = YES, `0x02` = NO
- `commitment_hash`: BLAKE2b-256 of `bettor_secret || market_id || side_byte || amount_zat_be` (32 bytes). This binds the bet parameters to a secret only the bettor knows, enabling claim verification at settlement without revealing the bet on-chain.
- `amount_zat_be`: bet amount in zatoshis, big-endian u64

**Privacy note.** The shielded transaction hides the sender, recipient, and amount from chain observers. The memo is encrypted to the recipient (escrow address). An observer sees only that a shielded transaction occurred. The `side_byte` and `amount_zat_be` in the payload hash are not recoverable from the on-chain commitment without the bettor's secret.

A BET_PLACE leaf is inserted into the Merkle tree. The bettor retains their `bettor_secret` and the leaf hash as proof of bet.

### 4.3 Position Tracking

The bettor's ShieldedVault maintains an encrypted local ledger of open positions:

```json
{
  "market_id": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
  "side": "YES",
  "amount_zat": 100000000,
  "commitment_hash": "9f3e...",
  "leaf_hash": "4a7b...",
  "bettor_secret": "encrypted_blob",
  "placed_at": 1744300000,
  "status": "open"
}
```

This state is policy-bound (ShieldedVault property 2): the agent cannot modify position records without producing an attestation trail. Position data never leaves the vault unencrypted.

### 4.4 Resolution

When the market's resolution condition is met, the oracle broadcasts a MARKET_RESOLVE transaction:

```
payload = BLAKE2b-256("FrontierPM_", 0x12 || market_id || outcome_byte || len(evidence_hash) || evidence_hash || resolution_ts_be)
```

Fields:
- `market_id`: 16-byte market identifier
- `outcome_byte`: `0x01` = YES wins, `0x02` = NO wins, `0x03` = VOID (market cancelled, all bets refunded)
- `evidence_hash`: SHA-256 of the resolution evidence document (data source snapshot, oracle committee signatures, etc.)
- `resolution_ts_be`: actual resolution timestamp, big-endian u64

The resolution evidence document is published off-chain (same channel as the market descriptor). The `evidence_hash` binds it to the on-chain attestation.

Resolution requires FROST 2-of-3 threshold signing. At least two of three oracle signers must participate in the signing ceremony. The resulting transaction is indistinguishable from a single-signer Orchard transaction on-chain.

A MARKET_RESOLVE leaf is inserted into the Merkle tree.

### 4.5 Settlement

After resolution, winning bettors claim payouts. The settlement system processes claims in batches:

1. Bettor submits `bettor_secret` + `leaf_hash` to the settlement endpoint (off-chain, encrypted channel)
2. Settlement system verifies: `commitment_hash == BLAKE2b-256(bettor_secret || market_id || side_byte || amount_zat_be)`
3. Settlement system verifies the BET_PLACE leaf exists in the Merkle tree
4. Settlement system verifies the bet side matches the winning outcome
5. Settlement system computes payout based on the market's payout function
6. A shielded Orchard transaction sends the payout to the bettor's address
7. A BET_SETTLE attestation is broadcast:

```
payload = BLAKE2b-256("FrontierPM_", 0x13 || market_id || len(bet_leaf_hash) || bet_leaf_hash || payout_zat_be || settlement_ts_be)
```

For VOID outcomes, all bettors receive refunds equal to their original bet amount.

Losing bets require no settlement transaction. The escrowed funds are allocated to winners. A batch BET_SETTLE leaf may cover multiple settlements in a single attestation by hashing a Merkle root of individual settlement records.

### 4.6 Calibration

After each resolution, the oracle's Brier score is updated and periodically attested:

```
payload = BLAKE2b-256("FrontierPM_", 0x14 || oracle_pubkey || brier_score_u32_be || markets_resolved_u32_be || calibration_ts_be)
```

Fields:
- `oracle_pubkey`: 32-byte oracle group public key
- `brier_score_u32_be`: Brier score multiplied by 10000 and truncated to u32 (e.g., score 0.15 = 1500). Big-endian.
- `markets_resolved_u32_be`: total markets resolved by this oracle. Big-endian.
- `calibration_ts_be`: timestamp of calibration computation. Big-endian u64.

The Brier score measures calibration quality. Lower is better. A score of 0.0 means the oracle's probability estimates are perfectly calibrated. A score of 1.0 or above means the oracle is no better than random guessing.

Calibration reports are inserted as Merkle leaves. Any verifier can track oracle quality over time by walking the CALIBRATION_REPORT leaf history.

## 5. Memo Format

All prediction market memos use the ZAP1 wire format within the 512-byte Orchard memo field (pre-ZIP 231). Post-ZIP 231, the 16 KiB memo field provides additional space for richer payloads.

### 5.1 Wire Format

```
ZAP1:{type_hex}:{payload_hash_hex}
```

Total: 73 bytes (4 prefix + 1 colon + 2 type hex + 1 colon + 64 hash hex + 1 null). Leaves 439 bytes unused in the 512-byte memo field.

### 5.2 Extended Memo (optional)

For markets that benefit from on-chain metadata, an extended memo format appends structured fields after the payload hash:

```
ZAP1:{type_hex}:{payload_hash_hex}:{extended_fields}
```

Extended fields are TLV-encoded (type-length-value):

| Tag (1 byte) | Meaning | Value encoding |
|---------------|---------|----------------|
| `0x01` | Market question (truncated) | UTF-8, max 200 bytes |
| `0x02` | Resolution deadline | Big-endian u64 unix seconds |
| `0x03` | Oracle address hint | 43 bytes (Orchard raw address) |
| `0x04` | Minimum bet | Big-endian u64 zatoshis |
| `0x05` | Maximum bet | Big-endian u64 zatoshis |

Extended fields are informational. The `payload_hash` remains the canonical commitment. Extended fields are not included in the hash and do not affect Merkle tree construction.

### 5.3 Hash Construction by Type

All hashes use BLAKE2b-256 with personalization `FrontierPM_` unless otherwise noted.

```
MARKET_CREATE      = BLAKE2b-256(0x10 || market_id[16] || len(question_hash)[2] || question_hash[32] || resolution_ts[8] || oracle_pubkey[32])
BET_PLACE          = BLAKE2b-256(0x11 || market_id[16] || side[1] || len(commitment_hash)[2] || commitment_hash[32] || amount_zat[8])
MARKET_RESOLVE     = BLAKE2b-256(0x12 || market_id[16] || outcome[1] || len(evidence_hash)[2] || evidence_hash[32] || resolution_ts[8])
BET_SETTLE         = BLAKE2b-256(0x13 || market_id[16] || len(bet_leaf_hash)[2] || bet_leaf_hash[32] || payout_zat[8] || settlement_ts[8])
CALIBRATION_REPORT = BLAKE2b-256(0x14 || oracle_pubkey[32] || brier_score[4] || markets_resolved[4] || calibration_ts[8])
```

Bracketed numbers indicate field sizes in bytes. Length prefixes are 2-byte big-endian, consistent with ZAP1 base profile encoding.

## 6. Payout Function

### 6.1 Binary Market (YES/NO)

The default payout function is parimutuel:

```
payout(bet) = bet.amount * (total_pool / winning_pool)
```

Where:
- `total_pool` = sum of all YES bets + sum of all NO bets (minus protocol fee)
- `winning_pool` = sum of bets on the winning side
- Protocol fee: 2% of total pool, deducted before payout calculation

If `winning_pool == 0` (no one bet on the winning side), the market is treated as VOID and all bets are refunded.

### 6.2 Fee Structure

| Fee | Rate | Recipient | When |
|-----|------|-----------|------|
| Protocol fee | 2.0% of total pool | Protocol treasury | At settlement |
| Oracle fee | 0.5% of total pool | Oracle address | At settlement |
| Network fee | Variable (Zcash tx fee) | Miners | Per transaction |

Fees are deducted from the pool before payout computation. The protocol fee funds ongoing development and infrastructure. The oracle fee compensates the resolution service.

## 7. Risk Gates

Autonomous agents executing bets MUST implement the following five risk gates. Gate decisions are logged locally and MAY be attested to the Merkle tree for auditability.

### 7.1 Kelly Sizing Gate

Computes the Kelly fraction for the proposed bet:

```
kelly_fraction = (p * b - q) / b
```

Where:
- `p` = agent's estimated probability of the outcome
- `q` = 1 - p
- `b` = net odds offered by the market (payout ratio - 1)

The agent MUST NOT bet more than `kelly_fraction * bankroll`. Implementations SHOULD use fractional Kelly (0.25x to 0.5x) to reduce variance. If `kelly_fraction <= 0`, the bet is rejected (negative expected value).

### 7.2 Liquidity Gate

The market MUST have sufficient depth before a bet is placed:

- Minimum total pool: 1 ZEC (100,000,000 zatoshis)
- Maximum bet as fraction of total pool: 10%
- If the agent's bet would exceed 10% of the current pool, the bet is rejected or sized down

This prevents outsized influence on parimutuel odds and reduces adverse selection.

### 7.3 Concentration Gate

The agent MUST NOT concentrate more than 20% of its bankroll in any single market category. Categories are operator-defined (e.g., "crypto prices", "geopolitical", "sports", "tech").

If a proposed bet would breach the concentration limit, it is rejected.

### 7.4 Drawdown Circuit Breaker

If the agent's cumulative P&L drops below -15% of its starting bankroll within any rolling 7-day window, all bet placement is halted. The circuit breaker remains active until:

- The operator manually resets it, OR
- The 7-day window rolls past the drawdown period and P&L recovers above -10%

Circuit breaker activation is logged and MAY be attested as a BET_SETTLE event with `payout_zat = 0` and a special marker in the evidence hash.

### 7.5 Audit Trail Gate

Every gate evaluation (pass or fail) MUST be logged with:

- Timestamp
- Market ID
- Gate name
- Input parameters
- Decision (pass/fail)
- Resulting bet size (if pass)

Logs are stored in the ShieldedVault's persistent memory (property 4: remembering). Periodic digests of gate decisions MAY be attested to the Merkle tree as CALIBRATION_REPORT events to demonstrate disciplined execution.

## 8. Privacy Properties

### 8.1 What is Hidden

| Property | Hidden from chain observers | Hidden from oracle | Hidden from other bettors |
|----------|----------------------------|--------------------|-----------------------------|
| Bet amount | Yes (shielded tx) | Yes (until settlement claim) | Yes |
| Bet side (YES/NO) | Yes (commitment scheme) | Yes (until settlement claim) | Yes |
| Bettor identity | Yes (shielded sender) | Yes (shielded address only) | Yes |
| Portfolio composition | Yes | Yes | Yes |
| Cumulative P&L | Yes | Yes | Yes |
| Number of bets placed | Yes (each tx is indistinguishable) | Partial (sees claim count at settlement) | Yes |

### 8.2 What is Public

| Property | Visibility | Mechanism |
|----------|------------|-----------|
| Market existence | Public | MARKET_CREATE attestation |
| Market question and criteria | Public | Off-chain descriptor + question_hash |
| Resolution outcome | Public | MARKET_RESOLVE attestation |
| Resolution evidence | Public | Off-chain evidence + evidence_hash |
| Total pool size | Public (optional) | Operator may publish aggregate stats |
| Oracle calibration score | Public | CALIBRATION_REPORT attestation |
| Settlement occurred | Public (batch) | BET_SETTLE attestation (aggregated) |

### 8.3 Commitment Scheme

The commitment scheme prevents bet front-running and side revelation:

1. **Commit phase (bet placement).** The bettor computes `commitment_hash = BLAKE2b-256(bettor_secret || market_id || side_byte || amount_zat_be)` and includes only the commitment hash in the BET_PLACE payload. The `bettor_secret` is a 32-byte random value known only to the bettor.

2. **Reveal phase (settlement).** The bettor reveals `bettor_secret` to the settlement system, which recomputes the commitment hash and verifies it matches. Only at this point does the settlement system learn the bet side and amount.

3. **Binding.** The commitment is binding: the bettor cannot change their side or amount after placement because doing so would change the commitment hash. The commitment is hiding: without the `bettor_secret`, the side and amount cannot be recovered from the commitment hash.

### 8.4 Aggregate Statistics

The protocol operator MAY publish aggregate market statistics without compromising individual privacy:

- Total pool size per market
- Number of resolved markets
- Total volume across all markets
- Oracle calibration scores

These aggregates are computed from settlement data and do not reveal individual positions.

## 9. Integration Points

### 9.1 ShieldedVault

The bettor's ShieldedVault provides all five custody properties for prediction market operations:

1. **Non-drainable.** Bet funds are held under threshold signing. No single compromise drains the bankroll.
2. **Policy-bound.** Risk gates (Section 7) are enforced by the vault policy engine, not by the betting agent's own code.
3. **Attested.** Every bet placement and settlement produces a ZAP1 Merkle leaf.
4. **Remembering.** Position tracking, gate logs, and P&L history persist across agent sessions.
5. **Killable.** The operator can halt all betting and secure remaining funds in a single action.

### 9.2 ZAP1

All five prediction market event types (0x10-0x14) are ZAP1-native. They use the same wire format, Merkle tree structure, and anchoring mechanism as the base ZAP1 profile. Prediction market leaves coexist with base profile leaves in the same tree or in a dedicated subtree (operator choice).

Verification uses the same flow as base ZAP1:
1. Reconstruct leaf hash from known fields
2. Walk Merkle proof with `FrontierPM_MRK` personalization
3. Confirm root matches an anchored `0x09` MERKLE_ROOT on Zcash mainnet

### 9.3 FROST Threshold Signing

The oracle operates under FROST 2-of-3 threshold signing (per ZAP1 FROST_DESIGN.md):

- Market creation requires 2-of-3 oracle signers
- Market resolution requires 2-of-3 oracle signers
- No single oracle member can create or resolve markets unilaterally
- The FROST group key is the oracle's public identity
- Settlement transactions from escrow also use threshold signing

This prevents single-point oracle compromise and enables oracle committee governance.

### 9.4 Zodl Receipt Rendering

Zodl-compatible wallets render prediction market memos as structured receipts:

- MARKET_CREATE: "New market: {question_truncated}, resolves by {date}"
- BET_PLACE: "Bet placed: market {id_short}, commitment {hash_short}"
- MARKET_RESOLVE: "Market resolved: {outcome}, evidence: {hash_short}"
- BET_SETTLE: "Settlement: {payout_amount} ZEC"
- CALIBRATION_REPORT: "Oracle calibration: Brier {score}, {n} markets"

Rendering requires the Zodl ZAP1 extension (contrib/zodl-integration-guide.md).

### 9.5 Billing Integration

Prediction market operations consume API quota from the Frontier Compute billing system at frontiercompute.cash:

| Operation | Billing tier | Cost |
|-----------|-------------|------|
| Market creation | Operator | Included in operator subscription |
| Bet placement | Bettor | 1 API call per bet |
| Resolution query | Verifier | Free (public attestation data) |
| Settlement claim | Bettor | 1 API call per claim |
| Calibration query | Verifier | Free |

Billing is metered via the existing x-402 payment header system. Bettors pay for API access; on-chain transaction fees are separate.

## 10. Market ID Construction

Market IDs are deterministic 16-byte identifiers:

```
market_id = BLAKE2b-128("FrontierPM_MID", question_hash || oracle_pubkey || creation_ts_be)
```

Where:
- `question_hash`: SHA-256 of the canonical market descriptor (32 bytes)
- `oracle_pubkey`: oracle group public key (32 bytes)
- `creation_ts_be`: market creation timestamp, big-endian u64

This ensures:
- Same question + same oracle + same timestamp = same market ID (deterministic)
- Different oracles can create markets on the same question without ID collision
- Market IDs are short enough for memo encoding (16 bytes = 32 hex chars)

## 11. Comparison

| Property | Kalshi | Polymarket | This Protocol |
|----------|--------|------------|---------------|
| Bet amounts | Visible to operator | Visible on-chain | Hidden from chain; visible to escrow at settlement |
| Bet sides | Visible to operator | Visible on-chain | Hidden until settlement claim (commitment scheme) |
| Portfolio | Visible to operator | Visible on-chain | Hidden (local vault only) |
| P&L | Visible to operator | Visible on-chain | Hidden from chain; escrow sees per-claim amounts |
| Resolution | Centralized (Kalshi) | UMA oracle | FROST 2-of-3 oracle committee |
| Resolution audit | Opaque | On-chain dispute | ZAP1 Merkle proof + evidence hash |
| Settlement | Fiat (USD) | USDC on Polygon | ZEC on Zcash Orchard |
| Jurisdiction | US-only (CFTC regulated) | Non-US (Polygon) | Global (no jurisdictional gate) |
| KYC | Required | Not required | Not required |
| Agent execution | API access | API access | Native (ShieldedVault + risk gates) |
| Oracle accountability | None (operator is oracle) | UMA token vote | Brier score attested on-chain |
| Custody model | Custodial (Kalshi holds funds) | Self-custody (MetaMask) | ShieldedVault (5-property agent custody) |
| Chain privacy | N/A (off-chain) | None (public EVM) | Full (Orchard shielded pool) |
| Memo standard | N/A | N/A | ZAP1 structured memos |

## 12. Security Considerations

### 12.1 Oracle Manipulation

An oracle committee with 2+ compromised members can resolve markets dishonestly. Mitigations:

- Brier score tracking makes persistent dishonesty detectable
- Evidence hash commitment makes resolution auditable after the fact
- Oracle reputation is a public, on-chain record
- Bettor agents SHOULD weight oracle Brier scores when selecting markets

### 12.2 Front-Running

The commitment scheme (Section 8.3) prevents observers from learning bet sides before resolution. However, the oracle learns bet sides at settlement claim time. Mitigations:

- Settlement is post-resolution; the oracle cannot change the outcome based on claim data
- Batch settlement reduces timing correlation
- Future work: zero-knowledge settlement proofs that verify claims without revealing sides to the oracle

### 12.3 Escrow Security

The market escrow address holds pooled funds between bet placement and settlement. This is the highest-value target:

- Escrow key MUST be a SEPARATE FROST 2-of-3 threshold group from the oracle committee. No key overlap between oracle and escrow quorums is permitted. This prevents colluding oracle signers from also authorizing escrow withdrawals.
- Escrow policy MUST restrict outflows to settlement transactions only
- ShieldedVault kill switch applies to escrow: operator can freeze funds

### 12.4 Memo Encryption

Orchard memo fields are encrypted to the recipient. Only the recipient (escrow address holder) can decrypt bet memos. Chain observers see encrypted blobs.

**Privacy boundary disclosure.** The escrow operator can decrypt bet memos and therefore learns bet sides and amounts at settlement time, when bettors submit claim transactions revealing their `bettor_secret`. This is a deliberate design trade-off: parimutuel payout computation requires knowing per-side pool totals, which requires the settlement system to learn individual bet outcomes.

The privacy model is therefore:
- **Hidden from chain observers:** bet amounts, sides, portfolio composition, P&L (shielded transactions)
- **Hidden from other bettors:** same (no public order book)
- **Visible to escrow operator at settlement:** bet side and amount per claiming bettor
- **Not visible to escrow operator before resolution:** bet sides (commitment scheme hides sides until claim)

Future work (Section 13) describes zero-knowledge settlement proofs that would remove the escrow operator from the trust boundary entirely.

### 12.5 Replay and Double-Claim

- Each BET_PLACE leaf hash is unique (includes bettor_secret-derived commitment)
- The settlement system MUST track claimed leaf hashes and reject duplicates
- Merkle tree is append-only; leaves cannot be modified after insertion

## 13. Future Work

- **Multi-outcome markets.** Extend `side_byte` to support N outcomes (e.g., ranked choice, scalar markets). Requires modified payout function.
- **Automated market making (AMM).** Logarithmic market scoring rule (LMSR) or constant-product AMM operating within the shielded pool.
- **Zero-knowledge settlement.** Bettor proves their claim is valid without revealing `bettor_secret` or side to anyone, using a ZK proof verified against the Merkle tree.
- **Cross-chain markets.** ZAP1 Crosslink integration enables markets on events from other chains, settled on Zcash.
- **ZIP 302 migration.** When structured memos ship, prediction market payloads move to a registered `partType` in the TVLV container.

## 14. Test Vectors

### 14.1 Market ID

```
question_hash   = SHA-256("Will BTC exceed $200,000 by 2026-12-31?")
                = 0x7a3f...  (32 bytes)
oracle_pubkey   = 0xab12...  (32 bytes)
creation_ts     = 1744300000 (2026-04-10T18:06:40Z)
creation_ts_be  = 0x00000000680893A0

market_id       = BLAKE2b-128("FrontierPM_MID", question_hash || oracle_pubkey || creation_ts_be)
                = 0x... (16 bytes, compute with reference implementation)
```

### 14.2 Bet Commitment

```
bettor_secret   = 0x01020304...  (32 random bytes)
market_id       = 0xa1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6  (16 bytes)
side_byte       = 0x01 (YES)
amount_zat      = 100000000 (1 ZEC)
amount_zat_be   = 0x0000000005F5E100

commitment_hash = BLAKE2b-256("FrontierPM_", bettor_secret || market_id || side_byte || amount_zat_be)
```

### 14.3 BET_PLACE Leaf

```
leaf = BLAKE2b-256("FrontierPM_", 0x11 || market_id || 0x01 || 0x0020 || commitment_hash || amount_zat_be)
```

Note: `0x0020` is the 2-byte big-endian length prefix for the 32-byte commitment hash.

## 15. Versioning

This specification follows the ZAP1 versioning and extension policy:

- Event types 0x10-0x14 are append-only once deployed. Existing types are never redefined.
- New prediction market event types are allocated in the 0x15-0x1F range.
- The `FrontierPM_` personalization is protocol-specific. Other prediction market deployments may use different personalization strings.
- Hash construction rules are frozen at v0.1.0 deployment. Changes require a new major version.

## Prior Art

- Kalshi Inc., CFTC-regulated event contracts, launched 2021. Centralized, transparent, US-only.
- Polymarket, decentralized prediction market on Polygon, launched 2020. UMA oracle, transparent on-chain.
- Augur v2, Ethereum-based prediction market, 2020. Automated AMM, transparent on-chain.
- Gnosis Conditional Tokens Framework, ERC-1155 conditional tokens, 2019. Composable but transparent.
- ZAP1 On-Chain Protocol v3.0.0, Frontier Compute, 2026. Attestation layer used by this specification.
- ShieldedVault Agent Custody Properties Specification v0.1.0, Frontier Compute, 2026. Custody model used by this specification.
- FROST Internet-Draft (draft-irtf-cfrg-frost), IRTF. Threshold signing scheme used for oracle operations.
- Zcash Orchard Protocol, NU5, 2022. Shielded pool providing transaction privacy.

## Copyright

This specification is licensed under CC-BY-4.0.
