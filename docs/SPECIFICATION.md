# LSM-Style Key-Value Store — Specification

## Purpose

An educational, disk-backed key-value store demonstrating write-ahead logging, sorted runs, Bloom-filtered reads, sparse indexes, and compaction.

## Functional scope

- PUT, GET, and DELETE operations with timestamped records.
- A checksummed append-only WAL with replay of valid records after restart.
- An in-memory table flushed into sorted immutable runs.
- Bloom filters and sparse indexes to reduce unnecessary disk reads.
- K-way compaction that keeps the newest value and handles tombstones correctly.

## Design constraints

- Use a small, documented binary record format with CRC32 validation.
- Keep a clear separation between the WAL, in-memory table, run reader, Bloom filter, sparse index, and compaction code.
- Use a single storage level and explicit compaction to keep the implementation understandable.
- Treat an acknowledged write as durable only after the defined sync boundary.

## Test plan

- WAL replay recovers acknowledged writes after reopening the store.
- Corrupt records are detected and reported without silently returning invalid values.
- Reads return the newest value across the in-memory table and all sorted runs.
- Compaction preserves live values and removes deleted keys only when safe.
- A seeded operation sequence agrees with a reference dictionary.
- Bloom-filter false positives are measured over deterministic missing-key samples.

## Offline requirements

All core behavior and tests must run locally with Python's standard library. Test data is generated or embedded in the test suite. No network access is required.
