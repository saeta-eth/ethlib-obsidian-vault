---
created: "2026-11-17"
last_reviewed: "2026-12-21"
status: reviewed
catalogue_family: I03
ethlib_commit: "4f5f4111d17b040fe562bc0f2c362ebf625ed78d"
builder_specs_commit: "fce64468a81a87892d7cb9b4858272bb3d010e50"
builder_specs_correction_commit: "08036029e90021eabe01729d79a0c94b946c354c"
builder_fee_recipient_comparison_commit: "fdd16ac22577b012460588fef7c9e3e5f816c320"
relay_specs_commit: "a4e0a50d9d46bfe881fd74cc7e0db366371f4eed"
tags:
  - ethlib
  - external-sources
  - builder-api
  - relay-api
---

# Builder/relay bids and payload-release boundaries

A signed bid states an offer under a key; it does not itself transfer the offered amount.
A proposer then commits to a blinded block before receiving its full execution payload.
This ordering creates a trust and availability boundary that signature verification alone cannot remove.

## Versions and reading scope

The recorded [Builder API][builder] and [Relay API][relay] snapshots provide the interface contracts.
Both OpenAPI files identify their version as `dev`.
The Builder API's Bellatrix Honest Validator document additionally labels itself work-in-progress.
Reading covered Bellatrix containers, registration/signing/bidding/release clauses, validator bid/fallback rules, selected endpoint YAML, and referenced registration/primitive/payload schemas.
It did not review complete later-fork actor rules or relay implementations.
The comparisons below read the Bellatrix pseudocode corrections, the subsequent fee-recipient change, and the linked Deneb relay payment rule.

The builder repository's Beacon API gitlink is `01e99a6530b22941f619bde525cbf8bb61991d42`; referenced schemas were read at that revision.
The relay repository independently pins Beacon API `339eea96b41c787dad47765fc781303fb40aa886` and builder-specs `01487014ea047d2ed570920fb2284470f0b5dd30`.
Selected relay schema dependencies were read at its own Beacon revision; its older builder gitlink was recorded, not substituted for the separately selected builder source.

The worked flow uses Bellatrix's external-builder interface.
At the selected builder commit, the registration and header endpoints are deprecated from Gloas, and the blinded-block endpoint is marked deprecated with replacement text.
These source labels do not establish fork activation or a deployed relay's capabilities.
This note does not equate external relays with enshrined proposer-builder separation proposals such as EIP-7732 or EIP-7805.

## Three signatures have different objects

A [ValidatorRegistrationV1][builder-bellatrix] contains `fee_recipient`, preferred `gas_limit`, `timestamp`, and the validator's BLS `pubkey`.
Its wrapping signature is by that validator.
It supplies building preferences, not a bid or permission to sign a beacon block.
The registration endpoint says a valid registration must be integrated into builder state; invalid registration receives 400.

A Bellatrix `BuilderBid` instead contains an execution payload header, `value: uint256`, and a builder public key.
Its [schema][bid-schema] describes `value` as the payment in wei to the fee recipient.
The signature binds this bid object, including its stated value; checking that signature does not execute the payment transaction or establish the signer's operational trustworthiness.
The [builder signing section][builder-signing] says registrations and bids should use `compute_signing_root(message, domain)` with:

```text
domain = compute_domain(DOMAIN_APPLICATION_BUILDER,
                        fork_version=None, genesis_validators_root=None)
DOMAIN_APPLICATION_BUILDER = 0x00000001
```

That four-byte constant is a domain type, not the entire signing domain.
Do not sign the JSON text or substitute the raw concatenated serialization below for the specified signing root.
The [BLS note](BLS-ciphersuites-and-verification-preconditions.md) separates a valid signature equation from key and application preconditions.

A `SignedBlindedBeaconBlock` carries the proposer's signature under the beacon-proposal domain for its state and epoch, not the builder application domain.
Its body holds the selected payload header in place of the transactions-bearing payload.
The builder must check consensus validity and the expected proposer's signature before revealing the payload. [Blinded block processing][release]

## From builder submission to payload release

The Relay API separately lets a builder submit a full payload and a signed `BidTrace` through `POST /relay/v1/builder/blocks`.
The trace names the slot, parent/block hashes, builder/proposer keys, proposer fee recipient, gas limit/used, and value.
This is not the same object as a `BuilderBid`.
The [submission endpoint][submit] says the relay will simulate the block and verify proposer payment in a builder-to-proposer payment transaction at the block's end.
It describes the builder signature as covering the SSZ-encoded `message` and publishes that message without the transactions for accountability.
These selected relay clauses do not supply a complete independent signing-domain recipe; this note does not silently import the BuilderBid recipe for BidTrace.

For the proposer-facing path, the relay follows the Builder API, according to its README.
The Bellatrix flow is:

