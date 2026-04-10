# Agent Custody Properties Specification

**Version:** 0.1.0
**Status:** DRAFT
**Author:** Zk-nd3r (Frontier Compute)
**Date:** 2026-04-10
**License:** CC-BY-4.0

## Abstract

This specification defines five properties that an agent custody system MUST implement to be considered safe for autonomous financial operations. An AI agent that holds or manages real capital requires guarantees beyond key access. It requires non-drainable keys, enforceable policy, verifiable action trails, persistent memory, and an operator kill switch.

No finalized standard for agent custody exists as of this writing. Adjacent work includes the NIST NCCoE concept paper on AI agent identity and authorization (February 2026), the W3C AI Agent Protocol Community Group, the IETF Agent Identity Protocol draft (March 2026), ERC-8001 (agent coordination), and EIP-7851 (key shutdown). None of these define the full custody property set for agents managing financial assets.

## Terminology

- **Agent**: software that executes actions on behalf of a principal, including signing transactions, making payments, and modifying on-chain state.
- **Operator**: the human or organization that deploys, configures, and supervises the agent.
- **Custody system**: the infrastructure layer that mediates between the agent and the assets it manages.

## Properties

### 1. Non-drainable

The agent MUST NOT hold the complete signing key for any asset it manages.

Signing authority MUST be split between the agent and at least one independent party (MPC quorum, threshold scheme, hardware co-signer, or on-chain multisig). A single compromise of the agent's runtime MUST NOT be sufficient to drain the managed assets.

Implementations MAY use 2-of-2 MPC, t-of-n threshold signatures (FROST, ROAST), smart contract multisig, or hardware security module co-signing.

### 2. Policy-bound

Spending rules MUST be enforced by infrastructure the agent cannot modify.

Policy enforcement MUST NOT rely on the agent's own code checking its own constraints. The enforcement layer MUST be external to the agent runtime. Policies MAY include per-transaction amount limits, approved destination addresses, time-based spending windows, and asset-type restrictions.

Implementations MAY use on-chain smart contracts (Sui Move, EVM), threshold signature policies, or dedicated policy engines with tamper-evident logging.

### 3. Attested

Every state-changing action MUST produce a verifiable receipt.

The receipt MUST be independently verifiable without trusting the agent or the custody system. Receipts SHOULD be committed to a Merkle tree and periodically anchored to a blockchain for tamper-evidence. The attestation MUST include: action type, timestamp, agent identifier, and a commitment to the action parameters.

Implementations MAY use Merkle trees with BLAKE2b or SHA-256, on-chain anchoring, or verifiable credential issuance.

### 4. Remembering

The agent MUST retain operational context across sessions.

Session continuity MUST NOT depend on the agent's process memory alone. The custody system MUST provide a persistent store that the agent can query for prior actions, decisions, and environmental state. This enables audit, replay, and incident investigation.

Implementations MAY use knowledge graphs, vector databases, append-only logs, or any persistent store with structured retrieval.

### 5. Killable

The operator MUST be able to halt the agent and secure all managed funds in a single action.

The kill action MUST: (a) revoke the agent's signing authority, (b) prevent new transactions, (c) produce an attestation receipt documenting the kill event, and (d) preserve all audit data. The kill MUST NOT require the agent's cooperation. The kill MUST be executable even if the agent's runtime is compromised or unresponsive.

Implementations MAY use key rotation (FROST re-sharing), API key revocation, on-chain freeze, or hardware co-signer disconnect.

## Conformance

An implementation is **ShieldedVault-conformant** if it satisfies all five properties.

An implementation that satisfies fewer than five properties MUST declare partial conformance and list which properties are missing. For example: "ShieldedVault-conformant (4/5, killable pending)."

## Security considerations

- Property 1 (non-drainable) does not protect against a compromised co-signer. The custody system SHOULD use independent infrastructure for each signing party.
- Property 3 (attested) does not guarantee the agent acted correctly, only that actions are recorded. Attestation is an audit tool, not a prevention mechanism.
- Property 5 (killable) creates a single point of control for the operator. Implementations SHOULD consider multi-operator kill authorization for high-value deployments.

## Prior art

- NIST NCCoE, "Accelerating the Adoption of Software and AI Agent Identity and Authorization," concept paper, February 2026.
- W3C AI Agent Protocol Community Group, launched May 2025.
- IETF, "Agent Identity Protocol (AIP)," Internet-Draft, March 2026.
- ERC-8001, "Agent Coordination Protocol," Ethereum Improvement Proposals.
- EIP-7851, "Delegated Account Key Shutdown," Ethereum Improvement Proposals.
- MIT/Stanford, "Authenticated Delegation and Authorized AI Agents," January 2025.

## Reference implementation

`create-shieldedvault` (npm): scaffolds a 5-property agent custody environment with 30 MCP tools, metered API, and IDE integration.

```bash
npx create-shieldedvault my-agent
```

Packages: `@frontiercompute/zcash-mcp`, `@frontiercompute/zcash-402`, `@frontiercompute/openclaw-zap1`, `@frontiercompute/zcash-ika`.

## Copyright

This specification is licensed under CC-BY-4.0.
