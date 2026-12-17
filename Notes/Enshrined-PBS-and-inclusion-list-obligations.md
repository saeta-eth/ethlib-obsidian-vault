---
created: "2026-11-17"
last_reviewed: "2026-12-16"
status: reviewed
catalogue_family: N07
ethlib_commit: "4f5f4111d17b040fe562bc0f2c362ebf625ed78d"
eips_commit: "8194528a2ee9a4893a398a5871c470ab0ac3b09a"
eip_7805_comparison_commit: "b10b1fb797ca0432cd9892cb9b2f0ede8301bec0"
eip_7805_payload_size_commit: "32f754e11941d58dc8768e84c05d4ba19a22b4c8"
tags:
  - ethlib
  - external-sources
  - consensus
  - proposer-builder-separation
  - inclusion-lists
---

# Enshrined PBS and inclusion-list obligations

A payload commitment, a timely reveal, execution validity and a proposer payment establish different facts.
An inclusion list adds another obligation, evaluated against a validator's collected lists and the specified point in payload processing.
This note traces selected proposal rules without treating them as an activated, fully composed protocol.

## Sources and scope

At the pinned EIPs snapshot, [EIP-7732][7732] is Last Call with deadline 2026-11-01 and declares dependency EIP-7685; [EIP-7805][7805] is Draft with no `requires` header.
An elapsed deadline does not change the recorded status, and absence of that header does not remove textual dependencies.
Reading covered EIP-7732's abstract, selected containers/constants, transition/fork-choice/P2P/actor summaries, payment/validation rationale and security qualifications, and the complete original EIP-7805 text.
The first comparison reads the EIP-7805 actor, execution, Engine API, container and fork-choice sections at commit `b10b1fb7…`.
The later comparison reads the additional execution-layer and Engine API changes and the payload-size analysis at `32f754e1…`.
Linked consensus-specs changes were not read for this note; the proposal summaries do not establish every inherited check or exact wire schema.

The Hegotá meta EIP moved EIP-7805 from Scheduled for Inclusion to Declined for Inclusion.
EIP-7805 remains Draft at the newer EIPs revision. [Earlier Hegotá list][8081-scheduled] · [Revised Hegotá list][8081-declined] · [FOCIL status][7805-status]

EthLib then removed its Hegotá FOCIL code on both layers, including `InclusionListStore`, the bid's `inclusion_list_bits` field, and the proposal's three Engine API methods.
The EthLib inclusion-list definitions cited below describe the historical snapshot. [EthLib removal][lean-focil-removed] · [Current bid container][lean-bid-current]

The [external Builder/Relay API note](Builder-relay-bids-and-payload-release-boundaries.md) concerns a separate interface and trust model.
Here the proposed builder has a beacon-state registry and balance, with consensus-layer pending payments and withdrawals.
That distinction prevents importing the external relay's signature object, wei-valued bid or payment-simulation contract into an enshrined bid.

## Commitment, reveal and attestation have different actors

EIP-7732 replaces the full payload in the beacon block with a `SignedExecutionPayloadBid`.
Its bid names execution and beacon parents, the committed execution block hash, request root, slot, builder, fee recipient, gas limit and amounts in Gwei.
The beacon-block step checks an active builder and sufficient balance before recording a pending payment.
An `ExecutionPayloadEnvelope` later supplies the payload and execution requests, tied to the selected builder and beacon block.

The Payload Timeliness Committee (PTC) reports whether the payload was timely and blob data was available in its members' views.
PTC members perform basic commitment/signature checks; they are not required to execute the payload before voting.
The fork-choice summary separately requires local payload verification before preferring a full-payload node.
An honest builder may withhold under the stated allowance when the including beacon block was both late and not the head in that builder's view.
That condition does not make arbitrary withholding harmless; the security section separately discusses economically motivated withholding and collusion risks.

Envelope verification does not itself modify the beacon state in this proposal.
If a child builds on the committed parent payload, child-block processing checks the parent's request root and applies its consensus effects, including payment settlement and requests.
If it does not build on that payload, the child's `parent_execution_requests` field must be empty.
The expected-withdrawal mechanism is separate: withdrawals are deducted when their beacon block is processed, and a corresponding execution payload MUST contain the committed expected list.
These stages cannot be collapsed into “the payload arrived, therefore payment and execution completed.”

