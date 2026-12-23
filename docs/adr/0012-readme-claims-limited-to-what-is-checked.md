# 0012. README claims are limited to what the checks cover

- **Date:** 2026-12-23
- **Status:** Accepted

## Context

A blind review of the five READMEs against the files found sentences wider than their evidence:

- "Every published number as a test": `verify_paper_numbers.py` compares 5,058 of the 5,461 listed values and
  reports the other 403 by category, without checking them.
- "Confirmed by the cited source" did not say that 10 of the 50 cases rest on a partial match.
- "No public record allows a national rate" and "the one survey that measures the gap" go beyond the sources examined.
- "The 21 changes with no other change nearby" left out the second condition, complete windows (three
  years before; three from the year of the change), and "fell" stood for a median: 8 rose and 13 fell.
- "1 of 49 speeches using this phrase" counts statements of three kinds: ranking, frequency and record.
- The interval from −12.3% to +12.4% is for a five-point shift in a party ideology score, not for any change of party.
- `make_provenance.py --verify` printed that `manifest/SHA256SUMS.txt` diverged and still exited with 0.

## Decision

- The READMEs, the cards and the metadata say what was measured, on what, and with which condition.
- The READMEs add `shasum -a 256 -c manifest/SHA256SUMS.txt`, which fails when a file and the manifest differ. The exit
  code of `--verify` is fixed in the next version: `docs/corrections-files.tsv` records the v1.3.0 hash of
  `make_provenance.py`, so the script does not change on `main` before that.
- The terminal recording keeps the v1.3.0 seal, the one the article prints (ADR 0008), and its caption says so.
- The files that change are: the five READMEs, the card script and its SVG files, `CITATION.cff`, `codemeta.json`,
  `.zenodo.json`, this record, the ADR index and the seal files.
  No file under `data/` or `analysis/` changes.

## Alternatives

- **Keep the sentences and add a note.** Rejected: a reader sees the opening first and the note last.
- **Record the terminal again after each seal.** Rejected: the caption would be false after every later change.

## Consequences

`main` has a new seal. Version 1.3.0 and the seal printed in the article do not change.
