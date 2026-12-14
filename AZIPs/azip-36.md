# AZIP-36: Coinbase Router for Sequencer Rewards

## Preamble

| `azip` | `title` | `description` | `author` | `discussions-to` | `status` | `category` | `created` |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 36 | Coinbase Router for Sequencer Rewards | A Governance-owned contract gives each sequencer a fixed coinbase and splits its rewards at the provider's current rate. | Amin Sammara (@aminsammara, amin@aztec-labs.com) | N/A | Draft | Standard | 2026-12-15 |

## Abstract

This AZIP defines the coinbase router, a contract owned by Governance. Each sequencer gets its own coinbase address. The address is computed from the router and the attester, so it exists before the sequencer stakes. Anyone can trigger a payout. The router claims the sequencer's rewards, pays the provider's commission to the provider's payout address, and pays the rest to the stake owner. It applies the provider's current rate, with notice before any increase. One event records each payout. The router needs no protocol change. The StakingRegistry and existing Splits keep working.

## Impacted Stakeholders

**Staking providers.** Providers no longer set a coinbase for each delegation or run payout scripts. They register new keys with one signature per key. They change their rate on the router, and increases wait for a notice period.

**Delegators.** Delegators are paid by the contract, at the provider's current rate, in the same call that claims. They can check every payout onchain. They can change the wallet that receives their rewards.

**Solo sequencers.** Solo sequencers can opt in and receive 100% of their rewards through the router.

**Wallets and staking interfaces.** The staking dashboard registers solo sequencers next to their deposit. It reads payouts from both Splits and the router while providers migrate.

**Governance.** Governance owns the router. It can change the notice period and upgrade the contract.

## Motivation

Delegated stakes pay rewards through a Splits-V2 contract created at staking time. The Split fixes the provider's rate on that day. Most providers have since raised their rate, so many stopped using the Split.

In a 7-day window of mainnet data from late November 2026, about half of delegated proposals did not pay the delegation's Split. 14 of 47 providers never used it. These providers set their own address as the coinbase, claim the rewards, and pay delegators by hand.

This has three costs:

1. Providers run their own tooling. They watch StakingRegistry events, set a coinbase per attester, and send batched transfers.
2. Delegators cannot verify what they were owed. A payout is a plain token transfer with no link to the proposals that earned it.
3. The staking dashboard cannot show rewards received for about half of delegated stake.

A Split that read the current rate would fix the first problem. Splits are immutable, so that needs a new contract. This AZIP specifies one.

## Specification

The key words "MUST", "MUST NOT", "SHOULD" and "MAY" are to be interpreted as described in RFC 2119 and RFC 8174.

### Coinbase address

The router MUST give each attester one coinbase address. The address MUST be the CREATE2 address of an EIP-1167 clone. The router is the deployer, the attester address is the salt, and the clone implementation is fixed.

`coinbaseOf(attester)` MUST return this address. It MUST be the same on every rollup version. The router MUST deploy the clone the first time it pays out from it. Only the router MUST be able to move tokens out of a clone.

The clone implementation MUST NOT change after deployment, because it is an input to every coinbase address.

### Registration

An attester MUST be registered before its rewards are paid out. Its entry holds a provider ID and a recipient.

Provider ID 0 means "no provider". The StakingRegistry has no provider 0. Rewards for such an attester go 100% to its recipient.

`registerKeys(providerId, attesters, signatures)` MUST register each attester under `providerId`. For each attester:

- The signature MUST be a personal-message signature (EIP-191) by the attester key over `registrationMessage(providerId)`.
- `registrationMessage(providerId)` MUST be `keccak256(abi.encode("aztec-coinbase-router:register", chainid, router, providerId))`.
- If `providerId` is not 0, the provider MUST have an admin.
- An attester already registered with another provider ID, or with 0, MUST be refused.
- Registering again with the same provider ID MUST change nothing.

Anyone MAY submit `registerKeys`. The signature is the authorization. Registration works before or after the stake.

