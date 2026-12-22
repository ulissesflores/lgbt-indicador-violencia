<!--
SPDX-License-Identifier: CC-BY-4.0
SPDX-FileCopyrightText: 2026 Carlos Ulisses Flores (Codex Hash Ltda.)
-->

# 10. Open static-analysis alerts in frozen scripts, and the informational lint job

- Status: accepted
- Date: 2026-12-22

## Context

CodeQL reports five `py/bad-tag-filter` alerts (high): the regular expressions `<script.*?</script>` and
`<style.*?</style>` do not match an upper-case tag or a closing tag with a space (`</script >`). They sit in five scripts
that read saved web pages and turn them into plain text before counting or quoting it:

- `data/scripts/governadores_parse.py` (27 saved Wikipedia pages);
- `analysis/survey-cost/custos_fontes.py` and `analysis/discourse/governos/scripts/build_paises.py` (their SHA-256 is
  recorded in `paper_numbers.json` for the numbers the article prints);
- `analysis/literature/scripts/check_quotes.py` and `analysis/discourse/governos/scripts/build_brasil.py` (quote checks
  against saved pages).

The pages are not distributed (ADR 0002), `run_all.py` does not run these scripts, and the files they write are frozen
evidence ([`REPRODUCIBILITY.md`](../../REPRODUCIBILITY.md), "Two seals"). The `lint-pesquisa` job of `verify.yml` lists
434 ruff findings (E, F, W, B) in 91 research scripts; 32 of those scripts (152 findings) have their SHA-256
recorded in `paper_numbers.json`.

## Decision

1. The five scripts are not edited. Their output cannot be regenerated here, so a changed expression could not be shown
   to give the same bytes, and two of them are hash-fixed by the article's number map.
2. The alerts do not describe a vulnerability: the expressions strip markup from pages the author saved, to count words;
   no HTML is written out, trusted or executed, so a tag that slips through changes a count at worst. They are to be dismissed on GitHub with this
   reason, not hidden in the code.
3. `lint-pesquisa` keeps `--exit-zero` (the job is a list, not a gate) and loses `continue-on-error: true`: that flag
   added nothing to `--exit-zero` except hiding a failure of the tool itself. The 434 findings stay open and are counted
   here; the strict `lint` job (ruff, ruff format, interrogate) covers the infrastructure code and blocks.
4. `SECURITY.md` names the private vulnerability report of the repository, and the README section that holds the install
   and run commands says so in its title.

## Alternatives considered

- Fix the five expressions (`re.IGNORECASE`, `</script\s*>`) and re-seal: rejected for now. It is the right change if the
  saved pages are ever regenerated and the outputs are compared byte for byte.
- Fix the 434 findings: rejected. Most are unused imports and unused loop variables in scripts whose bytes are recorded
  in the seal and, for 32 of them, in the article's number map; fixing them was not shown to leave a result unchanged.

## Consequences

- Five high code-scanning alerts stay open until they are dismissed with the reason in point 2.
- A new script in the research folders adds findings to the list; the list is not a gate.
- The seal of `main` changes (previous chain hash began with `7befd4a9`, 785 files); the seal of version 1.3.0 stays in
  `timestamps/seal-v1.3.0.json`.
