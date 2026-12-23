<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/banner-it-dark.svg">
  <img src="assets/brand/banner-it-light.svg" width="100%" alt="Che cosa i dati pubblici consentono di affermare: mortalità e violenza contro le persone LGBT+ in Brasile, un audit delle fonti e degli indicatori, 2010–2026">
</picture>

<h3>Lo stesso metro per i due lati del dibattito: che cosa misurano i dati pubblici brasiliani sulla violenza contro le persone LGBT+, e che cosa non riescono a misurare.</h3>

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23873858.svg)](https://doi.org/10.5281/zenodo.23873858)
[![Code: Apache-2.0](https://img.shields.io/badge/code-Apache--2.0-blue.svg)](LICENSE)
[![Data and text: CC BY 4.0](https://img.shields.io/badge/data%20%26%20text-CC%20BY%204.0-lightgrey.svg)](LICENSES/CC-BY-4.0.txt)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue.svg)](pyproject.toml)
[![pytest: 195 passing](https://img.shields.io/badge/pytest-195_passing-brightgreen.svg)](https://github.com/ulissesflores/lgbt-indicador-violencia/actions/workflows/verify.yml)
[![verify](https://github.com/ulissesflores/lgbt-indicador-violencia/actions/workflows/verify.yml/badge.svg)](https://github.com/ulissesflores/lgbt-indicador-violencia/actions/workflows/verify.yml)
[![REUSE compliant](https://img.shields.io/badge/REUSE-compliant-green.svg)](REUSE.toml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/ulissesflores/lgbt-indicador-violencia/badge)](https://scorecard.dev/viewer/?uri=github.com/ulissesflores/lgbt-indicador-violencia)
[![reproducible](https://img.shields.io/badge/reproducible-SHA--256_chain-blueviolet.svg)](output/hash-chain.md)
[![pre-registered](https://img.shields.io/badge/pre--registered-8_components-8250DF.svg)](REPRODUCIBILITY.md#pre-registrations)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ulissesflores/lgbt-indicador-violencia/blob/main/colab/replication.ipynb)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18538/badge)](https://www.bestpractices.dev/projects/18538)

[English](README.md) · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md) · **Italiano** · [עברית](README.he.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/findings-it-dark.svg">
  <img src="assets/brand/findings-it-light.svg" width="100%" alt="Quattro risultati. Indagine nazionale sulla salute del 2019: violenza fisica negli ultimi 12 mesi, 14,70% degli adulti LGB+ contro il 3,82% degli eterosessuali, rapporto aggiustato 2,82 (intervallo al 95%, da 2,16 a 3,68). Registri di morte: non danno un tasso di mortalità LGBT+, perché il certificato di morte non registra né l'orientamento sessuale né l'identità di genere. Lista del Grupo Gay da Bahia, campione del 2019: dei 160 casi campionati, per 106 è stata trovata la fonte citata e 88 corrispondevano del tutto o in parte; le fonti attestavano 74 morti violente, 50 delle quali con una vittima LGBT+ identificata; non è un tasso né un totale. Denunce alla polizia classificate come razzismo per omofobia o transfobia: 783 nel 2022, 1.633 nel 2023, 2.567 nel 2024 e 3.481 nel 2025; la stessa serie è compatibile con una violenza stabile, in aumento o in calo; registrazioni, non incidenza.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/demo/verify-dark.gif">
  <img src="assets/demo/verify-light.gif" width="100%" alt="Registrazione del terminale: make_provenance.py --verify stampa l'hash della catena della versione v1.3.0; poi run_all.py --rapido esegue i test rapidi e verifica di nuovo il sigillo">
</picture>
<p align="center"><sub>La verifica del sigillo e i test rapidi, senza rete. Script in <a href="https://github.com/charmbracelet/vhs">vhs</a> in <a href="assets/demo/">assets/demo/</a>. Registrata con il sigillo della versione v1.3.0; i commenti sono in inglese e gli script stampano in portoghese.</sub></p>

> [!IMPORTANT]
> **Risultato.** Nell'Indagine nazionale sulla salute del 2019, il 14,70% degli adulti lesbiche, gay, bisessuali o di altro orientamento
> non eterosessuale (LGB+) ha dichiarato violenza fisica nell'anno precedente, contro il 3,82% degli adulti
> eterosessuali; il rapporto aggiustato è 2,82. Il certificato di morte brasiliano non registra né l'orientamento sessuale
> né l'identità di genere, e le fonti pubbliche esaminate non hanno fornito un tasso nazionale di mortalità LGBT+. La lista
> del Grupo Gay da Bahia non è né un tasso né un totale: la fonte che cita ha sostenuto poco meno di un terzo di un
> campione casuale, e non riuscire a verificare un caso non dimostra che sia inventato. Il confronto degli omicidi dopo i
> cambi di partito del governatore è esplorativo e mostra una coincidenza, non un effetto del governo. I numeri e gli
> intervalli sono nei risultati, più sotto.

## L'articolo

*Mortalità e violenza contro le persone LGBT+ in Brasile: che cosa i dati pubblici permettono di affermare.* L'edizione
italiana uscirà con un DOI proprio; fino ad allora, l'articolo è in inglese e in portoghese:

| Edizione | File |
|---|---|
| Inglese | [`docs/paper/paper-final-en.pdf`](docs/paper/paper-final-en.pdf) · DOI [10.5281/zenodo.24487060](https://doi.org/10.5281/zenodo.24487060) |
| Portoghese (Brasile), originale | [`docs/paper/paper-final.pdf`](docs/paper/paper-final.pdf) · DOI [10.5281/zenodo.24487045](https://doi.org/10.5281/zenodo.24487045) |

Le edizioni spagnola e italiana della v1.2.0 non fanno parte di questa versione e torneranno
ciascuna con un proprio DOI. Ogni edizione attuale ha il suo DOI e
figure con etichette nella propria lingua; il codice delle figure in `figures/` mantiene le etichette in portoghese
dello studio.

## Che cosa apporta questo lavoro

1. **Un solo metro per i due lati del dibattito.** Venticinque affermazioni che circolano nel dibattito brasiliano, da
   una parte e dall'altra, sono verificate sulle stesse fonti pubbliche con un vocabolario di verdetti fisso, in cui
   "non verificabile" è una risposta e "falso" non viene mai usato per un'affermazione sulla motivazione o sulla
   mortalità. Otto componenti dell'analisi sono state preregistrate, ciascuna con la propria marca temporale e il
   proprio SHA-256.
2. **Una rianalisi dell'Indagine nazionale sulla salute del 2019.** I suoi microdati, con il disegno campionario complesso: gli adulti LGB+ dichiarano violenza fisica 3,84 volte più degli adulti
   eterosessuali senza aggiustamento e 2,82 volte dopo l'aggiustamento, e il divario resta con aggiustamenti separati
   per stato civile, coniuge in famiglia e modalità di intervista.
3. **Un audit con campione casuale del conteggio del Grupo Gay da Bahia.** 160 casi estratti dalla lista per il 2019. La
   fonte che la lista cita è stata recuperata per 106. In 50, dieci dei quali con corrispondenza parziale, ha sostenuto
   una morte violenta e una vittima LGBT+. Non riuscire a verificare un caso non dimostra che sia inventato.
4. **Numeri pubblicati come test.** Il verificatore confronta 5.058 valori elencati dell'articolo con i file di questo
   repository e riporta, per categoria, altri 403 valori che non controlla. Un hash di catena SHA-256 sigilla codice, test, dati e risultati
   derivati. I microdati ufficiali non vengono ridistribuiti: gli script di PNS, SIM, Sinan e TSE controllano lo SHA-256
   atteso di ogni download, e quello del Disque 100 controlla solo la dimensione.

## In sintesi

| | |
|---|---|
| Che cos'è | Il pacchetto di studio dell'articolo: dati derivati, codice, preregistrazioni, test e l'articolo in due edizioni |
| Periodo | 2010–2026 |
| Fonti | Indagine nazionale sulla salute del 2019 (PNS), registri di morte (SIM), notifiche sanitarie (Sinan), denunce alla polizia (Annuario del FBSP), la linea Disque 100, la lista del Grupo Gay da Bahia, dati elettorali (TSE) |
| Preregistrato | 8 componenti (Tabella B2 dell'articolo) e l'analisi del Disque 100, ciascuno con la propria marca temporale e il proprio SHA-256, in [`preregistrations/`](preregistrations/) e accanto all'analisi che fissa ([elenco](REPRODUCIBILITY.md#pre-registrations)); la rianalisi della PNS e l'estrazione dei 160 casi della lista non sono state preregistrate |
| Verificare il sigillo | Solo la libreria standard di Python; secondi |
| Ricalcolare | Python 3.12+ e [`requirements.txt`](requirements.txt); minuti |
| Non distribuito | Nomi delle vittime, PDF e testi di notizie di terzi, microdati ufficiali grezzi (privacy o licenza) |

## Installare, eseguire e verificare

```bash
python3 -m venv .venv && . .venv/bin/activate   # Python 3.12 or newer
python3 -m pip install -r requirements.txt
python3 -I make_provenance.py --verify     # SHA-256 of the sealed files and the chain hash
python3 -I run_all.py --rapido             # integrity, tests and seal (seconds)
python3 -I run_all.py                      # also recomputes the derived results in a separate copy (minutes)
shasum -a 256 -c docs/paper/SHA256SUMS.txt # the paper PDF
```

Output atteso dei due comandi di verifica (gli script stampano nel portoghese dello studio):

```text
provenance verified: <chain hash> (<n> arquivos)
...
testes: <n>/<n> passaram (2 pulados)
provenance verified: <chain hash> (<n> arquivos)
```

L'hash della catena di questa versione si trova in [`output/hash-chain.md`](output/hash-chain.md). Che cosa può e che
cosa non può essere rieseguito, e perché, è indicato in [`REPRODUCIBILITY.md`](REPRODUCIBILITY.md).

Senza installare nulla: [`colab/replication.ipynb`](colab/replication.ipynb) ([apri in
Colab](https://colab.research.google.com/github/ulissesflores/lgbt-indicador-violencia/blob/main/colab/replication.ipynb))
clona questo repository, verifica il sigillo, esegue `run_all.py` e confronta i 5.058 valori elencati con i file
che li contengono; facoltativamente scarica dall'IBGE i microdati della PNS 2019 e riesegue cinque script che li leggono.

## Risultati

Otto delle venticinque affermazioni verificate nell'articolo (Tabella 2 dell'edizione in inglese), condensate dal suo testo. I
quattro numeri principali sono disegnati nelle schede in cima a questa pagina.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/results-it-dark.svg">
  <img src="assets/brand/results-it-light.svg" width="100%" alt="Indagine nazionale sulla salute del 2019, violenza dichiarata negli ultimi 12 mesi per tipo: fisica 14,70% degli adulti LGB+ contro 3,82% degli eterosessuali; sessuale 4,86% contro 0,68%; psicologica 40,03% contro 16,73%">
</picture>

| Affermazione nel dibattito | Che cosa mostrano i dati | Che cosa non mostrano |
|---|---|---|
| Gli adulti LGB+ dichiarano più violenza fisica degli adulti eterosessuali | 14,70% contro 3,82% in 12 mesi, rapporto aggiustato 2,82 (intervallo al 95%, da 2,16 a 3,68) | Il movente; l'articolo analizza a parte il tipo di aggressore |
| Dichiarano anche più violenza sessuale e psicologica | Sessuale 4,86% contro 0,68%; psicologica 40,03% contro 16,73% | Il movente; le persone trans non sono identificate |
| Le denunce alla polizia di omofobia e transfobia sono esplose, quindi la violenza è esplosa | Le denunce sono passate da 783 (2022) a 3.481 (2025), e la stessa serie è compatibile con una violenza stabile, in aumento o in calo | Che la violenza sia rimasta stabile |
| Le persone LGBT+ muoiono di più in Brasile | Il certificato di morte non registra né l'orientamento sessuale né l'identità di genere, quindi i registri di morte non danno un tasso nazionale | Che muoiano nella stessa proporzione |
| Le persone LGB+ muoiono di più fuori dal Brasile | In Inghilterra e Galles, chi si è dichiarato LGB+ nel Censimento ha avuto una mortalità per tutte le cause superiore del 31% (rapporto 1,31) | Non è omicidio, e non vale per il Brasile |
| Le cifre del Grupo Gay da Bahia sono inventate | In 50 dei 160 casi campionati a caso del 2019, la fonte citata sosteneva una morte violenta e una vittima LGBT+ (48 da notizie; dieci con corrispondenza parziale) | Che la lista sia completa |
| Un governo di destra (o di sinistra) cambia i livelli di omicidio | Non è stata rilevata un'associazione tra uno spostamento di cinque punti nella scala ideologica del partito del governatore e l'omicidio complessivo (intervallo al 95%, da −12,3% a +12,4%). Esplorativo: dopo 67 cambi di partito e di punteggio ideologico negli stati e nel Distretto Federale, il tasso di omicidi in rapporto a quello del Brasile è variato del −0,7% (mediana), contro il +4,6% in un riferimento ricampionato senza un cambio di questo tipo; nei 21 senza un altro cambio vicino e con finestre complete (tre anni prima; tre a partire dall'anno del cambio), la mediana è stata −10,2%, contro +6,7% nello stesso tipo di riferimento | Che il governo sia irrilevante |
| Il Brasile è il paese che uccide più persone LGBT+ | La ricerca ha trovato solo confronti di morti segnalate di persone trans, senza una copertura comune tra i paesi; di 49 interventi in Parlamento con questa affermazione o una simile sulle morti LGBT+, uno ha citato una fonte primaria secondo la regola letterale di codifica | Che il Brasile uccida poco |

Dove si trova ciascun risultato nel repository, file per file:
[`docs/reproducibility-and-result-locations.md`](docs/reproducibility-and-result-locations.md).

## Che cosa si afferma e che cosa no

| Si afferma | Non si afferma |
|---|---|
| Gli adulti LGB+ dichiarano più violenza fisica, sessuale e psicologica degli adulti eterosessuali (2019) | Che questo divario misuri discriminazione o stile di vita: i dati non distinguono le due cose |
| Le fonti pubbliche esaminate non hanno fornito un tasso nazionale di mortalità LGBT+ | Che le persone LGBT+ vengano o non vengano uccise più spesso di altre |
| Denunce alla polizia, segnalazioni alla linea telefonica e notifiche misurano la registrazione | Che la violenza contro le persone LGBT+ sia aumentata o diminuita sotto un qualsiasi governo |
| Nei 21 cambi di partito del governatore e di punteggio ideologico senza un altro cambio vicino e con finestre complete, negli stati e nel Distretto Federale, la variazione mediana del tasso di omicidi rispetto a quello nazionale è stata del −10,2% (8 in aumento, 13 in calo), contro +6,7% in un riferimento ricampionato senza un cambio di questo tipo; confronto esplorativo | Che questa differenza sia un effetto del governo |
| 50 dei 160 casi campionati dalla lista del 2019 (31,3%) sono stati sostenuti dalla fonte che la lista stessa cita | Che la lista sia completa, o che sia inventata |

## Integrità

[`output/hash-chain.md`](output/hash-chain.md) contiene un unico hash di catena SHA-256 sui file sigillati: codice,
test, dati, preregistrazioni e risultati derivati. Per confrontare i file con esso:

```bash
python3 -I make_provenance.py --verify
shasum -a 256 -c manifest/SHA256SUMS.txt
```

Il primo comando richiede solo la libreria standard; il secondo controlla il manifesto, che il primo può segnalare come
divergente pur uscendo con 0. Quattro cartelle restano fuori dal sigillo per costruzione, oltre ai due file che ne contengono il risultato: `docs/paper/`, verificata
dal proprio [`SHA256SUMS.txt`](docs/paper/SHA256SUMS.txt); `assets/demo/`, la cui registrazione mostra l'hash della
catena ed è fatta dopo il sigillo; `runs/`, il registro dell'esecuzione sigillata; e `timestamps/`, le marche
temporali del sigillo.

Tre verifiche usano strumenti o servizi esterni a questo progetto. I file del sigillo del commit `e68396f` hanno una marca
temporale in Bitcoin (OpenTimestamps) e di un'autorità RFC 3161 ([`timestamps/`](timestamps/README.md)). Nei
push su `main` che superano le verifiche obbligatorie, GitHub Actions firma un'attestazione di provenienza della build dei file del sigillo
(`gh attestation verify manifest/SHA256SUMS.txt -R ulissesflores/lgbt-indicador-violencia`). La licenza di ogni file è in
formato leggibile da macchina in [`REUSE.toml`](REUSE.toml) ed è verificata da `reuse lint` nello stesso workflow.

## Che cosa contiene questo repository

| Cartella o file | Contenuto |
|---|---|
| `data/` | Dati derivati e il codice che li produce: rianalisi dell'indagine (`pns/`), tassi di mortalità (`sim/`), notifiche di violenza (`sinan/`), denunce alla polizia (`anuario/`), la linea telefonica Disque 100 (`disque100/`), il panel dei governatori (`painel/`, `presidencia/`, `exposicao/`) |
| `analysis/` | Le altre analisi su cui si basa l'articolo: audit della lista del Grupo Gay da Bahia (`ggb-audit/`, `ggb-series/`, `counterpoint/`), potenza e costo dell'indagine (`survey-cost/`), simulazione di identificabilità (`simulation/`), discorso pubblico (`discourse/`), verifiche di robustezza (`robustness/`), punteggi di ideologia (`ideology/`), letteratura (`literature/`, `full-text/`) |
| `figures/` | Codice e dati di ogni figura (`make_figures.py`, `fontes/` con i valori rappresentati) e le figure dell'articolo (`article/`) |
| `preregistrations/` | Preregistrazioni con le relative marche temporali e SHA-256, come citate nell'articolo |
| `timestamps/` | Marche temporali indipendenti delle preregistrazioni e del sigillo (OpenTimestamps e RFC 3161), con i comandi per verificarle |
| `sources/` | Copie delle fonti pubbliche usate dagli script (`public/`), i registri delle fonti (`ledgers/`) e i quartili delle riviste |
| `manifest/` | Manifesto delle fonti (URL, data di accesso e, quando un file è stato salvato, SHA-256), inventario pubblico e i checksum del sigillo |
| `docs/` | Riproducibilità e posizione di ciascun risultato (`reproducibility-and-result-locations.md`), uso di modelli linguistici (`language-model-use.md`) e correzioni (`corrections.md`), in inglese e in portoghese (`.pt-BR.md`); l'articolo (`paper/`) |
| `assets/` | L'arte di questo README, disegnata da codice a partire dai dati sigillati (`brand/make_brand.py`), il marchio del laboratorio e la registrazione del terminale con i suoi script vhs (`demo/`) |
| `tests/` | Test che confrontano numeri pubblicati con i file che li contengono |
| `scripts/` | Download dei microdati ufficiali, l'esecutore della riproduzione e gli audit |
| `colab/` | Il notebook di replica: il sigillo, `run_all.py` e la verifica dei numeri, in Google Colab, senza installazione locale |
| `run_all.py`, `make_provenance.py`, `output/` | Verifica di integrità, ricalcolo e la catena SHA-256 |

L'inventario pubblico (`manifest/INVENTARIO-PUBLICO.md`) conta 1022 identificatori provenienti da 20 registri e 182 script. Codice, commenti e colonne dei
dati mantengono il portoghese originale dello studio.

## Autore

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/lab-lockup-dark.png">
  <img src="assets/brand/lab-lockup-light.png" width="300" alt="Codex Hash Research Laboratory">
</picture>

**Carlos Ulisses Flores** — CTO e ricercatore capo, Codex Hash Research Laboratory; studente magistrale in Intelligenza
Artificiale, American Global Tech University.

[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--6034--7765-a6ce39.svg)](https://orcid.org/0000-0002-6034-7765)
[![Website](https://img.shields.io/badge/web-ulissesflores.com-black.svg)](https://ulissesflores.com) ·
[Pagina di questo repository](https://ulissesflores.com/it/repositorios/lgbt-indicador-violencia)
[![Lattes](https://img.shields.io/badge/Lattes-6905246706890561-blue.svg)](https://lattes.cnpq.br/6905246706890561)

Come sono stati usati i modelli linguistici, e dove non lo sono stati, è in
[`docs/language-model-use.md`](docs/language-model-use.md).

## Citazione

Citare il DOI qui sotto per fare riferimento allo studio; rimanda sempre alla versione più recente. Ogni versione e ogni
edizione dell'articolo ha inoltre un proprio DOI su Zenodo.

```bibtex
@dataset{flores_lgbt_indicador_violencia,
  author    = {Flores, Carlos Ulisses},
  title     = {Mortality and violence against LGBT+ people in Brazil: what public data allow us to claim --- an audit of sources and indicators, 2010--2026},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.23873858},
  url       = {https://doi.org/10.5281/zenodo.23873858}
}
```

Il pulsante "Cite this repository" di GitHub legge [`CITATION.cff`](CITATION.cff).

## Licenza

Codice: Apache-2.0 ([`LICENSE`](LICENSE), [`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt)). Dati derivati, testo e
figure: CC BY 4.0 ([`LICENSES/CC-BY-4.0.txt`](LICENSES/CC-BY-4.0.txt)). Il marchio del Codex Hash Research Laboratory
(`assets/brand/lab-lockup-*.png`) non è coperto da nessuna delle due licenze. I microdati ufficiali di IBGE, DATASUS e
TSE mantengono i propri termini e non vengono ridistribuiti. Vedi [`NOTICE`](NOTICE). La licenza di ogni file,
compresi i dati e i certificati di terzi, è in [`REUSE.toml`](REUSE.toml).

## Riferimenti di ancoraggio

Le opere rispetto alle quali è costruito questo pacchetto: il problema dell'indicatore che mette alla prova, le fonti
ufficiali che verifica e i conteggi della società civile che legge. L'elenco completo è nell'articolo.

- Campbell, D. T. (1979). Assessing the impact of planned social change. *Evaluation and Program Planning*, 2(1), 67–90. Reprinted in *Journal of MultiDisciplinary Evaluation*, 7(15), 3–43, 2011. https://doi.org/10.56645/jmde.v7i15.297
- Grupo Gay da Bahia. (2020). *Mortes violentas de LGBT+ no Brasil, 2019: Relatório do Grupo Gay da Bahia*. https://grupogaydabahia.com.br/wp-content/uploads/bsk-pdf-manager/2024/02/relatorio-2019.pdf
- Instituto Brasileiro de Geografia e Estatística. (2022). *Pesquisa Nacional de Saúde 2019: Orientação sexual autoidentificada da população adulta*. https://biblioteca.ibge.gov.br/visualizacao/livros/liv101934.pdf
- Instituto de Pesquisa Econômica Aplicada & Fórum Brasileiro de Segurança Pública. (2025). *Atlas da Violência 2025*. https://repositorio.ipea.gov.br/handle/11058/17165
- Fórum Brasileiro de Segurança Pública. (2025). *Anuário Brasileiro de Segurança Pública 2025*. https://forumseguranca.org.br/wp-content/uploads/2025/07/anuario-2025.pdf
- Benevides, B. G. (2026). *Dossiê: Assassinatos e violências contra travestis e transexuais brasileiras em 2025*. Associação Nacional de Travestis e Transexuais. https://antrabrasil.org/wp-content/uploads/2026/01/dossie-antra-2026.pdf

---

Edizioni precedenti e correzioni: [`docs/corrections.md`](docs/corrections.md).