Registration MUST NOT set the recipient. The first payout MUST store the stake owner as the recipient. The stake owner is the attester's withdrawer in the GSE. If the withdrawer is a Token Vault staker, the stake owner is the vault's beneficiary.

The stake owner MAY change the recipient with `setRecipient(attester, recipient)`.

### Seeding

Before handing the router to Governance, the deployer MUST seed:

- every active delegation, with its provider and its Split's delegator recipient;
- every key waiting in a provider's StakingRegistry queue, with its provider and no recipient;
- each provider's rate, payout address and admin, copied from the StakingRegistry.

The seed list MUST leave out two kinds of key. One is a key whose attester or BLS key is in more than one provider's queue. The other is a queued key that is already staked. `finalizeSeed()` MUST end seeding for good.

### Payout

`claimAndDistribute(attesters, rollups)` MUST be callable by anyone. For each registered attester, it MUST:

1. Call `claimSequencerRewards(coinbase)` on each given rollup. A rollup whose call reverts MUST be skipped.
2. Leave 1 wei in the coinbase, so its balance slot stays non-zero.
3. Pay `amount × rate / 10,000` to the provider's payout address, and the rest to the recipient.
4. Emit `RewardDistributed(attester, providerId, rate, providerRecipient, providerAmount, recipient, delegatorAmount)`.

Unregistered attesters, and attesters not yet in the GSE, MUST be skipped. Their rewards stay at the coinbase.

### Provider settings

The router MUST keep each provider's rate, payout address and admin. A provider with nothing set on the router MUST fall back to its StakingRegistry values.

- `requestTakeRate(providerId, rate)`, from the provider admin, MUST apply a decrease at once.
- An increase MUST take effect once `requestedAt + noticePeriod` has passed. The router MUST compute this when it reads the rate, with the notice period in force at that moment.
- `setPayoutAddress(providerId, payout)`, from the provider admin, MUST apply at once.
- The admin MUST move in two steps: `transferProviderAdmin`, then `acceptProviderAdmin` from the new admin.

### Governance

The router MUST be a UUPS proxy owned by Governance. Governance MAY call:

- `setNoticePeriod(period)`, at most 90 days. The launch value SHOULD be 30 days. Pending increases MUST follow the new value at once.
- An upgrade of the implementation.

An upgrade MUST keep the storage layout and the clone implementation.

## General Implementation

Operators get the coinbase and the signatures from the Aztec CLI. `aztec validator-keys new --staker-output --coinbase-router <address>` writes each attester's `coinbaseOf(attester)` into its keystore. It also adds the attester key's registration signature to the staker output file. Providers add `--provider-id <id>`.

- **Solo sequencers** upload the staker output file to the staking dashboard as today. The dashboard submits `registerKeys(0, …)` next to the deposit.
- **Providers** run `addKeysToProvider` from the file as today. They then submit `registerKeys(providerId, …)` from the same file, from any funded account.

A keeper, usually the provider, calls `claimAndDistribute` on a schedule.

## Rationale

**A computed coinbase.** The address depends only on the router and the attester. Nodes and tools can compute it offline. Rewards can accrue there before the clone exists. No one needs to track delegations to set it.

**Live rates with notice.** Providers can change their rate without migrating delegations. Delegators get 30 days to react to an increase. Governance can shorten the notice, for example if gas spikes and every provider needs to raise its rate.

**A signature, not a queue check.** Anyone can copy a public key into their own StakingRegistry queue. A queue check would not stop that. A signature by the attester key does. It also lets a provider register a key after it is staked.

**The stake owner is always paid.** Registration never names a recipient. A key holder therefore cannot redirect a delegator's rewards. A provider that registers a delegated key under provider 0 only gives up its own commission. A delegator holds no attester key, so it cannot opt out of the commission. This lets a solo sequencer register in the same flow as its deposit, before the stake reaches the GSE.

