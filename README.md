# Bitcoin invalid blocks

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24302230.svg)](https://doi.org/10.5281/zenodo.24302230)

Dataset of invalid headers and blocks observed on the Bitcoin network or recovered from other sources, including chains that merge-mine with Bitcoin and archived block explorers.
Each record has valid proof of work and evidence of a named consensus failure.

Split from [stale-blocks](https://github.com/bitcoin-data/stale-blocks); see [stale-blocks#128](https://github.com/bitcoin-data/stale-blocks/pull/128).
A stale block passes the applicable consensus rules but is outside the active chain.
This dataset covers blocks that fail those rules, including failures that can be established from their headers alone.

## Files

- [`data/invalid-blocks.jsonl`](data/invalid-blocks.jsonl): one JSON object per Bitcoin header hash, with optional context and an array of observations.
- [`docs/schema.md`](docs/schema.md): fields and admission rules.
- [`docs/notes.md`](docs/notes.md): replay behaviour and incident notes.
- `blocks/{height}-{hash}.bin`: full block, when available.
- `proofs/{height}-{hash}.json`: for a record without a body, one transaction authenticated against the header by the block's ordered transaction IDs or, for a coinbase, by its merkle branch.
- [`data/reported-blocks.jsonl`](data/reported-blocks.jsonl): blocks reported as invalid whose failure is not established.

Merge-mined recoveries generally provide a header and coinbase rather than a full Bitcoin block.

## Website

[bitcoin-data.github.io/invalid-blocks](https://bitcoin-data.github.io/invalid-blocks/) is generated from this repository and deployed once validation passes on `main`.
It has a page for each block at `block/{hash}/`, the rendered [notes](docs/notes.md) and the reported blocks.
`python ci/generate-website.py` writes it to `site/`; CI runs the same command on pull requests, so a change that breaks the site fails before merge.

## Archive

Releases of this repository are archived on [Zenodo](https://doi.org/10.5281/zenodo.24302230), which mints a DOI for each of them.
The DOI above covers all versions and always resolves to the newest one:

> bitcoin-data/invalid-blocks: Dataset of invalid headers and blocks observed on the Bitcoin network or recovered from other sources, including chains that merge-mine with Bitcoin and archived block explorers. https://doi.org/10.5281/zenodo.24302230

Every release also has a version DOI of its own, listed on the Zenodo page.
Cite that one to point at the exact snapshot of the data that was used.
The data is public domain (CC0 1.0) and attribution isn't required, but it helps others find the dataset.

## Contributing

Add one record to [`data/invalid-blocks.jsonl`](data/invalid-blocks.jsonl), sorted by height then hash.
Include the 80-byte header, its decoded hash, parent hash and timestamp, height `prev + 1`, and a named consensus failure (`core_reject_reason` and `rule`).
The header must meet the PoW target encoded in its `nBits`.
A block built on a record fails by ancestry: use `prev_block_invalid` with `parent_kind: invalid`, unless it also fails a rule of its own.

Include `context` fields needed to establish the failure: BIP34 coinbase height and scriptSig, `parent_mtp` for `time_below_mtp`, or `expected_nbits` for `nbits_retarget_not_applied`.
When the coinbase comes from an AuxPoW record, add a proof file with the coinbase and its merkle branch so CI can bind the scriptSig to the header.
Omit unknown optional fields.
When the pool is known, give `pool` with `pool_basis`: `tag` for a coinbase tag, `address` for a payout address listed in [mining-pools](https://github.com/bitcoin-data/mining-pools), or `reported` when only a contemporaneous report names the pool.
A tag or address attribution needs a body or a coinbase proof; a report or mining-pools listing goes in `pool_provenance`.

A block whose failure is only reported goes in [`data/reported-blocks.jsonl`](data/reported-blocks.jsonl) with its sources, until the evidence turns up.
A later `getchaintips` dump can [document a report](docs/schema.md#reported-blocks) even when the reason for an `invalid` status is unknown.

Include all available `observations`, with a source and provenance URL for each.
Distinct child-chain blocks and independent observers remain separate observations.
Use `merge_mining` for child-chain commitments, `p2p` for direct Bitcoin network reception, and `scrape` for website or API archives where direct reception is not established.
Prefer immutable evidence URLs.

For header rules, observations and full block files are optional.
Body failures require a complete `.bin` that demonstrates the named failure; a P2SH failure may instead supply a proof file whose transaction IDs reproduce the header's merkle root.
For sigops, CI fetches the referenced previous transactions from public APIs, verifies their transaction IDs, and calculates the cost using their output scripts.
For `already_confirmed_in_parent`, CI checks that a named non-coinbase transaction also appears in the canonical parent, using a txid list authenticated against the parent's header merkle root.
The [schema](docs/schema.md#evidence-enforced-by-ci) specifies each rule's evidence contract; observation labels cannot substitute for these checks.

Replaying a `.bin` with `bitcoin-cli submitblock` reproduces context-free failures such as 74638's `bad-txns-vout-toolarge`; connect-level failures such as `bad-blk-sigops` need the historical chain context.
See [`docs/notes.md`](docs/notes.md).

## CI

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python ci/sanity-check.py --fetch-prevouts
python -m unittest discover -s ci -p 'test_*.py'
```

The validator uses `python-bitcoinlib` for Bitcoin parsing and serialization, with the version pinned in `requirements.txt`.
It checks JSONL structure, types, ordering, uniqueness, header hash, PoW and decoded header fields.
It enforces the rule/reject-string mapping, required context and rule-specific predicates.
Validation reports the first error in each record, with its file and line number, then continues to the next record.
Available block files must parse completely and match their transaction merkle roots and applicable witness commitments.
CI checks output-value overflow, forward transaction spends, excessive sigop cost, transaction reuse from the canonical parent, coinbase overpayment and P2SH redeem-script failure directly.

For coinbase overpayment, CI compares the coinbase output sum with the subsidy at the record height plus fees calculated from authenticated previous output values.
Coinbase-only bodies have zero fees and need no previous transactions.

Sigops, missing-parent, parent-transaction reuse, fee accounting and P2SH checks use a verified cache in `.cache/prevouts/`, restored between GitHub Actions runs.
Missing entries are fetched from public Esplora-compatible APIs when `--fetch-prevouts` is supplied.
API failures, missing evidence and corrupt cache entries fail validation.
After filling the cache, omit the flag for an offline run; `--prevouts-dir` selects another cache and `--api-url` selects an API base.
The [schema](docs/schema.md#sigops-evidence-and-public-apis) explains the authentication and counting checks.

These checks establish the named failures; they do not execute scripts, authenticate all supplied chain context or replay every consensus check against historical chain state.

A daily run on the default branch revalidates the evidence and keeps the cache warm.
Only successful non-PR runs on the default branch save cache updates; pull requests restore the cache without uploading archives.
Cache retention is not guaranteed; the [schema](docs/schema.md#sigops-evidence-and-public-apis) covers eviction, scheduled-workflow inactivity and recovery.

## License

- **Code** is licensed under the MIT License.
  See `LICENSE`.
- **Data** (in `data/invalid-blocks.jsonl` and `blocks/*`) is dedicated to the public domain under CC0 1.0.
  See `LICENSE-DATA`.