## Conditional timing and payment arithmetic

Choose a hypothetical 12-second slot.
EIP-7732's 2500/5000/7500 basis-point deadlines become 3 seconds for attestations, 6 seconds for payload arrival and 9 seconds for PTC attestations.
For its PTC size 512, the fork-choice fragment uses strictly more than 256 votes for each of timely payload and available data.
Counts `(256,257)` or `(257,256)` fail that conjunction; `(257,257)` passes it.
Assume local verification and every other applicable condition; these counts alone select no global canonical head.
The alternative involving a proposer-boosted child is not exercised.

For a separate balance-reservation case, choose:

| Input | Gwei |
| --- | --- |
| Builder balance | 2000000000. |
| Assumed minimum deposit | 1000000000. |
| Prior pending payments and withdrawals | 100000000. |
| New bid value, with execution payment zero | 25000000. |

The required reservation is `1000000000 + 100000000 + 25000000 = 1125000000` Gwei, leaving headroom `875000000` Gwei.
The bid value is 0.025 ETH.
Assume builder activity, signatures, parents, preferences and all other bid conditions; this arithmetic only checks balance coverage.
A reservation or pending-payment record is not an execution-layer receipt.

The proposal permits settlement through parent-payload inclusion, or epoch processing of a sufficiently attested beacon block even if its payload was not included.
For an independently stipulated per-slot active balance of 100 ETH, six tenths is 60 ETH.
Same-slot weight 59 ETH misses that threshold; 60 ETH reaches it when the payment is in the designated processing window.
This measures attesting balance, not a count of PTC votes.
Pending payments of a slashed proposer are removed under the stated rule.
Withdrawal queuing, deduction and execution-layer credit must still be distinguished; no transfer was executed here.

## Earlier FOCIL draft and its local view

The earlier EIP-7805 draft describes its own timeline: validators freeze new-list storage at slot N's 9-second deadline, builders update payloads around 11 seconds, and attesters decide at slot N+1's 4-second deadline.
The builder timing is explicitly provisional pending tests/benchmarks.
Late lists can still be forwarded, and equivocation evidence continues to be recorded until the attestation deadline.
This is not automatically the 3-second attestation schedule calculated above.

Assume all gossip signature, membership, root, size and slot checks succeed for these constructed arrivals at one validator:

| Slot N time | Arrival | Effect in the described policy |
| --- | --- | --- |
| 8.0 seconds | First list from A. | Store for the frozen view. |
| 8.5 seconds | First list from B. | Store for the frozen view. |
| 9.5 seconds | First list from C. | Forward, without adding it to that frozen view. |
| 10 seconds | A different list from A. | Record equivocation; exclude A's lists. |

Only B's retained list constrains this validator in the resulting case.
This does not assert every validator received the same lists.
Gossip acceptance performs no execution-layer transaction validation, so a retained list need not contain executable transactions.

For one transaction T from B's list, use payload-end state S and `gas_left = 30000`.
Each row independently assumes all unrelated conditions succeed:

| T's condition | Result of the selected check |
| --- | --- |
| Already present in the payload. | Continue to the next transaction. |
| Missing, with gas limit 40000. | Continue: insufficient remaining gas. |
| Missing, gas limit 21000, nonce/balance check fails against S. | Continue: invalid at the payload's end. |
| Missing, gas limit 21000, nonce/balance check passes against S. | Return `INCLUSION_LIST_UNSATISFIED`. |

The last outcome makes the consensus layer withhold its attestation under the proposal; the text distinguishes it from execution-block invalidity.
It does not require forcing every listed transaction into every payload, executing T, or rechecking against its earlier mempool state.
Builder construction may need repeated updates to its post-state, which the payload-construction discussion treats separately from this terminal-state check.

## FOCIL draft b10b1fb7 and its payload outcome

The [revised EIP-7805][7805-revised] remains Draft and declares EIP-2718, EIP-7732 and EIP-8037 as dependencies.
Validators store valid late lists arriving between the 9-second view freeze and the end of slot N, marking them untimely.
The local inclusion check uses timely lists from members who did not equivocate for the same slot and dependent root.
In the earlier arrival example, C's list is now stored as untimely, and B's list still supplies the constraint when A's two lists share that slot and root. [Roles and participants][7805-roles] · [Fork choice][7805-fork-choice]

