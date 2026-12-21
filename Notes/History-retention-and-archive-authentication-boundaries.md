---
created: "2026-11-17"
last_reviewed: "2026-12-21"
status: reviewed
catalogue_family: I06
ethlib_commit: "4f5f4111d17b040fe562bc0f2c362ebf625ed78d"
eips_commit: "8194528a2ee9a4893a398a5871c470ab0ac3b09a"
e2store_formats_commit: "31cf6b577123bf1703eb3713f0b242f65fea806a"
nimbus_e2store_commit: "613f4a9a50c9c4bd8568844eaffb3ac15d067e56"
nimbus_framing_comparison_commit: "0abc0dd0fc0750a8875c49089d074f7d7197b62c"
e2store_formats_comparison_commit: "923b1522f8970e9ebe939057d2a573aaf71b7f22"
e2store_formats_profile_clarification_commit: "150150a61c8aef5b79adcee420e8e784d39aa595"
e2store_era1_blockindex_commit: "d129f8a763d684770b0584715fa8ab444bd04ce2"
tags:
  - ethlib
  - external-sources
  - history
  - archive-formats
---

# History retention and archive-authentication boundaries

An archive frame locates bytes; an authenticated history also needs commitments tied to a selected chain.
Retention policy, file indexes, internal consistency, and trusted checkpoints answer different questions.
Keep those questions separate when importing historical data or describing what an archive decoder establishes.

## Sources and scope

[EIP-4444][4444] is Draft and [EIP-7643][7643] is Stagnant at EIPs commit `8194528a2ee9a4893a398a5871c470ab0ac3b09a`.
The [e2store-format repository][formats] is pinned at `31cf6b577123bf1703eb3713f0b242f65fea806a`.
Its README links the [historical Nimbus base description][base] at `613f4a9a50c9c4bd8568844eaffb3ac15d067e56`.
The comparisons below cover the [revised Nimbus header][base-revised], [SlotIndex word location][slotindex-revised], [Era filename root selection][era-later], [Era1 total-difficulty encoding][era1-later], and [Era1 BlockIndex][blockindex].
The repository README marks Era1 deprecated; this note uses it to explain historical execution archives, without selecting a replacement format.

Reading covered complete EIP-4444, EIP-7643's definitions and security text, selected format/type descriptions, and the linked base framing/index sections.
Only selected EIP-7643 CSV rows were inspected; neither the full table nor the accumulator was independently verified.
These source versions do not establish network activation, data availability, or a deployed client's retention configuration.

## Retention is a qualified proposal

The pinned EIP-4444 uses `HISTORY_PRUNE_EPOCHS = 14299`, matching the stated consensus-layer block-retention window.
Its Specification says clients SHOULD NOT serve older headers, bodies, and receipts on p2p, and MAY prune those objects locally.
Its Abstract instead says clients must stop serving them; this note preserves the Specification's explicit requirement strength.
A blanket one-year retention summary would misdescribe this source snapshot.

For bootstrapping, clients MUST use a valid weak-subjectivity checkpoint.
The proposal assumes such a checkpoint is already configured and leaves its acquisition outside scope.
It discusses out-of-band history distribution and import/export, while leaving several missing-history RPC consequences unspecified.
Obtaining an archive from a distribution network therefore does not supply the checkpoint's validity or authenticate the file's contents. [Specification and compatibility][4444]

## What the pre-PoS root commits to

EIP-7643's accumulator commits to pre-Merge header hashes and their total difficulties.
Its `HeaderRecord` contains `bytes32 block_hash` and `uint256 total_difficulty`.
An `EpochRecord` is an SSZ list of at most 8192 records; the outer accumulator contains up to 2048 completed epoch roots plus its current epoch.
These 8192-block groups are different units from EIP-4444's consensus-layer epochs.

The stated root for data before block 15537394 is:

```text
ec8e040fd6c557b41ca8ddd38f7e9d58a9281918dc92bdb72342a38fb085e701
```

Counting blocks from zero gives `15537394 = 1896*8192 + 5362`.
That arithmetic does not recompute any SSZ root or authenticate a downloaded record.
The EIP recommends community verification before accepting its proposed root. [Specification and security][7643]

Era1's per-file accumulator is the root of one bounded list of header records, not this entire outer accumulator.
Matching a file's contents to its own stored accumulator establishes a consistency relation, without independently establishing the expected history.
Header commitments can then anchor transactions, receipts, or state only when those corresponding objects and paths are checked.
The [receipt note](Receipts-status-gas-and-block-commitments.md) distinguishes those commitment domains.

## Generic framing and a complete offset exercise

