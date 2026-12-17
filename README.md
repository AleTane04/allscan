# AllScan

Pagina web per stimare la posizione delle celle 2G, 3G e 4G delle reti mobili italiane. A partire da un eNodeB, o da un intervallo di Cell ID, interroga cella per cella il servizio di geolocalizzazione di Unwired Labs e mette i risultati su una mappa, con il colore della banda.

Online: https://gaetanoforino.it/allscan/

## Come funziona

- **LTE.** L'identificativo di cella (ECI) è eNodeB × 256 + settore. Per ogni operatore la pagina prova l'intervallo di settori che quell'operatore usa (per Vodafone dal settore 11 al 94) e ricava la banda dal numero di settore.
- **UMTS.** Il Long Cell ID è RNC × 65536 + Cell ID.
- **Triangolazione.** Media delle posizioni dei settori trovati dello stesso eNodeB.
- **Verifica fake.** Scarta le posizioni che cadono fuori da un riquadro, dato con l'angolo in alto a destra e quello in basso a sinistra.
- **Risultati.** Schede con link a LTE Italy e CellTracker, marker sulla mappa ed esportazione in CSV.

## Come si usa

Serve un token personale di Unwired Labs, da incollare nel campo Token. Ogni settore provato è una richiesta: con Vodafone una scansione completa di un eNodeB ne usa 84.

Aperta dal disco, la mappa OpenStreetMap non si carica: i server di OpenStreetMap chiedono l'indirizzo della pagina che richiede la mappa, e un file locale non ne ha uno. Online funziona; in locale si può usare il livello SAT.

Le altre due pagine:

- [AllScan Multiple Cells](https://gaetanoforino.it/allscan-multiple-cells/): più eNodeB in una volta, con filtro per banda.
- [AllScan GO](https://gaetanoforino.it/allscan-go/): versione leggera, una cella alla volta.

## Note

- La corrispondenza tra settori e bande è quella osservata sulle reti italiane tra il 2020 e il 2023: oggi può essere diversa.
- Le posizioni sono stime del servizio di geolocalizzazione, non le coordinate degli impianti.

## Storia

AllScan è nato a fine 2019 da un piccolo script di un amico, che interrogava l'API di Unwired Labs per un intervallo di Cell ID e scriveva le posizioni nella console del browser. Da lì l'ho sviluppato da solo fino al 2023: interfaccia, mappa, bande per operatore, ricerca per eNodeB, conversione UMTS, triangolazione, verifica fake, esportazione CSV e le versioni Multiple Cells e GO.

Versione del 2026:

- un solo token per scansione;
- richieste asincrone, così la pagina non si blocca durante la scansione;
- nessuna chiave nel codice;
- HTML valido;
- CID confrontati come numeri;
- mappa OpenStreetMap all'indirizzo indicato dalla sua tile usage policy.