The builder's bid carries `inclusion_list_bits` for the valid lists it observed from members who did not equivocate.
The proposer uses those bits to select a bid that covers its local view. Attesters evaluate the revealed payload against their own timely lists.
At slot N+2, attesters choose the `EMPTY` branch of the previous slot's beacon block if its verified payload fails the inclusion check. The beacon block can still become canonical. [Roles and participants][7805-roles] · [Fork choice][7805-fork-choice]

The execution-layer check runs after the last payload transaction and before withdrawals and post-execution system calls.
It skips an already included transaction, a decoding failure or a type 3 transaction. For other candidates it applies pre-execution validity and checks both remaining gas capacities.
Every candidate uses the same state and capacities. The check executes none of them. [Execution Layer][7805-execution]

For example, suppose T is the only missing transaction, is not type 3, and passes decoding and pre-execution validation.
Choose `tx.gas = 21000` below the applicable execution gas cap. With 30000 execution gas and 20000 state gas available, T fails the capacity check and `inclusionListSatisfied` is true.
With 30000 execution gas and 21000 state gas available, T fits both capacities and `inclusionListSatisfied` is false. [Capacity checks][8037-transaction] · [Execution Layer][7805-execution]

The draft's `engine_newPayloadV6` response gives the inclusion flag when payload status is `VALID` and null for other statuses. This replaces the historical draft's separate `INCLUSION_LIST_UNSATISFIED` status. [Engine API Changes][7805-engine]

## FOCIL draft 32f754e1 checks remaining payload bytes

The [later draft][7805-later] stays Draft and adds EIP-7685, EIP-7928 and EIP-7934 to Requires.
The check skips a missing inclusion-list transaction that fails canonical EIP-2718 decoding.
The check skips type 3 transactions, transactions with nonempty `blob_versioned_hashes`, and EIP-8141 frame transactions.
`engine_getInclusionListV1` should omit those transaction classes. The `engine_newPayloadV6` inclusion flag keeps its earlier meaning. [Execution Layer][7805-later-el] · [Engine API Changes][7805-later-engine]

Gas and state checks use the state and counters just after the last transaction.
The size check uses the complete payload, including access-list and request bytes produced by withdrawals and post-execution system calls.
The draft's `payload_size(B)` adds each encoded transaction's byte length plus 4 framing bytes, the encoded block access list's length, and the lengths of execution requests whose encoded length exceeds one byte.
It checks `payload_size(B) + len(T) + 4 <= MAX_IL_PAYLOAD_SIZE` for a missing transaction T that passes the earlier checks.
The limit is `8,388,608 - 4,096 = 8,384,512` bytes, using EIP-7934's computed RLP block limit. Each candidate is checked against the same fixed inputs. [Execution Layer][7805-later-el] · [EIP-7934 block size cap][7934-limit]

Suppose T is the only missing transaction, passes the earlier checks, and `payload_size(B) = 8,384,408`.
At an encoded length of 100 bytes it fits exactly, so `inclusionListSatisfied` is false.
At 101 bytes it exceeds the limit by one, so the flag is true.
The example stipulates the byte lengths and the valid completed payload. It does not construct an encoded block or test the draft's gas-dependent rationale for bounding added bytes. [Payload Size][7805-later-size]

## Composition questions and selected EthLib context

The earlier EIP-7732 and EIP-7805 snapshots assign `0x0C000000` to PTC attestations and IL committee signing respectively.
The revised EIP-7805 uses `0x10000000` for IL committee signing and gives its list a `dependent_root` field.
The comparison covers the proposal text. The linked joint Heze transitions and networking rules remain outside its review scope. [Earlier FOCIL][7805] · [Revised FOCIL constants and containers][7805-containers]
EIP-7732 also distinguishes in-protocol value from trusted payment promises elsewhere, while gossip bids must carry no execution payment.
All worked bid amounts here use `execution_payment = 0`.

At the pinned EthLib commit, [`canBuilderCoverBid`][lean-builder] checks minimum balance and pending obligations, and [`releasedPayments`][lean-payments] filters by an inclusive weight threshold.
[`InclusionListStore.process`][lean-il] takes timeliness as an input and records differing lists as equivocation; counted entries can exclude untimely lists and equivocators.
Its keys use `dependentRoot`. The earlier EIP-7805 container uses `inclusion_list_committee_root`; the revised container uses `dependent_root`.
These are selected definition observations, without whole-module, proof-coverage or source-agreement claims.