The historical Nimbus description uses an eight-byte header with two tag bytes and six little-endian length bytes.
The revised description keeps the eight bytes and gives the last six a different layout, with a four-byte little-endian length and two reserved bytes that must be zero.
The length in both descriptions excludes the header.
The tag is a two-byte vector; `65 32` means the Version tag, ASCII `e2`.
Treating the printed type label `0x6532` as a little-endian integer would incorrectly reverse those wire bytes.
Unknown records can be skipped using their advertised length, subject to having enough input bytes. [General structure][base]

Both Nimbus revisions describe Version as an eight-byte record but print a nine-element byte array.
The exercise follows the explicit eight-byte framing and zero-length Version rule; the contradictory displayed array remains a source issue.
Start with Version, then the base document's published generic record with tag `22 32` and four payload bytes:

```text
Version, 8 bytes:
65 32 00 00 00 00 00 00

Generic record, 12 bytes:
22 32 04 00 00 00 00 00 01 02 03 04
```

The generic record starts at file offset 8, and the next record starts at 20.
Append a constructed `SlotIndex`, tag `69 32`, with starting slot 100, one offset, and count 1.
The [SlotIndex description][slotindex] uses signed eight-byte little-endian offsets from the beginning of the index record.
Its offset is therefore `8-20 = -12`, encoded as `f4 ff ff ff ff ff ff ff`.
The data occupies `8+8+8 = 24` bytes and the entire index `8*1+24 = 32` bytes.

These three lines concatenate to the complete 52-byte exercise:

```text
6532000000000000
223204000000000001020304
69321800000000006400000000000000f4ffffffffffffff0100000000000000
```

The revised SlotIndex description locates slot `N`'s word at `(N - starting-slot) * 8 + 16` bytes from the index-record start.
For slot 100 the word therefore starts at file position `20+16=36`. Its signed value points to file position `20+(-12)=8`. [SlotIndex correction][slotindex-revised]
Using the word's position as the base would point elsewhere.
An index offset of zero denotes no data in this format; that marker alone is not an authenticated absence proof.
This is a generic framing/SlotIndex illustration, not a conforming Era1 archive, beacon block, or historical proof.

## Source differences and selected EthLib definitions

At EthLib commit `4f5f4111d17b040fe562bc0f2c362ebf625ed78d`, [`E2store.encodeHeader`][lean-framing] and [`readHeader`][lean-reader] use the same field widths and zero-reserved rule as the revised Nimbus header.
EthLib states the layout explicitly in its module, against the format references at that commit.

The header-only sequence `22 32 00 00 00 00 01 00` advertises length `2^32` under the historical Nimbus layout.
Under the revised header, the length is zero and the reserved field is 1, which violates the zero-reserved rule.
The revised Nimbus Python illustration reads the four-byte length but omits the reserved field check.
The historical EthLib reader returns `.error .reservedNotZero` for this header. The [later EthLib reader][lean-reader-later] reports both reserved bytes in the error, returning `.error (.reservedNotZero 1 0)`.
The calculation uses only the eight header bytes. The small worked lengths have the same encoding under both descriptions. [Historical Nimbus text][base] · [Revised Nimbus text][base-revised]

The [historical Era1 description][era1] gives the BlockIndex field order but leaves the field widths, signedness, and offset origin implicit.
The [revised Era1 description][era1-offsets] says each offset points to a block's `CompressedHeader` record, the first entry of its block tuple.
The [BlockIndex type description][blockindex] gives the first block number and count as little-endian `uint64` values, with each offset a little-endian `int64` relative to the start of the BlockIndex entry.
BlockIndex is the last entry of the file, so those offsets are negative.
For example, if the BlockIndex entry starts at byte 100 and a header starts at byte 8, the offset is −92, encoded as `a4 ff ff ff ff ff ff ff`.

The selected [`decodeEra1`][lean-era1] already used that field layout and checked the same origin and destination.
The [Era1 total-difficulty clarification][era1-later] specifies 32 little-endian bytes for the total difficulty of the chain through the block, agreeing with the pinned EthLib [block decoder][lean-era1-block] on width and byte order.
`decodeEra1` also checks consecutive header numbers, internal parent/difficulty consistency, and the per-file accumulator.
These observations do not establish canonical chain membership or replace execution validation.

At the later EthLib revision, `encodeEra1` compresses the block parts anew and computes index offsets from the output records.
The theorem `decodeEra1_encodeEra1` assumes that the original file decoded successfully, writing those contents succeeded, and the output has fewer than `2^63` bytes.
It gives successful readback with the same contents and the writer's offsets. The original bytes may differ from the new bytes. [Era1 writer and offsets][lean-era1-writer] · [Readback theorem][lean-era1-readback]

For example, if the header above remains at byte 8 and the writer moves the index start from byte 100 to byte 103, the new offset is −95.
Its eight signed little-endian bytes are `a1 ff ff ff ff ff ff ff`. This is an offset calculation from stipulated positions.

