# ShieldedVault Specification

The Agent Custody Properties Specification. Five properties for AI agents that hold real capital.

## The one line

Agent custody is the infrastructure that guarantees an AI agent cannot steal, cannot lie, and cannot survive its owner.

## Properties

| # | property | requirement |
|---|----------|-------------|
| 1 | non-drainable | agent never holds the complete signing key |
| 2 | policy-bound | spending rules enforced externally, not by the agent |
| 3 | attested | every action produces a verifiable receipt |
| 4 | remembering | agent retains context across sessions |
| 5 | killable | operator can halt and secure funds in one action |

## Status

DRAFT (v0.1.0). Open for comment and implementation.

## Reference implementation

```bash
npx create-shieldedvault my-agent
```

## License

CC-BY-4.0. Build with us or build on us.
