# BraatzBooks tamper-evidence anchors

Every entry under `dev/` is test data from a development system. The books behind it are synthetic test vaults, not a customer's.

## What is here

One root per run. Each run of the anchor job adds one file:

    dev/<run time>.json = {"alg": "anchor-merkle-v1", "at": "<UTC run time>", "env": "dev", "root": "<64 hex>"}

That is all that leaves the system. No customer name, no amount, no description, no count of books, and nothing that names
or counts a set of books. This branch refuses force-push and deletion, so a root, once here, stays here.

## What a root is

Each set of books keeps a fingerprint chain over its append-only records (the decision log, the raw bank lines and the
rulebook): each record's fingerprint is `sha256(previous fingerprint || the record)`. The latest fingerprint of a set of books is
its head. A run takes every head, mixes each with a fresh random value kept on our side, sorts them and folds them into one Merkle
root (`0x00` before a leaf, `0x01` before a node, an odd node carried up). The root is what you see here.

## What a root proves

Hold a root from here and an export of one set of books, plus the proof path we keep for it, and you can check that those books,
exactly as exported, are the books we had at that run time. Change one old record and the head changes, so the root changes, so
the check fails. Because the root was published here at that time, we cannot quietly swap in a different history later.

## What a root does NOT prove

- It does not prove the books are right. It proves they were not changed after the fact.
- It does not prove what was in the books before the first run, or that every record that should exist was recorded.
- It does not tell you which books, or how many, are behind it: on its own a root is 32 bytes and nothing else.
- Entries under `dev/` prove nothing about any customer. They are test data from a development system.

## To check one set of books

The check is done by us, on request. We keep the checker and the chain verifier (both standard-library Python) and the proof
path for each set of books. Ask, and we run the check against a root published here and send you the result with the export it
was run on. We can publish the checker itself at any time; a root here does not depend on it staying private.

## History

The first commits here held one file per synthetic test vault under `anchors/`. Those files were removed from the tree when we
moved to one root per run, and git history keeps them.
