<!--
SPDX-License-Identifier: CC-BY-4.0
SPDX-FileCopyrightText: 2026 Carlos Ulisses Flores (Codex Hash Ltda.)
-->

# Contribuir

[English](../../CONTRIBUTING.md) · [Português (Brasil)](CONTRIBUTING.pt-BR.md) · **Español** · [Italiano](CONTRIBUTING.it.md) · [עברית](CONTRIBUTING.he.md)

Este repositorio es el paquete de estudio de un artículo publicado. La contribución más útil es una verificación: un
número que no coincide, una lectura que los datos no respaldan, una fuente que dice otra cosa. Todo cambio posterior a la
publicación se convierte en una corrección fechada ([ADR 0005](../adr/0005-corrections-as-dated-errata-not-rewritten-tags.md)).

## Informa de un error en un número o en una lectura

Abre un issue con:

- el número o la frase, y dónde está (edición y sección del artículo, o archivo y línea);
- el archivo de este repositorio que lo produjo (dónde está cada resultado:
  [`docs/reproducibility-and-result-locations.md`](../reproducibility-and-result-locations.md));
- lo que esperabas y el comando que ejecutaste.

Si el error se confirma, se registra en [`docs/corrections.md`](../corrections.md) con lo que estaba mal, por qué
importa, lo que no cambió y la corrección, y se actualiza la prueba que fija el número.

Los problemas de privacidad no son issues: consulta [`SECURITY.md`](../../SECURITY.md).

## Verifica tu copia antes de informar

```bash
python3 -I make_provenance.py --verify   # your files are the published files
python3 -I run_all.py --rapido           # integrity, tests and seal (seconds)
python3 -I run_all.py                    # also recomputes the derived results (minutes)
```

Lo que se puede y lo que no se puede volver a ejecutar está en [`REPRODUCIBILITY.md`](../../REPRODUCIBILITY.md).

## Pull requests

Son bienvenidos para la documentación, las traducciones de los README por hablantes nativos y el código de
infraestructura (`run_all.py`, `make_provenance.py`, `scripts/`). Antes de abrir uno:

- `ruff check` y `ruff format --check` pasan, e `interrogate` se mantiene en 100% en el código de infraestructura
  (configuración en `pyproject.toml`);
- `python3 -m pytest -q` pasa (las pruebas leen solo los datos derivados distribuidos). `run_all.py` se detiene en la
  verificación de integridad tras cualquier edición, por diseño: el autor rehace el sello una vez por versión;
- una funcionalidad nueva (un script, una verificación, un análisis) llega con una prueba en `tests/`, añadida en el mismo pull request;
- el código, los comentarios y las columnas de datos mantienen el portugués del estudio
  ([ADR 0006](../adr/0006-code-and-data-in-portuguese-documentation-in-english.md)).

No se aceptan: cambios en los preregistros (están fijados por hash,
[ADR 0003](../adr/0003-pre-registrations-kept-byte-for-byte-and-locked-by-hash.md)), datos nominativos de ningún tipo ni
microdatos oficiales en bruto ([ADR 0002](../adr/0002-official-microdata-and-nominal-data-are-not-redistributed.md)).

Las contribuciones se licencian en los términos de [`NOTICE`](../../NOTICE): Apache-2.0 para el código, CC BY 4.0 para los datos y el texto.

La participación se rige por el [Código de Conducta](../../CODE_OF_CONDUCT.md).
