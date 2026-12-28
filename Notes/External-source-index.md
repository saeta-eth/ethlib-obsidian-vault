---
created: "2026-11-17"
last_reviewed: "2026-11-17"
status: working
tags:
  - ethlib
  - external-sources
  - index
---

# External source index

Use these notes to find the primary text and the distinctions relevant to an EthLib contribution.
A note's reviewed status means its stated source passages and explanation were reviewed; it does not establish formal correctness or network adoption.
Read the source section for the rule being changed, and check its version and applicability for the task.

## Topics

- [Source authority and representations](#source-authority-and-representations)
- [Execution](#execution)
- [Cryptography](#cryptography)
- [Consensus and data availability](#consensus-and-data-availability)
- [Networking](#networking)
- [APIs and history](#apis-and-history)
- [ERCs and application interfaces](#ercs-and-application-interfaces)

## Source authority and representations

| Note | Family | Question it answers | Review scope |
| --- | --- | --- | --- |
| [Document status and upgrade inclusion](Source-status-and-upgrade-inclusion.md) | P01 | How do document status, inclusion in an upgrade, and EthLib support differ? | Pinned EIP-1 and EIP-7723 process sections and EthLib's admission policy. |
| [RLP: canonical bytes and typed values](RLP-canonical-encoding.md) | S01 | Which bytes encode generic items, and which extra conditions belong to integer fields or typed envelopes? | Pinned Yellow Paper Appendix B, Coglio's selected decoder sections, EIP-2718; nested and boundary calculations, the generic decoder stack, and bounded scalar errors. |
| [SSZ offsets, roots, and branches](SSZ-offsets-roots-and-branches.md) | S02 | How do one container's bytes relate to its list root, length mix-in, and proof address? | Pinned historical prose and executable-project passages; a packed-list example and a two-sibling branch. |
| [Progressive SSZ presence and compatible schemas](Progressive-SSZ-presence-and-compatible-schemas.md) | S03 | How do absent fields, zero values, and layout commitments affect compatible schemas and proof addresses? | Pinned EIP-7495/7916/8016 and executable SSZ passages; schema-pair bytes, roots, and proof paths with presence, length, and selector checks. |
| [ABI encoding and event topics](ABI-encoding-and-event-topics.md) | S04 | Where do offsets start, and which event fields encode directly or contribute a hash? | Pinned Solidity v0.8.30 ABI sections; complete argument encoding, packed ambiguity, and indexed-value rules. |
| [JSON-RPC quantities and block state](JSON-RPC-quantities-and-block-state.md) | S05 | Which encodings and block selectors identify a state query, and what does a returned proof establish? | Pinned EIP-1474/1898/1186 passages; conditional requests and a separately trusted state root. |

## Execution

| Note | Family | Question it answers | Review scope |
| --- | --- | --- | --- |
| [Typed transaction envelopes and signing](Typed-transaction-envelopes-and-signing.md) | E01 | How do transaction bytes, signing preimages, receipt payloads, and blob network wrappers differ? | Pinned EIP-155/2718/2930/1559/4844/7702 sections; unsigned type-2 byte example and fee arithmetic. |
| [Authorization order and rollback](Authorization-order-and-rollback.md) | E02 | When is a transaction invalid, when is a tuple skipped, and which state survives execution failure? | Pinned EIP-3607/7702 rules; assumed-recovery nonce and code trace, adjacent duplicate authorizations, and separately scoped EIP-2780/8037 amendments. |
| [Storage gas and refund accounting](Storage-gas-and-refund-accounting.md) | E03 | How do original/current/new values, warmth, and a transaction refund cap interact? | Pinned London storage rules, two conditional SSTORE traces, and the revised EIP-7778 block refund boundary. |
| [Creation collisions, rollback, and destruction](Creation-collisions-rollback-and-destruction.md) | E04 | Which nonce and account changes survive a failed creation, collision, or enclosing rollback? | Pinned creation EIPs and Yellow Paper passages; published CREATE2 address and conditional checkpoint trace, with later amendments separate. |
| [EVM word arithmetic and shift boundaries](EVM-word-arithmetic-and-shift-boundaries.md) | E05 | How do word width, signed interpretation, shifts, and copy boundaries qualify opcode results? | Selected Yellow Paper and EIP-145/5656 rules; arithmetic boundaries, published shift/copy controls, and isolated memory/gas calculations. |
| [MODEXP precompile bytes and gas](Modexp-precompile-bytes-and-gas.md) | E06 | How do declared lengths, zero padding, fixed-width output, and fork-specific gas qualify modular arithmetic? | Pinned EIP-198/2565 with Yellow Paper conventions; short-exponent examples, separately scoped later amendments, and the Lean core modular exponentiation used by EthLib. |
| [System calls and execution request commitments](System-calls-and-execution-request-commitments.md) | E07 | How do system-call timing, failure rules, request bytes, and the block commitment differ? | Selected pinned EIP-4788/2935/6110/7002/7251/7685 passages; constructed withdrawal bytes and two-level hashes, with the deposit-type source discrepancy retained. |
| [Receipts: status, gas, and block commitments](Receipts-status-gas-and-block-commitments.md) | E08 | Which receipt fields describe execution, and which block commitments and gas counters have separate domains? | Selected pinned EIPs and Shanghai Yellow Paper passages; a complete constructed type-2 receipt, status-zero variant, and fork-qualified cumulative-gas example. |
| [Account trie proofs and absence boundaries](Account-trie-proofs-and-absence-boundaries.md) | E09 | Which hashed key, encoded value, and authenticated stopping point establish inclusion or absence relative to a root? | Pinned EIP-1186/161 and selected Shanghai Yellow Paper passages; complete constructed one-leaf proof, conditional absence, and separate root trust and absent-field policy. |
| [Alternative state-tree designs and migration boundaries](Alternative-state-tree-designs-and-migration-boundaries.md) | E10 | How do proposed state-tree layouts, migration rules and unresolved source conflicts differ? | Selected pinned EIP-6800/7864/7523; shared basic-data packing, complete symbolic-stem key preimages, boundary locations, and an unresolved design assessment. |
| [Historical fork activation and Merge boundaries](Historical-fork-activation-and-Merge-boundaries.md) | E11 | Which activation selects a signing rule, terminal PoW block, or post-transition header rule? | Selected pinned EIP-2/155/161/3675/4399 and Shanghai Yellow Paper passages; scaled-difficulty trace, legacy v arithmetic, mixHash amendment, and Bellatrix’s execution-genesis case. |
| [KEVM semantics and validation evidence](KEVM-semantics-and-validation-evidence-boundaries.md) | E12 | What evidence does a historical executable semantics, test suite or reachability claim provide for a future EVM contribution? | Selected exact CSF 2018 paper, pinned Shanghai Yellow Paper and Lean observations; complete constructed stack/gas cases, without KEVM execution, proof replay or a refinement claim. |

## Cryptography

| Note | Family | Question it answers | Review scope |
| --- | --- | --- | --- |
| [Keccak, SHA-3 padding, and domains](Keccak-SHA3-padding-and-domains.md) | C01 | Which suffix and padding bits distinguish Ethereum Keccak-256 from SHA3-256? | FIPS 202, original Keccak reference, and pinned Yellow Paper; complete byte blocks and boundary calculations. |
| [Compression functions and complete hashes](Compression-functions-and-whole-message-hash-boundaries.md) | C02 | Which initialization, block, counter, finalization and byte-order rules distinguish compression from a complete hash? | Selected FIPS 180-4, RFC 7693 and pinned EIP-152; complete abc padding/precompile inputs and published compression controls, separate from EVM or Lean execution. |
| [AES counter modes and authentication failure](AES-counter-modes-and-authentication-failure.md) | C03 | How do block encryption, CTR bytes, GCM authentication, and IV history impose different obligations? | Versioned FIPS 197 and SP 800-38A/38D passages; published CTR blocks, derived partial-block and GCM calculations, and the initial SP 800-38A revision draft. |
| [HKDF extract, expand, and context](HKDF-extract-expand-and-context.md) | C04 | Which bytes distinguish salt, keying material, expansion context, and the output bound? | RFC 2104 and RFC 5869 sections; published SHA-256 Test Case 1, expansion intermediates, and caller assumptions. |
| [Password KDF parameters and resource boundaries](Password-KDF-parameters-and-resource-boundaries.md) | C05 | Which password-derivation bounds define the algorithm, and which limits reflect caller resource policy? | RFC 8018/7914 and selected keystore context; published derivation outputs, HMAC blocks, and separately qualified memory/work calculations. |
| [Curve validation, ECDSA, and recovery boundaries](Curve-validation-ECDSA-and-recovery-boundaries.md) | C06 | Which checks distinguish a decoded point, a valid key, a verified signature, and a recovered candidate? | Selected SEC 1/2 and pinned EIP-2/155 passages; published generator encodings and constructed signature/parity calculations, with transaction and precompile rules separate. |
| [Deterministic nonces and RFC 6979 conversions](Deterministic-nonces-and-RFC6979-conversions.md) | C07 | How do hash-to-seed conversion, candidate rejection, and the selected signing profile differ? | RFC 6979 conversion and generation sections; published P-256 nonce control and calculated HMAC state, separate from EthLib's secp256k1 profile and low-s normalization. |
| [BLS ciphersuites and verification preconditions](BLS-ciphersuites-and-verification-preconditions.md) | C08 | Which point checks, domains, and caller possession proofs qualify aggregate verification? | BLS draft-04, RFC 9380, exact tags, symbolic rogue-key example, and selected EthLib game statements. |
| [KZG openings and setup assumptions](KZG-openings-and-setup-assumptions.md) | C09 | What does an opening equation establish, and which setup and binding assumptions remain? | Versioned 2010 report, pinned EIPs, insecure scalar example, and qualified algebraic reductions; source conflict preserved. |
| [Amortized KZG openings and cell proofs](Amortized-KZG-openings-and-cell-proof-computation.md) | C10 | Which quotient, convolution, and evaluation steps compute many openings, and which source revision supports them? | Selected pinned author manuscript and EIP-7594; F17 scalar and DFT exercise, two-point cell contrast, and EthLib’s bit-reversal size requirement. The corrected ePrint argument remains unread. |
| [PeerDAS code-binding games and assumptions](PeerDAS-code-binding-games-and-reduction-assumptions.md) | C11 | How do position binding, code binding, batch acceptance, and an availability claim require different evidence? | Pinned EIP and selected Lean game/reduction statements; F17 consistency and residual controls. Selected archived manuscript passages on games, row reductions, and their assumptions. |
| [Stateful hash signatures and leanXMSS boundaries](Stateful-hash-signatures-and-leanXMSS-boundaries.md) | C12 | Which state, index, codeword, and source assumptions qualify a leanXMSS signature? | Pinned design and selected RFC 8391 comparison; target-sum exposure example, index boundaries, historical EthLib definitions, and the successor specification reference. |
| [Stateless signatures and leanSPHINCS boundaries](Stateless-hash-signatures-and-leanSPHINCS-boundaries.md) | C13 | Which scheme revision, digest layout, address and few-time signature rules define the selected profile? | FIPS 205 and pinned design passages compared with historical EthLib definitions; constructed digest and byte layouts, historical EthLib definitions, and the successor specification reference. |
| [WOTS+C codewords and grinding budgets](WOTS-C-target-sum-codewords-and-grinding-budgets.md) | C14 | How do target-sum membership, bounded retries and query accounting change a signing argument? | Selected NIST-hosted author paper, pinned designs, and historical EthLib examples; exact finite counts and conditional retry arithmetic, separate from concrete-hash performance or security. |
| [VRF properties and random-oracle assumptions](VRF-properties-and-random-oracle-assumptions.md) | C15 | Which correctness, unique-value, unpredictability and oracle assumptions support a selection claim? | Selected original VRF and random-oracle papers; complete 64-map comparison separating repeated queries, unseen values and input selection, with historical EthLib context. |
| [Validator key derivation and keystores](Validator-key-derivation-and-keystores.md) | C16 | How do seed derivation, validator paths, and keystore checks establish different facts? | Compared ERC-2333/2334/2335 revisions; published master/child and PBKDF2 fixtures; password bytes and bounded retry scope. |

## Consensus and data availability

| Note | Family | Question it answers | Review scope |
| --- | --- | --- | --- |
| [Accountable safety and validator overlap](Accountable-safety-and-validator-overlap.md) | N01 | Which shared stake and vote assumptions turn conflicting finalizations into a slashable-weight bound? | Casper FFG v4, fixed-set definitions and qualified attestation bridge; twelve-unit quorum example. |
| [Validator weight, shuffling, and committee boundaries](Validator-weight-shuffling-and-committee-boundaries.md) | N02 | Which inputs and assumptions distinguish a permutation, committee partition, and balance-weighted proposer filter? | Selected pinned EIP-7251/7549/7514, versioned shuffle paper and EIP-linked supporting helpers; complete constructed ten-position shuffle and two Electra filter decisions. |
| [Weak subjectivity, churn, and balance changes](Weak-subjectivity-churn-and-balance-change-boundaries.md) | N03 | Which changes to voting weight and source units qualify a checkpoint-age calculation? | Pinned EIP-7251/8061 and selected Gasper v3 passages; complete conditional Gwei calculation, literal-unit countercase, arithmetic theorem hypotheses, and separate checkpoint trust. |
| [Light-client trusted roots and updates](Light-client-trusted-roots-and-update-boundaries.md) | N04 | How do a trusted root, committee proof, signature period, and participation thresholds support distinct updates? | Selected pinned Altair supporting algorithm and Beacon API; conditional threshold and period cases, committee rotation, forced updates, and the revised genesis finality rule. |
| [Light-client amendment candidates](Light-client-amendment-candidates-and-applicability.md) | N05 | Which baseline and composition decisions distinguish accountability, historical backfill, and removal proposals? | Complete pinned EIP-7657/7658/8390 texts; conditional ranking cases, requirement strengths, activation-unit ambiguity, and an unresolved applicability assessment. |
| [PeerDAS custody, sampling, and recovery](PeerDAS-custody-sampling-and-recovery-boundaries.md) | N06 | Which distinct conditions connect custody assignment, authenticated cells, reconstruction, and availability? | Pinned EIPs and EIP-linked Fulu passages; complete deterministic custody hashes and conditional cell counts, with authentication, code binding, and network availability separate. Compares EIP-8070 message revisions and later Fulu response and verification rules. |
| [Enshrined PBS and inclusion-list obligations](Enshrined-PBS-and-inclusion-list-obligations.md) | N07 | Which commitment, actor, deadline, payment stage, and local inclusion view governs a proposed block? | Selected pinned EIP-7732 and three EIP-7805 snapshots; timing, payment, payload outcomes, gas and byte-capacity cases, and Hegotá inclusion status. |
| [GHOST subtrees and Bitcoin Backbone assumptions](GHOST-subtrees-and-Bitcoin-Backbone-assumptions.md) | N08 | How does a historical branch-selection rule differ from model-qualified ledger properties? | Selected FC 2015 and EUROCRYPT 2015 passages; complete equal-difficulty tree and version-qualified property statements, without security-bound or proof replay. |

## Networking

| Note | Family | Question it answers | Review scope |
| --- | --- | --- | --- |
| [ENR record bytes and identity](ENR-record-bytes-and-identity.md) | W01 | Which bytes authenticate an ENR and derive its node address, and what remains an endpoint claim? | Pinned EIP-778 and devp2p passages; published record, content preimage, v4 identity encodings, and ENR response matching. |
| [Discovery v5 challenge and key binding](Discovery-v5-challenge-and-key-binding.md) | W02 | How do the challenge, identity signature, shared point, and directional keys bind different inputs? | Pinned devp2p v5.1 passages and separate published primitive fixtures; conditional actor trace and caller obligations. |
| [RLPx capabilities and fork-ID filtering](RLPx-capabilities-and-fork-ID-filtering.md) | W03 | How do permitted handshake extensions, shared capabilities, and fork-ID filtering make separate compatibility decisions? | Selected pinned devp2p and EIP-8/706/2124/6122 passages; invented capability allocation, published CRC controls, conditional schedule filtering, and clarified handshake identity checks. |
| [Snappy frames and response chunk boundaries](Snappy-frames-and-response-chunk-boundaries.md) | W04 | Which lengths, checksums, and method context delimit one decoded response payload? | Pinned raw/framing formats, RFC 3720 CRC passages, and supporting consensus profile; complete abc streams and selected decoder limits. |
| [Noise handshakes and libp2p peer identity](Noise-handshakes-and-libp2p-peer-identity.md) | W05 | How do the channel's static key, the signing identity, and a caller's expected Peer ID differ? | Noise revision 34 and pinned libp2p rules; exact Ed25519 identity bytes, separate from EthLib's secp256k1 profile. |
| [TLS/QUIC transcripts and Initial-key boundaries](TLS-QUIC-transcripts-and-initial-key-boundaries.md) | W06 | What do transcript authentication, public Initial keys, and the libp2p certificate profile each establish? | Selected RFC 8446/9000/9001/7301 and pinned libp2p profiles; complete published Initial-key derivation, four levels/three spaces, separate identity checks, the TLS 1.3 successor RFC, and EthLib’s handshake-message size limit. |
| [Gossipsub validation, mesh, and cache boundaries](Gossipsub-validation-mesh-and-cache-boundaries.md) | W07 | How do validation outcomes, score/backoff rules, and message-cache windows make separate routing decisions? | Selected pinned libp2p v1.0/v1.1 and pubsub passages; local transition and cache-window cases, inclusive thresholds, and score penalties. |

## APIs and history

| Note | Family | Question it answers | Review scope |
| --- | --- | --- | --- |
| [Engine newPayloadV3 outcomes and order](Engine-newPayloadV3-outcomes-and-order.md) | I01 | Which response is an error or payload status, and which checks and ancestry determine it? | Pinned Paris/Shanghai/Cancun inheritance and Prague boundary; observed EthLib order distinguished from unspecified source precedence. |
| [Beacon API identifiers and response evidence](Beacon-API-identifiers-and-response-evidence.md) | I02 | What do an identifier, returned root, availability outcome, and response flags each establish? | Pinned Beacon API root and block operations, constructed state-root JSON, Gloas optimism, and the Heze V2 response envelope. |
| [Builder/relay bids and payload release](Builder-relay-bids-and-payload-release-boundaries.md) | I03 | Which object is signed, what commits the proposer, and what evidence supports a bid's stated payment? | Exact Builder/Relay API snapshots and selected Bellatrix flow; complete unsigned registration bytes, conditional replacement arithmetic, release and fallback conditions, Bellatrix bid checks, and Deneb payment accounting. |
| [Key-management and remote-signing obligations](Key-management-and-remote-signing-obligations.md) | I04 | Which actor and operation must stop signing, retain history, or supply a signing domain? | Pinned local/remote keymanager and remote-signing schemas, ERC-2335 and EIP-3076; conditional per-key deletion response with retained history and separate caller duties. |
| [Slashing protection imports and missing roots](Slashing-protection-imports-and-missing-roots.md) | I05 | Which refusal floors and repeat evidence survive import, missing roots, and repeated files? | Complete pinned EIP-3076; constructed version-5 file, conditional checks, minimal limits, EthLib’s checked import, and bounds from parsed JSON entries. |
| [History retention and archive authentication boundaries](History-retention-and-archive-authentication-boundaries.md) | I06 | What do retention policy, archive framing, an index, and a trusted accumulator each establish? | Pinned EIP-4444/7643, e2store formats and linked Nimbus framing; constructed SlotIndex, header layouts and reserved-byte errors, Era filename branches, Era1 BlockIndex bytes, and the readback theorem’s conditions. |

## ERCs and application interfaces

| Note | Family | Question it answers | Review scope |
| --- | --- | --- | --- |
| [ERC-20 events and native ETH transfer logs](ERC-20-and-native-ETH-transfer-logs.md) | A01 | Which event fields are shared, and where do emission, units, and rollback differ? | Pinned ERC-20, EIP-7708 and related proposal text; source-derived byte-layout example. |
| [Token receiver interfaces and callbacks](Token-receiver-interfaces-and-callbacks.md) | A02 | How do interface discovery and magic return values differ for one accepted transfer? | Pinned ERC-165/721/1155 sections; selector/XOR calculations and conditional callback traces with source tensions retained. |
| [Signed-data preimages and domains](Signed-data-preimages-and-domains.md) | A03 | Which bytes form an ERC-191/EIP-712 message, and which replay obligations remain with the application? | Pinned ERC-191, EIP-712 and published examples; complete Ether Mail digest and EthLib’s ERC-191 personal-message and RLP framing example. |
| [Permit nonces and allowance authority](Permit-nonces-and-allowance-authority.md) | A04 | How do owner and token nonces distinguish two signed approvals from token transfer authority? | Pinned ERC-2612/4494 with ERC-20 and EIP-712 context; conditional state trace and synthetic signing bytes. |
| [Contract signatures and counterfactual validation](Contract-signatures-and-counterfactual-validation.md) | A05 | How do contract policy, wrapper detection, and deployment/preparation differ from ECDSA recovery? | Pinned ERC-1271/6492, synthetic ABI wrapper, ordered validation, and the published helper's qualified side-effect behavior. |
| [Account abstraction validation and module authority](Account-abstraction-validation-and-module-authority.md) | A06 | How do validation results, executor permissions, sponsorship, and protocol delegation differ? | Pinned ERC-4337/7579/6900 and EIP-7702 passages; nonce/mode bytes and a conditional sponsored execution trace, with version and source tensions retained. |
| [ERC-4626 rounding and vault limits](ERC-4626-rounding-and-vault-limits.md) | A07 | How do conversion estimates, previews, executable limits, and integer rounding differ? | Pinned ERC-4626 and selected ERC-7540/7575 contrasts; proportional-model arithmetic and selected versioned DeFi security context. |
| [Metadata updates and royalty query limits](Metadata-updates-and-royalty-query-limits.md) | A08 | What do a metadata resource, update event, and royalty query each establish for a consumer? | Pinned ERC-1046/4906/2981 with selected metadata and ABI context; constructed JSON, event layout, and explicit royalty-policy arithmetic. |
| [Token callback order and hook authority](Token-callback-order-and-hook-authority.md) | A09 | Who controls hook discovery, which balances does a callback observe, and what does rejection undo? | Pinned ERC-223/777/1363/1820 with ERC-820 supersession context; lookup hashes, callback selectors, and a conditional nested-send ledger with source tensions retained. |
| [Proxies, delegation, and storage context](Proxies-delegation-and-storage-context.md) | A10 | Which account supplies code, and which account's address, caller, value, and storage does that code use? | Pinned EIP-7/140/7702 and ERC-1167/1967/2535 sections; runtime bytes, slot calculation, and source-derived context trace. |
| [Wallet RPC requests, permissions and chain changes](Wallet-RPC-requests-permissions-and-chain-changes.md) | A11 | How do provider requests, wallet permissions, chain changes and batched calls differ from execution-node operations? | Five pinned EIPs, a conditional switch case and explicit source inconsistencies; no wallet implementation or complete extension audit. |
| [ENS namehash and resolver boundaries](ENS-namehash-and-resolver-boundaries.md) | A12 | Which bytes identify a name, and what do registry, resolver, reverse-name, and text answers establish? | Pinned ERC-137/181/634, published namehash vectors, and a DNS encoding contrast; normalized ASCII scope. |
| [Payment URI revisions and request boundaries](Payment-URI-revisions-and-request-boundaries.md) | A13 | Which revision and consumer profile determine a payment request's chain, amounts, and parsing rules? | Complete pinned ERC-67/681/831 and selected RFC 3986 sections; published URI fields and exact amount calculations. The consumer profile remains unspecified. |
| [Cross-chain message identity and token authority](Cross-chain-message-identity-and-token-authority.md) | A14 | Which message identity, transport evidence, and local permissions govern a conditional mint? | Complete pinned ERC-5164/7802 and selected ABI rules; constructed selector/trailer bytes and a retry ledger. The bridge and application remain unspecified. |
| [Governance clocks, vote history, and DAO metadata](Governance-clocks-vote-history-and-DAO-metadata.md) | A15 | Which clock and delegation history determine past weight, and what does a DAO metadata resource establish? | Complete pinned ERC-5805/6372/4824; clock-boundary and conditional delegation cases, constructed JSON, and explicit requirement strengths and source discrepancies. |

## Source catalogue and inventory

- The [source catalogue](Ethereum-source-catalogue.md) groups the sources and research questions for these 70 families, with 17 research papers or design notes.
- The [standards inventory](Ethereum-standards-inventory.md) contains 1,333 numbered documents and keeps unassessed sources visible.

The inventory establishes metadata provenance, not a semantic review of every standard.

## Use in a task

Name the note and the exact primary source section relevant to the contribution.
For example: "Read the transfer-log comparison and the pinned EIP-7708 ETH Transfer Logs section before changing emission conditions."
Record the EthLib commit and any source revision that differs from the note.
Keep unresolved source readings explicit.
