# 0011. The OpenSSF Best Practices answers live in `.bestpractices.json`, inside the seal

- **Date:** 2026-12-22
- **Status:** Accepted

## Context

The OpenSSF Best Practices service reads a `.bestpractices.json` file at the top of a repository and proposes its
answers from it. The answers are statements about this repository (what the code, the tests and the decision records
show), so they belong next to what they describe and are reviewed like any other change.

## Decision

- The file is a distributed file: it is covered by the chain hash like the rest of the tree (ADR 0001) and changes
  only through a pull request that rebuilds the seal.
- It records only answers that are true on `main`: criteria that are not met yet (a release with notes, fuzzing)
  and the ones that cannot be measured are left out, so the file never claims what the repository cannot show.
- It adds no data, code or result: the files that change are the file itself, the Best Practices badge in the five READMEs, one checklist line in the contribution
  guide and its four translations, one checkbox in the pull request template, this record and its index entry, and the
  seal files (`output/hash-chain.md`, `output/provenance.json`, `manifest/SHA256SUMS.txt`).
- Version 1.3.0 keeps the seal the article prints (ADR 0008); this change belongs to `main` only.

## Alternatives

- **Leave the file out of the seal.** Rejected: it would need an exclusion rule in `make_provenance.py`, which is
  itself sealed, and an unsealed file that makes public claims about the repository is the kind of gap ADR 0001 closes.
- **Keep the answers outside the repository.** Rejected: nothing would tie them to a commit a reader can check.

## Consequences

Updating an answer, for example after a release, is a pull request with a reseal.
