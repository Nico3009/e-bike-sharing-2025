# E-bike sharing a Polignano a Mare · 2025

**Italiano** · [English](README.md)

**Dove controllare per prima la disponibilità di biciclette?** Partirei da Lama Monachile prima delle 14 nei weekend estivi. La simulazione suggerisce dove fare una prova. Per stabilire se mancano bici occorre registrare anche le richieste rimaste senza risposta.

| Noleggi simulati | Media al giorno | Durata media | Ricavi lordi simulati |
| ---: | ---: | ---: | ---: |
| 20.548 | 56,3 | 54,1 min | 237.840,22 € |

[Notebook con risultati](E_Bike_Sharing_2025.ipynb) · [Dati mensili](monthly_2025.csv) · [Apri in Colab](https://colab.research.google.com/github/Nico3009/e-bike-sharing-2025/blob/main/E_Bike_Sharing_2025.ipynb)

Le zone sono reali. Noleggi, postazioni e tariffe sono ipotetici. Il modello incorpora già stagionalità, orari e preferenze di zona.

## Noleggi mensili

![Noleggi mensili](season.png)

Agosto raggiunge 3.406 partenze, circa 110 al giorno. Da giugno ad agosto si concentra il 43,5% delle corse. In un progetto pilota confronterei la disponibilità estiva con quella di settembre.

## Giorni della settimana

![Giorni della settimana](week.png)

Sabato e domenica si registrano in media 65,5 partenze al giorno contro 52,6 nei feriali. Le medie tengono conto del diverso numero di giorni. Il vantaggio del weekend riflette il moltiplicatore del simulatore.

## Zone di partenza

![Zone di partenza](zones.png)

Lama Monachile e Centro storico sommano 11.495 partenze (55,9%). Sono le prime zone in cui misurerei le richieste insoddisfatte. La quota di partenze da sola non indica quante bici assegnare.

## Zona e ora

![Zona e ora](hours.png)

Il massimo è a Lama Monachile dalle 14 alle 14.59, con 773 partenze nell’intero anno. Prima delle 14 controllerei bici cariche e restituzioni. Il totale annuale non misura l’uso simultaneo.

## Durata delle corse

![Durata delle corse](duration.png)

La mediana è 48 minuti. Le corse lunghe alzano la media a 54,1 minuti. Userei la mediana per descrivere una corsa tipica e la media per stimare il tempo totale di utilizzo.

## Ricavi lordi

![Ricavi lordi](revenue.png)

Agosto genera 39.329,82 € lordi. Ogni corsa vale in media 11,57 € nell’anno. Per stimare il margine servirebbero i costi di personale, ricarica, manutenzione e redistribuzione.

## Proposta per il gestore

Avvierei un test a Lama Monachile nei weekend estivi. Prima delle 14 sposterei alcune bici cariche e confronterei giornate simili con e senza intervento, monitorando anche la zona di provenienza.

**Indicatore principale** — richieste senza bici disponibile / richieste totali per zona e ora. Se le richieste sono zero, il tasso è indefinito. Registrerei anche le restituzioni e il costo per corsa aggiuntiva. Le sole corse completate non permettono di stimare questo indicatore.

## Meteo e stagionalità

Il grafico archiviato proviene dall’esecuzione originale del notebook su Kaggle con 365 giorni di [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api). A sinistra, i giorni più caldi tendono ad avere più noleggi. A destra, la mediana è maggiore nei giorni senza precipitazioni. Il simulatore usa il mese e il giorno della settimana, senza informazioni sul meteo. La stagionalità può spiegare l’associazione. I dati turistici mensili non sono stati validati e restano esclusi.

![Open-Meteo · 2025](weather.png)

## Riproducibilità

Esegui le celle in ordine in Jupyter o Colab. Il notebook genera i dati con seed 42, controlla i 365 giorni e salva sei grafici e il CSV mensile. Le 185 righe ripetute restano nel campione perché manca un ID univoco. La tariffa è 4 € + 0,14 €/min. Solo l’aggiornamento facoltativo del meteo richiede internet.

Ambiente usato · Python 3.13 · NumPy 2.3.2 · pandas 2.3.2 · Matplotlib 3.10.5

---

**Nicola Martiradonna** · Google Data Analytics · 2025