For beacon-era files, the format's extended verification starts from a well-known finalized checkpoint and checks state roots while traversing history.
That trust anchor remains external to ordinary framing and decompression. [Verifying era files][era]

The [earlier Era filename revision][era-revised] described the choice between a historical root and a historical summary in terms of Capella.
The [later revision][era-later] specifies the split using the length of `historical_roots` in the last state of the file.
Era 0 uses `genesis_validators_root`. For a positive era `e`, let `h` be the length of `historical_roots`. If `e ≤ h`, select `historical_roots[e - 1]`. Otherwise take the SSZ hash-tree root of `historical_summaries[e - 1 - h]`.
For example, with `h = 2`, era 2 uses stored root index 1 and era 3 uses summary index 0.

The filename uses the first four bytes of the selected root, encoded as eight lowercase hex digits.
For a file with multiple eras, the era number in the filename comes from the lowest era, and the root comes from the highest.
The short root identifies the file by convention. The finalized checkpoint still supplies the trust anchor for verification. [Era filename convention][era-later]
Python 3.14.8 checked the displayed bytes, signed offset and word location, both interpretations of the eight-byte header, and cutoff division.
With `h = 2`, it also reproduced the indices for eras 2 and 3 from the two formulas. It encoded and decoded both signed Era1 offsets and checked where each points.
No archive decoder, Snappy/RLP/SSZ processing, accumulator reconstruction, chain replay, checkpoint validation, EthLib binding, Lean build, or proof replay ran.

[4444]: https://github.com/ethereum/EIPs/blob/8194528a2ee9a4893a398a5871c470ab0ac3b09a/EIPS/eip-4444.md
[7643]: https://github.com/ethereum/EIPs/blob/8194528a2ee9a4893a398a5871c470ab0ac3b09a/EIPS/eip-7643.md
[formats]: https://github.com/eth-clients/e2store-format-specs/tree/31cf6b577123bf1703eb3713f0b242f65fea806a
[base]: https://github.com/status-im/nimbus-eth2/blob/613f4a9a50c9c4bd8568844eaffb3ac15d067e56/docs/e2store.md
[base-revised]: https://github.com/status-im/nimbus-eth2/blob/0abc0dd0fc0750a8875c49089d074f7d7197b62c/docs/e2store.md#general-structure
[slotindex]: https://github.com/eth-clients/e2store-format-specs/blob/31cf6b577123bf1703eb3713f0b242f65fea806a/types/0x6932.md
[slotindex-revised]: https://github.com/eth-clients/e2store-format-specs/blob/923b1522f8970e9ebe939057d2a573aaf71b7f22/types/0x6932.md
[era1]: https://github.com/eth-clients/e2store-format-specs/blob/31cf6b577123bf1703eb3713f0b242f65fea806a/formats/era1.md
[era1-later]: https://github.com/eth-clients/e2store-format-specs/blob/150150a61c8aef5b79adcee420e8e784d39aa595/formats/era1.md#L20-L27
[era1-offsets]: https://github.com/eth-clients/e2store-format-specs/blob/d129f8a763d684770b0584715fa8ab444bd04ce2/formats/era1.md#L33-L41
[blockindex]: https://github.com/eth-clients/e2store-format-specs/blob/d129f8a763d684770b0584715fa8ab444bd04ce2/types/0x6632.md#blockindex
[era]: https://github.com/eth-clients/e2store-format-specs/blob/31cf6b577123bf1703eb3713f0b242f65fea806a/formats/era.md#verifying-era-files
[era-revised]: https://github.com/eth-clients/e2store-format-specs/blob/923b1522f8970e9ebe939057d2a573aaf71b7f22/formats/era.md#file-name
[era-later]: https://github.com/eth-clients/e2store-format-specs/blob/150150a61c8aef5b79adcee420e8e784d39aa595/formats/era.md#file-name
[lean-era1-block]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Execution/History/Era1.lean#L199-L216
[lean-framing]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Serialization/E2store.lean#L93
[lean-reader]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Serialization/E2store.lean#L120-L129
[lean-reader-later]: https://github.com/ethereum/EthLib/blob/5d9d2054900c5336c880dbc9df4022ce3f8db722/EthLib/Serialization/E2store.lean#L103-L119
[lean-era1]: https://github.com/ethereum/EthLib/blob/4f5f4111d17b040fe562bc0f2c362ebf625ed78d/EthLib/Execution/History/Era1.lean#L257
[lean-era1-writer]: https://github.com/ethereum/EthLib/blob/cd84d8b9e1201de3f560036e85722e930d48c410/EthLib/Execution/History/Era1.lean#L346-L383
[lean-era1-readback]: https://github.com/ethereum/EthLib/blob/cd84d8b9e1201de3f560036e85722e930d48c410/EthLib/Execution/Proofs/History/Era1Write.lean#L192-L200
