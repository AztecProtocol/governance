# Aztec Improvement Proposal: Raise the GSE Proof-of-Possession Gas Cap to 2M

## Preamble

| `azip` | `title` | `description` | `author` | `discussions-to` | `status` | `category` | `created` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 37 | Raise the GSE Proof-of-Possession Gas Cap to 2M | Raises the GSE proof-of-possession gas cap from 300,000 to 2,000,000 so no realistic key exceeds it. | Amin Sammara (@aminsammara) | N/A | Draft | Core | 2026-12-23 |

## Abstract

[AZIP-33](./azip-33.md) raised the GSE's proof-of-possession gas cap to 300,000. This AZIP raises it to 2,000,000 with one governance action, `GSE.setProofOfPossessionGasLimit(2_000_000)`. No contract code changes.

## Impacted Stakeholders

**Sequencers.** New validator keys get far more headroom at registration. Accounts that flush the entry queue need more gas available per entry. An honest flush costs the same as before.

## Motivation

The cost of verifying a key varies, because `hashToPoint` is a rejection-sampling loop with no fixed bound. AZIP-33 sized the cap for the average honestly generated key. Keys that cost more than that still exist, and a key search can find them. Some of them exceed 300,000 today, and future precompile repricings would push more over the cap. 2,000,000 is well above the most expensive key any realistic search finds today, and above that key's cost under a further repricing, so the cap does not need revisiting at each fork.

## Specification

1. Governance MUST execute `GSE.setProofOfPossessionGasLimit(2_000_000)` on the mainnet GSE (`0xa92ecFD0E70c9cd5E5cd76c50Af0F7Da93567a4f`).
2. The action MUST NOT lower the cap.
3. After execution, `GSE.proofOfPossessionGasLimit()` MUST return `2000000`.

## Rationale

**The cap is a ceiling, not a charge.** A verification uses only the gas it needs, about 139,000 for a typical key. Raising the cap does not change what valid or invalid keys cost. It only means a flush sender must have up to 2,000,000 gas available per entry. A full flush of 4 entries therefore needs up to 8M gas available, well under the 60M L1 block gas limit.

**Why AZIP-33 stopped at 300,000.** AZIP-33 weighed the cap against the worst-case gas of a single failing entry. That trade-off still holds, but headroom is now worth more than the bound: a flush sender can supply the extra gas, while a key over the cap needs a governance proposal to fix.

## Backwards Compatibility

Fully compatible. Every key that verifies today verifies at the same cost. The change applies to every rollup instance that uses the shared GSE.

## Security Considerations

- **No change to verification.** A higher cap cannot make an invalid proof verify.
- **Gas available for a flush.** Flush senders must supply more gas. At the entry queue's flush size of 4 this is at most 8M, which fits in an L1 block.
- **Repricing.** The cap SHOULD still be re-checked when a fork reprices modexp, the BN254 precompiles or memory.

## Copyright Waiver

Copyright and related rights waived via [CC0](/LICENSE).