| Step | Object and conditional obligation |
| --- | --- |
| Register | P sends its signed preferences through `POST /eth/v1/builder/validators`. |
| Request | P requests `/eth/v1/builder/header/{slot}/{parent_hash}/{pubkey}` for its slot, execution parent and validator key. |
| Offer | A 200 response carries a versioned signed bid; inability to produce a valid header requires 204, while an invalid request requires 400. |
| Commit | P selects at most one bid for that slot and submits the resulting signed blinded block through `POST /eth/v1/builder/blinded_blocks`. |
| Reveal | On a valid signed blinded block, the builder reveals the payload; v1 success returns that payload. |

The [validator document][validator] requires local building if an external bid is not timely.
It says the local task should begin in parallel, and the other process should be cancelled once either proposal signature is produced.
Once P publishes the signed blinded block, it MUST NOT use the local build process as a fallback even if the external path fails.
This boundary prevents a timeout after commitment from being treated like a timeout before signing.
The returned payload still needs its corresponding header and other applicable validity checks; an HTTP success is not a consensus proof.
The v2 endpoint has a different contract: success is 202 and the builder MUST publish the unblinded block, rather than returning the v1 payload response. [v2 endpoint][v2]

## A complete constructed registration and value example

Choose a 20-byte fee recipient `11` repeated 20 times, gas limit 30,000,000, timestamp 1,700,000,000, and a 48-byte public-key field `22` repeated 48 times.
These synthetic bytes are not asserted to encode a valid BLS key or registration.
The four fixed-size SSZ fields occupy `20+8+8+48 = 84` bytes, with integers little-endian and no offsets:

```text
1111111111111111111111111111111111111111
80c3c90100000000
00f1536500000000
2222222222222222222222222222222222222222222222222222222222222222
22222222222222222222222222222222
```

Concatenate the five lines for the complete unsigned registration serialization.
It has no signature, slot, bid value, or payload; it is not a complete registration HTTP request.
The [SSZ note](SSZ-offsets-roots-and-branches.md) distinguishes serialization from the hash-tree root used for signing.

Independently suppose a builder offers `25000000000000000` wei, or 0.025 ETH, then submits a replacement worth `20000000000000000` wei, or 0.020 ETH.
The relay endpoint explicitly says a new submission by the same builder key overwrites its previous submission even when less profitable.
The stored amount in this conditional example is therefore 0.020 ETH; no source clause here makes the store retain the maximum, selects an auction winner, or establishes an actual transfer.

## Bellatrix pseudocode corrections and EthLib connections

The earlier Bellatrix `process_registration` uses an undefined `pubkey` and passes the unwrapped message to the registration signature verifier.
The corrected version reads the key from the registration message and verifies the signed wrapper. [Earlier registration][builder-registration-old], [corrected registration][builder-registration]

The earlier `get_bid` refers to an undefined `payload` when constructing the header.
The corrected version uses the `payload` parameter consistently. [Earlier bid construction][builder-construction-old], [corrected bid construction][builder-construction]

The earlier validator computes the signing root from an undefined `signed_registration` and calls the bid signature verifier without asserting its result.
The first correction computes the signing root from `signed_bid.message` and asserts that verification succeeds after the parent-hash and fee-recipient checks. [Earlier bid processing][validator-old] · [Bid signature correction][validator-bid]

The [later Bellatrix validator revision][validator-fee-recipient] retains the parent-hash and signature checks and removes the header's fee-recipient equality check.
It says a builder may set its own fee recipient in the header and pay the proposer through a transaction in the payload.
At the historical EthLib pin, [`processBid`][lean-bid] still checks the header against the registered fee recipient and returns `.wrongFeeRecipient` on a mismatch after the parent-hash check.

The linked [Deneb relay rule][relay-verify-value] requires the bid value to equal the payment delivered to the proposer after excluding withdrawals.
Its `verify_bid_value` uses the balance increase of the proposer's registered fee recipient in the simulated payload and subtracts any withdrawals to that address, converting Gwei to wei.
A relay must withhold a submission that fails this check from proposers requesting bids.
For example, a balance increase of 1,000,000,020 wei that includes a 1 Gwei withdrawal to that address leaves 20 wei for comparison with the bid value.

At the recorded EthLib commit, [`processRegistration`][lean-registration] and [`processBid`][lean-bid] implement ordered checks, including refusal when signature verification returns false.
[`builderDomain`][lean-domain] uses the configured genesis fork version and a zero genesis-validators root; that is not a claim that every network's genesis version is zero.
[`unblind`][lean-unblind] checks equality between the revealed payload's header and the blinded header.
[`SubmissionStore.submit`][lean-store] models replacement for the same builder in its selected slot.
At the later EthLib revision, `SubmissionStore.submit` first checks the slot.
It replaces the entry only if the supplied signature check accepts the BidTrace signing root under the trace's builder key.
EthLib uses the Builder API application domain for registrations and bids. The pinned relay endpoint describes the signed message and replacement policy but leaves this admission check and domain choice unspecified. [Store update][lean-store-later] [Signing root][lean-store-signing] [Relay endpoint][submit]

