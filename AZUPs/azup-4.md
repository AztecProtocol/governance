# AZUP-4: Proof-of-Possession Gas Cap to 2M

## Preamble

| `azup` | `title` | `description` | `author` | `azips-included` | `discussions-to` | `created` |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | Proof-of-Possession Gas Cap to 2M | Raises the GSE proof-of-possession gas cap from 300,000 to 2,000,000 via a governance payload | Amin Sammara (@aminsammara) | [AZIP-37](https://github.com/AztecProtocol/governance/pull/85) | N/A | 2026-12-23 |

## Abstract

A one-action payload that implements AZIP-37. It raises the GSE's proof-of-possession gas cap from 300,000 to 2,000,000. No contract code changes.

## Motivation

The current cap leaves too little headroom over the cost of verifying expensive validator keys. See AZIP-37.

## Specification

### 1. Payload / Action Details

| Item | Value |
| --- | --- |
| **Payload Address** | `0x1e5cc5982337e6d7a63be07b23cbdd8be59f518e` |
| **Repository** | `AztecProtocol/aztec-packages` (to be published on `v6`; source verified on Etherscan meanwhile) |
| **Contract / Module** | `l1-contracts/src/periphery/RaisePopGasLimitPayload.sol`, deployed by `l1-contracts/script/deploy/DeployRaisePopGasLimitPayload.s.sol` |
| **Explorer** | [Verified on Etherscan](https://etherscan.io/address/0x1e5cc5982337e6d7a63be07b23cbdd8be59f518e#code) |

**Action 1**

| Item | Value |
| --- | --- |
| **Contract** | GSE (`0xa92ecFD0E70c9cd5E5cd76c50Af0F7Da93567a4f`) |
| **Function** | `setProofOfPossessionGasLimit(2000000)` |
| **Effect** | `proofOfPossessionGasLimit()` goes from 300,000 to 2,000,000. |

### 2. Sequencer Configuration (for signaling)

Sequencers signal by setting the payload address and restarting:

```
GOVERNANCE_PROPOSER_PAYLOAD_ADDRESS=0x1e5cc5982337e6d7a63be07b23cbdd8be59f518e
```

Quorum is 600 signals in a 1,000-slot round.

## Impact Evaluation

**Sequencers:** No software change. Validator keys have far more headroom at registration. Flush senders need up to 2M gas available per entry.

**Tokenholders, provers, app developers:** No impact.

## Security & Audits

- **Single parameter change.** The payload's constructor refuses any cap that does not raise the current one.
- **Testing:** unit tests against a real GSE, and a mainnet-fork simulation that proposes, votes on and executes the deployed payload and checks the new cap.
- **Audits:** none. The change is a single parameter on an existing setter.

## Copyright Waiver

Copyright and related rights waived via [CC0](/LICENSE).
