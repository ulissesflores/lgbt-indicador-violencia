<!--
SPDX-License-Identifier: CC-BY-4.0
SPDX-FileCopyrightText: 2026 Carlos Ulisses Flores (Codex Hash Ltda.)
-->

# Contribuir

[English](../../CONTRIBUTING.md) · **Português (Brasil)** · [Español](CONTRIBUTING.es.md) · [Italiano](CONTRIBUTING.it.md) · [עברית](CONTRIBUTING.he.md)

Este repositório é o pacote de estudo de um artigo publicado. A contribuição mais útil é uma verificação: um número que
não confere, uma leitura que os dados não sustentam, uma fonte que diz outra coisa. Toda alteração após a publicação
vira uma correção datada ([ADR 0005](../adr/0005-corrections-as-dated-errata-not-rewritten-tags.md)).

## Relate um erro em um número ou em uma leitura

Abra uma issue com:

- o número ou a frase, e onde está (edição e seção do artigo, ou arquivo e linha);
- o arquivo deste repositório que o produziu (onde fica cada resultado:
  [`docs/reproducibility-and-result-locations.md`](../reproducibility-and-result-locations.md));
- o que você esperava e o comando que executou.

Se o erro for confirmado, ele é registrado em [`docs/corrections.md`](../corrections.md) com o que estava errado, por
que importa, o que não mudou e a correção, e o teste que garante que o valor permaneça inalterado é atualizado.

Problemas de privacidade não são issues: veja [`SECURITY.md`](../../SECURITY.md).

## Verifique sua cópia antes de relatar

```bash
python3 -I make_provenance.py --verify   # your files are the published files
python3 -I run_all.py --rapido           # integrity, tests and seal (seconds)
python3 -I run_all.py                    # also recomputes the derived results (minutes)
```

O que pode e o que não pode ser reexecutado está em [`REPRODUCIBILITY.md`](../../REPRODUCIBILITY.md).

## Pull requests

São bem-vindos para a documentação, as traduções dos READMEs por falantes nativos e o código de infraestrutura
(`run_all.py`, `make_provenance.py`, `scripts/`). Antes de abrir um:

- `ruff check` e `ruff format --check` passam, e `interrogate` se mantém em 100% no código de infraestrutura
  (configuração em `pyproject.toml`);
- `python3 -m pytest -q` passa (os testes leem apenas os dados derivados distribuídos). `run_all.py` para na
  verificação de integridade após qualquer edição, intencionalmente: o selo é refeito uma vez por versão pelo autor;
- funcionalidade nova (um script, uma verificação, uma análise) vem com um teste em `tests/`, adicionado no mesmo pull request;
- código, comentários e colunas de dados mantêm o português do estudo
  ([ADR 0006](../adr/0006-code-and-data-in-portuguese-documentation-in-english.md)).

Não são aceitos: alterações nos pré-registros (eles são travados por hash,
[ADR 0003](../adr/0003-pre-registrations-kept-byte-for-byte-and-locked-by-hash.md)), dados nominais de qualquer tipo e
microdados oficiais brutos ([ADR 0002](../adr/0002-official-microdata-and-nominal-data-are-not-redistributed.md)).

As contribuições são licenciadas nos termos de [`NOTICE`](../../NOTICE): Apache-2.0 para o código, CC BY 4.0 para dados e texto.

A participação é regida pelo [Código de Conduta](../../CODE_OF_CONDUCT.md).