Python checked the timing fractions, strict-majority boundaries, reservation and weight arithmetic, conditional arrivals, and the gas and byte-capacity examples.
No block, state transition, payload execution, valid transaction/signature, P2P network, payment, Merkle/BLS verification, EthLib binding, Lean build or proof replay ran.
A joint protocol interpretation requires a selected fork revision, reconciled timing/domains/schemas and explicit execution and network assumptions.

[7732]: https://github.com/ethereum/EIPs/blob/8194528a2ee9a4893a398a5871c470ab0ac3b09a/EIPS/eip-7732.md
[7805]: https://github.com/ethereum/EIPs/blob/8194528a2ee9a4893a398a5871c470ab0ac3b09a/EIPS/eip-7805.md
[7805-revised]: https://github.com/ethereum/EIPs/blob/b10b1fb797ca0432cd9892cb9b2f0ede8301bec0/EIPS/eip-7805.md
[7805-roles]: https://github.com/ethereum/EIPs/blob/b10b1fb797ca0432cd9892cb9b2f0ede8301bec0/EIPS/eip-7805.md#roles-and-participants
[7805-fork-choice]: https://github.com/ethereum/EIPs/blob/b10b1fb797ca0432cd9892cb9b2f0ede8301bec0/EIPS/eip-7805.md#fork-choice-changes
[7805-execution]: https://github.com/ethereum/EIPs/blob/b10b1fb797ca0432cd9892cb9b2f0ede8301bec0/EIPS/eip-7805.md#execution-layer
[7805-engine]: https://github.com/ethereum/EIPs/blob/b10b1fb797ca0432cd9892cb9b2f0ede8301bec0/EIPS/eip-7805.md#engine-api-changes
[7805-containers]: https://github.com/ethereum/EIPs/blob/b10b1fb797ca0432cd9892cb9b2f0ede8301bec0/EIPS/eip-7805.md#beacon-chain-changes
[8037-transaction]: https://github.com/ethereum/EIPs/blob/b10b1fb797ca0432cd9892cb9b2f0ede8301bec0/EIPS/eip-8037.md#transaction-validation
[7805-later]: https://github.com/ethereum/EIPs/blob/32f754e11941d58dc8768e84c05d4ba19a22b4c8/EIPS/eip-7805.md
[7805-later-el]: https://github.com/ethereum/EIPs/blob/32f754e11941d58dc8768e84c05d4ba19a22b4c8/EIPS/eip-7805.md#execution-layer
[7805-later-engine]: https://github.com/ethereum/EIPs/blob/32f754e11941d58dc8768e84c05d4ba19a22b4c8/EIPS/eip-7805.md#engine-api-changes
[7805-later-size]: https://github.com/ethereum/EIPs/blob/32f754e11941d58dc8768e84c05d4ba19a22b4c8/EIPS/eip-7805.md#payload-size
[7934-limit]: https://github.com/ethereum/EIPs/blob/32f754e11941d58dc8768e84c05d4ba19a22b4c8/EIPS/eip-7934.md#block-size-cap
[lean-builder]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Consensus/Builders.lean#L110-L118
[lean-payments]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Consensus/Transition/BuilderPayments.lean#L34-L37
[lean-il]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Consensus/InclusionList.lean#L58-L79
[8081-scheduled]: https://github.com/ethereum/EIPs/blob/32f754e11941d58dc8768e84c05d4ba19a22b4c8/EIPS/eip-8081.md#eips-scheduled-for-inclusion
[8081-declined]: https://github.com/ethereum/EIPs/blob/03339b653f312e688e106058f2fbffacfde95839/EIPS/eip-8081.md#declined-for-inclusion
[7805-status]: https://github.com/ethereum/EIPs/blob/03339b653f312e688e106058f2fbffacfde95839/EIPS/eip-7805.md
[lean-focil-removed]: https://github.com/ethereum/EthLib/commit/67c12d172f2611b1cad892b109279890fce16b56
[lean-bid-current]: https://github.com/ethereum/EthLib/blob/f40ade6bbf475ced6f10cf0f38aed890ea7fe966/EthLib/Consensus/Containers/Bid.lean#L36-L79
