## What changes, and why

<!-- Two or three lines. Link the issue if there is one. -->

## Checks

- [ ] `python3 -I make_provenance.py --verify`
- [ ] `python3 -I run_all.py --rapido`
- [ ] `python3 -m pytest -q`
- [ ] `ruff check . && ruff format --check .`
- [ ] I did not edit a pre-registration (`preregistrations/`) and added no nominal data or raw official microdata
- [ ] A number, a claim or a behaviour changed: the test that locks it changed too
- [ ] New functionality has a test in `tests/`, added in this pull request
- [ ] No secret, token, personal path or e-mail address in the diff

By contributing you agree that your contribution is licensed under the terms in `NOTICE`.
