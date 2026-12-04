# Ere files

 Era execution (ere) files are themselves e2store files. For more information on this format,
 see https://github.com/status-im/nimbus-eth2/blob/stable/docs/e2store.md.

The format is designed to be compatible for both pre-merge execution layer data
and post-merge. It is intended to be a companion to the Era format.

## File name

`.ere` file names follow the convention `<network-name>-<era-number>-<short-block-hash>(-<profile>)?.ere`:

* `network-name` is the name of the execution network (`mainnet`, `sepolia`, etc).
* `era-number` is the 8192-block batch number covered by the file, as a 5-digit 0-filled decimal integer. The file's `starting-number` is `era-number * 8192`.
* `short-block-hash` is the first 4 bytes of the hash of the last block in the file, lower-case hex-encoded (8 characters).
* `profile` is an optional postfix for non-default subset profiles, encoded as a lower-case ASCII string and separated from the base name with `-`.

The filename without a `profile` postfix is reserved for the default, fully verifiable profile intended for long-term storage and distribution. Files that omit recommended components such as `Proof` entries, or otherwise use a subset profile, MUST include the profile postfix so consumers can distinguish their contents from the default profile.

The defined profiles are `noproofs`, which omits `Proof` entries, and `noreceipts`, which omits `CompressedSlimReceipts` entries. Profiles can be combined in alphabetical order when separated by `-`.

For example, a default mainnet Ere file is named `mainnet-00000-4bb7de2e.ere`, while when using profiles it could be named `mainnet-00000-4bb7de2e-noproofs.ere`, `mainnet-00000-4bb7de2e-noreceipts.ere`, or `mainnet-00000-4bb7de2e-noproofs-noreceipts.ere`.

## Specification

The format can be summarized with the following expression:

       ere := Version | CompressedHeader+ | CompressedBody+ | CompressedSlimReceipts* | Proof* | TotalDifficulty* | other-entries* | AccumulatorRoot? | DynamicBlockIndex

Each basic element is its own e2store entry:

       Version                = { type: [0x65, 0x32], data: nil }
       CompressedHeader       = { type: [0x03, 0x00], data: snappyFramed(rlp(header)) }
       CompressedBody         = { type: [0x04, 0x00], data: snappyFramed(rlp(body)) }
       CompressedSlimReceipts = { type: [0x0a, 0x00], data: snappyFramed(rlp([tx-type, post-state-or-status, cumulative-gas, logs])) }
       TotalDifficulty		  = { type: [0x06, 0x00], data: uint256(header.total_difficulty) }
       Proof              	  = { type: [0x0b, 0x00], data: snappyFramed(rlp([proof-type, ssz(BlockProofHistoricalHashesAccumulator) | ssz(BlockProofHistoricalRoots) | ssz(BlockProofHistoricalSummariesCapella) | ssz(BlockProofHistoricalSummariesDeneb) | ssz(BlockProofHistoricalSummariesGloas)]))}
       AccumulatorRoot        = { type: [0x07, 0x00], data: hash_tree_root(List(HeaderRecord, 8192)) }
       DynamicBlockIndex      = { type: [0x67, 0x32], data: block-index }

A few notes on individual elements:

- `CompressedSlimReceipts` is optional and a different format than the consensus EIP-2718 format to optimize internal use in clients.
- `Proof` is a *highly recommended* component that provides the corresponding proof for each `CompressedHeader` in the file corresponding to the Portal Network proofs specification[^1]. It's possible to have multiple proof types in the same file at fork boundaries.
- `TotalDifficulty` is little-endian encoded and only present in files with pre-merge blocks, see [Merge transition](#merge-transition).
- `AccumulatorRoot` is optional and only defined for epochs with pre-merge data.
- `HeaderRecord` is defined in the Portal Network specification[^2].
- `other-entries` is a placeholder for other potential objects to be added to Ere.

`DynamicBlockIndex` stores relative offsets to the components of each block entry. This allows `O(1)` access to all components of a block. The format is:

       block-index := starting-number | indexes | indexes | indexes ... | component-count | count

Where `indexes` represents the index of each block component:

       indexes := header-index | body-index | receipts-index? | difficulty-index? | proof-index?

The value `component-count` is the number of indexes stored by `indexes`. It should be in the range of 2-5, depending on whether `CompressedSlimReceipts`, `TotalDifficulty` and `Proofs` are present.

The optional indexes keep this order, and every block of a file has the same components. Which ones are present follows from the file name and the era: `receipts-index` unless the profile includes `noreceipts`, `difficulty-index` only when the file contains pre-merge blocks, and `proof-index` unless the profile includes `noproofs`. A file whose `component-count` does not match is invalid. When reading a component through the index, readers MUST check that the entry has the expected type.

The encoding of the values and the origin of the indexes are defined in [DynamicBlockIndex](../types/0x6732.md). As the `DynamicBlockIndex` is the last entry of the file, every index is negative.

Due to the accumulator size limit of 8192, the maximum number of blocks in an Era batch is also 8192. This is also the value of `SLOTS_PER_HISTORICAL_ROOT`[^3] on the Beacon chain, so it is nice to align on the value.

### Merge transition

There are some small differences between pre-merge and post-merge `ere` files:
- `TotalDifficulty` MUST be encoded for every block of `ere` files that contain pre-merge blocks, and MUST NOT be encoded for `ere` files that contain only post-merge blocks. For the epoch where the merge occurs, fill all remaining post-merge blocks with the final total difficulty of the chain.
- `AccumulatorRoot` should only be encoded for `ere` files pre-merge. For the epoch where the merge occurs, compute the root for an incomplete epoch where only pre-merge blocks are recorded in the accumulator.

### Proof type

The `proof-type` value maps to an associated proof object. It's used to disambiguate the raw SSZ data inside RLP objects.

| Type | Proof object |
|---|---|
| 0 | BlockProofHistoricalHashesAccumulator |
| 1 | BlockProofHistoricalRoots |
| 2 | BlockProofHistoricalSummariesCapella |
| 3 | BlockProofHistoricalSummariesDeneb |
| 4 | BlockProofHistoricalSummariesGloas |

From Gloas onwards the execution payload is no longer part of the beacon block, so the proof for a block is built from the beacon block that follows the one which committed to its payload. See the Portal Network proofs specification[^1] for details.

### Genesis block of PoS only networks

On networks that start out as PoS, and thus have no pre-merge history, block 0 cannot be proven with any of the proof types above. The post-merge proof types anchor the block hash in a beacon block, but the beacon chain holds the genesis execution block only as the `latest_execution_payload_header` of its genesis state. The historical hashes accumulator, which covers the pre-merge blocks of other networks, does not exist for these networks either.

Block 0 does not need a proof as it is fully determined by the genesis data every client holds. As the proof profile applies to the whole file, a `Proof` entry for block 0 is still written, but its content cannot be verified and MUST be ignored. It MUST be verified against the genesis block of the network instead.

[^1]: https://github.com/ethereum/portal-network-specs/blob/master/legacy/history/history-network.md#block-header
[^2]: https://github.com/ethereum/portal-network-specs/blob/master/legacy/history/history-network.md#the-historical-hashes-accumulator
[^3]: https://github.com/ethereum/consensus-specs/blob/44ae6e661d9beac383f4a1f33be74259bae93c85/presets/mainnet/phase0.yaml#L42