**Seeding.** Seeding is a one-time, trusted step by the deployer, checked offchain. It covers existing delegations and queued keys, so providers only register keys uploaded after deployment.

**Upgradeable, owned by Governance.** An upgrade path lets Governance fix a bug and free rewards that would otherwise be stuck. The cost is that the router is as trusted as Governance. The fixed clone implementation means no upgrade can move a coinbase.

**Cost.** On a mainnet fork, a weekly payout for all 2,228 active delegated sequencers used about 70M gas, or about \$20 at 0.2 gwei. Splits used about 4× more for the same payout. Deployment with seeding used about 165M gas, or about \$47 at 0.2 gwei.

**Not considered here.** A hard fork could require `coinbase == coinbaseOf(proposer)`. That check costs about 333 gas per proposal. It is a Core change and out of scope.

## Backwards Compatibility

This AZIP makes no protocol change. The rollup, the GSE, the StakingRegistry and existing Splits are unchanged.

Using the router is opt-in. A sequencer uses it by proposing with its router coinbase. Keys generated without `--coinbase-router` keep their current coinbase. Their Splits and payout scripts keep working. The staking dashboard reads both sources while providers migrate.

The router keeps its own copy of each provider's rate, payout address and admin. A change made only in the StakingRegistry does not reach router payouts. During the transition, providers change their rate in both places.

## Test Cases

These cases were run against a mainnet fork with the real AZTEC token, rollup, GSE and StakingRegistry.

- A key copied into another provider's queue cannot be registered, with a replayed signature or a signature by another key.
- A key already registered cannot be registered under another provider, even with a valid signature.
- A provider registers a key after it is staked through `StakingRegistry.stake`.
- A solo sequencer registers under provider 0 right after its deposit, before the stake reaches the GSE.
- A delegator cannot register its delegated key under provider 0.
- A provider that registers a delegated key under provider 0 pays the delegator 100%.
- Payouts split exactly at the provider's rate, and the first payout stores the stake owner as recipient.
- A stranger cannot change a recipient. The stake owner can.
- A rate increase waits for the notice period. A decrease applies at once. Lowering the notice period releases pending increases.
- Only Governance changes the notice period, and never above 90 days.
- A reverting rollup in the list does not block the others.
- Only the provider admin changes the payout address. The admin moves in two steps.
- An upgrade by Governance keeps every coinbase address.

## Reference Implementation

- Router: the contract will be published after its audit.
- CLI: <https://github.com/aztec-labs-eng/aztec-node/pull/853>
- Operator docs: <https://github.com/AztecProtocol/aztec-packages/pull/25932>

## Security Considerations

- **Governance trust.** Governance can upgrade the router and change any rule. It cannot move a coinbase, because the clone implementation is fixed.
- **Copied keys.** Registration needs the attester key's signature. A copied public key gets nobody anything.
- **Who gets paid.** Registration never names a recipient. Only the stake owner can change it. A key holder cannot redirect a delegator's rewards.
- **Rate changes.** Increases wait for the notice period. Lowering the notice period releases pending increases at once. Delegators see a change before it applies only if the notice period is long enough to act on.
- **Seeding.** The deployer seeds before handing over ownership. The seed list leaves out keys that appear in more than one queue and keys already staked. A wrong seed entry can only be fixed by an upgrade.
- **Late registration.** A key that no provider registers earns nothing until it is registered. Its rewards stay at the coinbase. They are not lost.
- **Re-delegation.** A stored recipient does not reset when an attester is staked again by a new owner. The new owner must call `setRecipient`. An automatic reset is not part of this AZIP.
- **Untrusted withdrawers.** The router reads the Token Vault beneficiary with gas-capped static calls and checks the return size. A withdrawer contract cannot block a payout batch.
- **Reentrancy.** Every state-changing entry point is guarded. Clones accept calls from the router only.
- **Audit.** The contract has not been audited. It MUST be audited before deployment.

## Copyright Waiver

Copyright and related rights waived via [CC0](/LICENSE).