In the replacement example, `SubmissionStore.submit_overwrites` gives the 0.020 ETH entry if the request is for the store's slot and the verifier returns `.ok true`.
When `verifyBuilderApiSignature` returns a result other than `.ok true`, `SubmissionStore.submit_of_not_signed` establishes that the store is unchanged.
In that case the original 0.025 ETH entry remains. These theorems concern storage under the supplied verifier. [Store theorems][lean-store-proofs]

Python 3.14.8 checked the 84-byte layout, integer fields, wei arithmetic, conditional replacement, and the Deneb payment example.
No BLS signing/verification, signing-root computation, valid payload, relay simulation, payment, auction, HTTP request, network, EthLib binding, Lean build or proof replay ran.

[builder]: https://github.com/ethereum/builder-specs/tree/fce64468a81a87892d7cb9b4858272bb3d010e50
[relay]: https://github.com/flashbots/relay-specs/tree/a4e0a50d9d46bfe881fd74cc7e0db366371f4eed
[builder-bellatrix]: https://github.com/ethereum/builder-specs/blob/fce64468a81a87892d7cb9b4858272bb3d010e50/specs/bellatrix/builder.md#containers
[builder-signing]: https://github.com/ethereum/builder-specs/blob/fce64468a81a87892d7cb9b4858272bb3d010e50/specs/bellatrix/builder.md#signing
[bid-schema]: https://github.com/ethereum/builder-specs/blob/fce64468a81a87892d7cb9b4858272bb3d010e50/types/bellatrix/bid.yaml
[release]: https://github.com/ethereum/builder-specs/blob/fce64468a81a87892d7cb9b4858272bb3d010e50/specs/bellatrix/builder.md#blinded-block-processing
[validator]: https://github.com/ethereum/builder-specs/blob/fce64468a81a87892d7cb9b4858272bb3d010e50/specs/bellatrix/validator.md#proposer-slashing
[submit]: https://github.com/flashbots/relay-specs/blob/a4e0a50d9d46bfe881fd74cc7e0db366371f4eed/apis/relay/builder/blocks.yaml
[v2]: https://github.com/ethereum/builder-specs/blob/fce64468a81a87892d7cb9b4858272bb3d010e50/apis/builder/blinded_blocks_v2.yaml
[builder-registration-old]: https://github.com/ethereum/builder-specs/blob/fce64468a81a87892d7cb9b4858272bb3d010e50/specs/bellatrix/builder.md#process_registration
[builder-registration]: https://github.com/ethereum/builder-specs/blob/08036029e90021eabe01729d79a0c94b946c354c/specs/bellatrix/builder.md#L212-L247
[builder-construction-old]: https://github.com/ethereum/builder-specs/blob/fce64468a81a87892d7cb9b4858272bb3d010e50/specs/bellatrix/builder.md#constructing-the-builderbid
[builder-construction]: https://github.com/ethereum/builder-specs/blob/08036029e90021eabe01729d79a0c94b946c354c/specs/bellatrix/builder.md#L311-L332
[validator-old]: https://github.com/ethereum/builder-specs/blob/fce64468a81a87892d7cb9b4858272bb3d010e50/specs/bellatrix/validator.md#bid-processing
[validator-bid]: https://github.com/ethereum/builder-specs/blob/08036029e90021eabe01729d79a0c94b946c354c/specs/bellatrix/validator.md#L141-L170
[validator-fee-recipient]: https://github.com/ethereum/builder-specs/blob/fdd16ac22577b012460588fef7c9e3e5f816c320/specs/bellatrix/validator.md#L141-L170
[relay-verify-value]: https://github.com/ethereum/builder-specs/blob/fdd16ac22577b012460588fef7c9e3e5f816c320/specs/deneb/builder.md#relaying
[lean-bid]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Consensus/BuilderApi/Bid.lean#L119-L129
[lean-domain]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Consensus/BuilderApi.lean#L147
[lean-unblind]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Consensus/BuilderApi.lean#L92
[lean-store]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Consensus/RelayApi.lean#L87
[lean-registration]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Consensus/BuilderApi/Registration.lean#L105
[lean-store-later]: https://github.com/ethereum/EthLib/blob/5d9d2054900c5336c880dbc9df4022ce3f8db722/EthLib/Consensus/RelayApi.lean#L83-L105
[lean-store-signing]: https://github.com/ethereum/EthLib/blob/5d9d2054900c5336c880dbc9df4022ce3f8db722/EthLib/Consensus/BuilderApi.lean#L137-L168
[lean-store-proofs]: https://github.com/ethereum/EthLib/blob/5d9d2054900c5336c880dbc9df4022ce3f8db722/EthLib/Consensus/Proofs/RelayApi.lean#L35-L57
