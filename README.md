# DOCS-DB

DOCS DB is a key-value based high performance database written in C++, built on an LSM-tree design (memtable, write-ahead log, tiered SSTables).

## Features

- In-memory table (memtable) with a Write-Ahead Log (WAL) for crash recovery
- Flush of the memtable to SSTables on disk, with a metadata index file
- Tiered storage with background compaction (Tier_i merged into Tier_i+1)
- Bloom filters to skip files that cannot contain a key
- Binary search over data files using the metadata index
- Concurrency control with semaphores (readers, writers and mergers per tier)
- Deletes using tombstones
- REPL interface with GET, SET and DELETE

## Project structure

- Part 1 and 3: core database implementation
- Part2: second part of the project
- benchmark: benchmark scripts to measure performance
- html: generated documentation (Doxygen)
- latex.pdf: documentation as a PDF

## Core classes

- BloomFilter: checks whether a key may exist in a file
- Database: storage, flushing, compaction and locking
- REPL: GET, SET and DELETE on top of Database

## Example

SET name Prateek stores the pair in the memtable and the WAL. GET name returns Prateek. DELETE name writes a tombstone, so GET name then reports not found.

## Documentation

Full class reference is in latex.pdf and the html folder.
