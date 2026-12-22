<!--
SPDX-License-Identifier: CC-BY-4.0
SPDX-FileCopyrightText: 2026 Carlos Ulisses Flores (Codex Hash Ltda.)
-->

# Contribuire

[English](../../CONTRIBUTING.md) · [Português (Brasil)](CONTRIBUTING.pt-BR.md) · [Español](CONTRIBUTING.es.md) · **Italiano** · [עברית](CONTRIBUTING.he.md)

Questo repository è il pacchetto di studio di un articolo pubblicato. Il contributo più utile è una verifica: un numero
che non corrisponde, una lettura che i dati non supportano, una fonte che dice altro. Ogni modifica successiva alla
pubblicazione diventa una correzione datata ([ADR 0005](../adr/0005-corrections-as-dated-errata-not-rewritten-tags.md)).

## Segnala un errore in un numero o in una lettura

Apri una issue con:

- il numero o la frase, e dove si trova (edizione e sezione dell'articolo, oppure file e riga);
- il file di questo repository che lo ha prodotto (dove si trova ciascun risultato:
  [`docs/reproducibility-and-result-locations.md`](../reproducibility-and-result-locations.md));
- ciò che ti aspettavi e il comando che hai eseguito.

Se l'errore è confermato, viene registrato in [`docs/corrections.md`](../corrections.md) con ciò che era sbagliato,
perché è importante, ciò che non è cambiato e la correzione, e il test che verifica che il valore rimanga invariato viene aggiornato.

I problemi di privacy non sono issue: vedi [`SECURITY.md`](../../SECURITY.md).

## Controlla la tua copia prima di segnalare

```bash
python3 -I make_provenance.py --verify   # your files are the published files
python3 -I run_all.py --rapido           # integrity, tests and seal (seconds)
python3 -I run_all.py                    # also recomputes the derived results (minutes)
```

Ciò che si può e ciò che non si può rieseguire è descritto in [`REPRODUCIBILITY.md`](../../REPRODUCIBILITY.md).

## Pull request

Sono benvenute per la documentazione, le traduzioni dei README da parte di madrelingua e il codice di infrastruttura
(`run_all.py`, `make_provenance.py`, `scripts/`). Prima di aprirne una:

- `ruff check` e `ruff format --check` passano, e `interrogate` resta al 100% sul codice di infrastruttura
  (configurazione in `pyproject.toml`);
- `python3 -m pytest -q` passa (i test leggono solo i dati derivati distribuiti). `run_all.py` si ferma al controllo di
  integrità dopo qualsiasi modifica, per scelta progettuale: il sigillo viene ricostruito una volta per versione
  dall'autore;
- una funzionalità nuova (uno script, un controllo, un'analisi) arriva con un test in `tests/`, aggiunto nella stessa pull request;
- codice, commenti e colonne dei dati mantengono il portoghese dello studio
  ([ADR 0006](../adr/0006-code-and-data-in-portuguese-documentation-in-english.md)).

Non sono accettati: modifiche alle pre-registrazioni (sono bloccate tramite hash,
[ADR 0003](../adr/0003-pre-registrations-kept-byte-for-byte-and-locked-by-hash.md)), dati nominativi di qualsiasi tipo e
microdati ufficiali grezzi ([ADR 0002](../adr/0002-official-microdata-and-nominal-data-are-not-redistributed.md)).

I contributi sono rilasciati con le condizioni indicate in [`NOTICE`](../../NOTICE): Apache-2.0 per il codice, CC BY 4.0 per dati e testo.

La partecipazione è regolata dal [Codice di Condotta](../../CODE_OF_CONDUCT.md).
