# LSM-Style Key-Value Store

An educational, disk-backed key-value store demonstrating write-ahead logging, sorted runs, Bloom-filtered reads, sparse indexes, and compaction.

This repository is a standalone Python project. It uses the Python standard library and is designed to work offline.

## Project goals

- PUT, GET, and DELETE operations with timestamped records.
- A checksummed append-only WAL with replay of valid records after restart.
- An in-memory table flushed into sorted immutable runs.
- Bloom filters and sparse indexes to reduce unnecessary disk reads.
- K-way compaction that keeps the newest value and handles tombstones correctly.

## Design boundaries

- Use a small, documented binary record format with CRC32 validation.
- Keep a clear separation between the WAL, in-memory table, run reader, Bloom filter, sparse index, and compaction code.
- Use a single storage level and explicit compaction to keep the implementation understandable.
- Treat an acknowledged write as durable only after the defined sync boundary.

## Verification plan

The test suite will use deterministic inputs and local temporary files only. It will not require internet access, external services, or third-party packages. Key checks include:

- WAL replay recovers acknowledged writes after reopening the store.
- Corrupt records are detected and reported without silently returning invalid values.
- Reads return the newest value across the in-memory table and all sorted runs.
- Compaction preserves live values and removes deleted keys only when safe.
- A seeded operation sequence agrees with a reference dictionary.
- Bloom-filter false positives are measured over deterministic missing-key samples.

## Run tests

From the repository root:

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

## Project structure

```text
src/lsm_store/    Python package
tests/               Automated tests
docs/                Detailed specification and design notes
```

The project is licensed under the [MIT License](LICENSE).
