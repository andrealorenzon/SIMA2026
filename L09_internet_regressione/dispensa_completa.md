# L9 — Dati da internet e una regressione

[![Apri in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/andrealorenzon/SIMA2026/blob/main/lezioni/L09_internet_regressione/L09_task.ipynb)

## Cosa sai fare dopo questa lezione

- Caricare dati pubblicati online, direttamente dall'indirizzo web
- Capire cosa rappresenta ogni riga di un dataset che non hai preparato tu
- Leggere un CSV all'italiana (punto e virgola, virgola decimale)
- Chiedere dati a un'API con una richiesta GET o POST e leggerne la risposta
- Stimare una regressione lineare e leggerne i risultati principali

## Dati da internet

Molti enti pubblicano dati scaricabili: [Our World in Data](https://ourworldindata.org/), Eurostat, ISTAT, Banca d'Italia, World Bank, OCSE. Se il file è online, `read_csv` e `read_excel` accettano direttamente l'indirizzo:

```python
url = "https://raw.githubusercontent.com/owid/co2-data/master/owid-co2-data.csv"
co2 = pd.read_csv(url)
```

**CSV** (valori separati da virgola) è il formato più diffuso per i dati pubblici: un file di testo, una riga per osservazione.

**I CSV all'italiana.** In Italia la virgola serve per i decimali, quindi molti file (ISTAT, Banca d'Italia, molti software in italiano) separano le colonne con il **punto e virgola** e scrivono `1.234,5`. Va detto a pandas:

```python
dati = pd.read_csv("file.csv", sep=";", decimal=",", thousands=".")
```

Se dopo la lettura vedi **una sola colonna** con dentro tutto, il separatore è sbagliato. Se i numeri risultano di tipo testo (`object`), sono sbagliati i decimali. Se compaiono caratteri strani al posto delle lettere accentate, prova `encoding="latin-1"`.

Vantaggio: rilanci il notebook e hai i dati aggiornati. Rischio: i dati cambiano, e con loro i tuoi risultati. Annota **quando** li hai scaricati, o salvane una copia.

## Prima di analizzare: cosa rappresenta una riga?

Ogni dataset serio ha una **descrizione delle colonne** (codebook): unità di misura, fonte, definizioni. Leggila prima di usare i dati. E chiediti sempre: cosa rappresenta una riga? Un paese in un anno? O anche un continente, un gruppo di paesi, il mondo intero?

Sono le stesse domande della L2, su dati che non hai preparato tu.

## Le API: dati su richiesta

Un'**API** è un sito fatto per essere interrogato da un programma invece che da una persona. Le chiedi un dato con una **richiesta**, e lei risponde.

```
https://api.frankfurter.dev   /v1/latest   ?from=EUR&to=USD
        indirizzo              endpoint       parametri
```

- **GET** chiede un dato: i parametri stanno nell'indirizzo. È quello che fa il browser, e anche `read_csv(url)`.
- **POST** manda dati da elaborare (un modulo, una domanda a Gemini): viaggiano nel corpo della richiesta, non nell'indirizzo.

La risposta ha un **codice di stato** (`200` tutto bene, `404` indirizzo sbagliato, `429` troppe richieste) e un contenuto, quasi sempre in formato **JSON**: dizionari dentro dizionari.

```python
import requests

r = requests.get("https://api.coinbase.com/v2/prices/BTC-EUR/spot", timeout=10)
print(r.status_code)                       # 200
prezzo = float(r.json()["data"]["amount"]) # il JSON arriva come testo: serve float()
```

Se l'API risponde con un CSV, come quella della Banca centrale europea, si passa il testo della risposta a `read_csv` tramite `io.StringIO`:

```python
import io

url = "https://data-api.ecb.europa.eu/service/data/EXR/D.USD.EUR.SP00.A"
parametri = {"format": "csvdata", "startPeriod": "2025-01-01"}
r = requests.get(url, params=parametri, timeout=10)
print(r.url)        # requests ha aggiunto i parametri all'indirizzo
cambio = pd.read_csv(io.StringIO(r.text))
```

Come si costruisce l'indirizzo (dataset `EXR`, chiave `D.USD.EUR.SP00.A`, parametri) lo spiega la [documentazione dell'API della BCE](https://data.ecb.europa.eu/help/api/data), con molti [esempi pronti](https://data.ecb.europa.eu/help/api/data-examples). Nel notebook c'è una guida passo passo.

Molte API chiedono una **chiave** personale: è come una password, non va mai scritta in un notebook condiviso. Il codice delle demo è in fondo al notebook della lezione.

## Una regressione

Una **regressione lineare** (OLS, minimi quadrati) cerca la retta che descrive meglio come una variabile cambia al variare di un'altra. Con la libreria `statsmodels` si scrive come una formula:

```python
import statsmodels.formula.api as smf

modello = smf.ols("fatturato ~ addetti", data=df).fit()
print(modello.summary())
```

- `"y ~ x"` si legge "y in funzione di x";
- `"y ~ x + z"` aggiunge una variabile;
- `"np.log(y) ~ np.log(x)"` usa i logaritmi (serve `import numpy as np`).

Il riepilogo è lungo. Per ora bastano tre numeri:

| Cosa | Dove | Come si legge |
|---|---|---|
| coefficiente | `modello.params` | di quanto cambia y, in media, quando x aumenta di 1 (nelle unità di misura di x e y) |
| $R^2$ | `modello.rsquared` | quota della variabilità di y descritta dal modello, tra 0 e 1 |
| osservazioni | `modello.nobs` | su quante righe è stata stimata |

In una regressione **log-log** il coefficiente è un'**elasticità**: di quanti punti percentuali cambia y quando x cresce dell'1%.

**Attenzione alle osservazioni.** Le righe con anche un solo valore mancante nelle variabili usate vengono escluse **in silenzio**. Ogni volta che riporti una regressione, riporta su quante osservazioni è stata stimata.

**Associazione, non causa.** Una regressione dice che due variabili si muovono insieme, non che una causa l'altra. Per parlare di cause servono disegni di ricerca appositi: è il mestiere dei corsi di econometria.

## Cosa abbiamo trovato

*I numeri sui dati di Our World in Data si riferiscono alla versione scaricata a ottobre 2026: se il dataset viene aggiornato possono cambiare leggermente.*

**Il mondo contato sei volte.** Sommando la colonna `co2` per il 2022 si ottengono circa 240.000 milioni di tonnellate, contro le circa 37.500 della riga `World`. La colonna `country` contiene anche **aggregati** (continenti, Unione europea, gruppi di reddito, il mondo intero), quindi gli stessi paesi vengono contati più volte. Gli aggregati non hanno `iso_code`: filtrando le righe con `iso_code` presente restano circa 218 paesi, che sommano circa 36.500 milioni di tonnellate. La differenza residua sono le emissioni di aviazione e navigazione internazionali, che non appartengono a nessun paese.

**La regressione fatturato ~ addetti.**
- Coefficiente di `addetti`: circa 140. Ogni addetto in più è associato, in media, a circa 140 mila euro di fatturato in più (il fatturato è in migliaia di euro).
- R²: circa 0,73.
- Osservazioni: 2.375, non 2.500. Le righe con fatturato o addetti mancanti sono escluse in silenzio.

**Aggiungendo la spesa in R&S (bonus B1)** il coefficiente degli addetti scende a circa 116 e le osservazioni a 2.255 (ora basta che manchi uno di tre valori). Parte dell'associazione attribuita agli addetti era legata alla spesa in R&S. Attenzione: i due modelli sono stimati su campioni diversi.

**Associazione, non causa.** La regressione non dice che assumendo una persona un'impresa fattura 140 mila euro in più: dice che, tra imprese diverse, più addetti vanno insieme a più fatturato.

**Bonus: l'elasticità.** Tra i paesi, la regressione log-log della CO₂ pro capite sul PIL pro capite dà un coefficiente di circa 1 (su circa 164 paesi con il PIL disponibile): a un PIL pro capite più alto dell'1% corrispondono emissioni pro capite più alte di circa l'1%.

## Compito a casa

- **Obbligatorio prima della L11:** con il vostro gruppo da 3, scegliete la domanda e i dati per il mini-progetto finale e mandateli al docente in due righe. Alla L11 li controlliamo insieme.

## Per approfondire

- [Our World in Data – dati su CO₂ ed energia](https://github.com/owid/co2-data): il dataset e la descrizione delle colonne
- [Documentazione di statsmodels](https://www.statsmodels.org/stable/example_formulas.html): regressioni con le formule
- [QuantEcon – Pandas for Panel Data](https://python-programming.quantecon.org/pandas_panel.html): facoltativo
