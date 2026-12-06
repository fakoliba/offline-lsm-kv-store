# Offline LSM Key-Value Storage Engine

Build a small persistent key-value database in Python that remains correct across crashes and compaction. The project explores how write-ahead logging, immutable sorted tables, indexes, Bloom filters, and recovery metadata work together in a storage engine.

This is a standalone, offline project using the Python standard library. It does not claim production database compatibility.

## Project goals

- Provide `put`, `get`, `delete`, ordered range scans, and a small command-line interface.
- Recover acknowledged writes from a checksummed, sequence-numbered WAL.
- Flush immutable sorted tables with block indexes, Bloom filters, and per-record validation.
- Use a manifest to publish table changes atomically and recover safely after interrupted compaction.
- Merge reads across memory and multiple levels, honoring the newest sequence number and tombstones.
- Compact tables while preserving live records and reclaiming tombstones only when older data cannot resurrect a key.
- Expose deterministic storage statistics and benchmark workloads.

## Hard engineering challenge

Make flush and compaction crash-safe. A table must not become visible until its complete file is durable and the manifest update is committed. On restart, recovery must select a consistent manifest, ignore incomplete artifacts, replay only valid WAL records, and never lose an acknowledged write or resurrect a deleted key. Tests inject failures at each publication boundary.

## Verification

Run the standard-library test suite offline with generated temporary data. Compare deterministic operation sequences with a reference dictionary; test corrupted and truncated WAL/table files; inject crashes around flush and compaction; verify range-scan ordering and tombstone safety; and check Bloom-filter false-positive rates on seeded samples.

```sh
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

See [the specification](docs/SPECIFICATION.md) for milestones, acceptance criteria, and exclusions. Licensed under the [MIT License](LICENSE).
