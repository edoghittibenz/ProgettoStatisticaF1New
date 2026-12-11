# I numeri in pista · Statistica con la Formula 1 2026

Sito per il progetto di Probabilità e Statistica: sei lezioni del corso spiegate con dati reali della stagione 2026 di Formula 1, pensato per chi non segue le corse.

## Come aprirlo

Doppio clic su `index.html`. Funziona anche senza internet: font, video e dati sono tutti nella cartella.
Per pubblicarlo online basta caricare l'intera cartella su qualsiasi hosting statico (GitHub Pages, Netlify, Vercel).

## Contenuto della cartella

| File | A cosa serve |
| --- | --- |
| `index.html` | Il sito completo: stile, grafici interattivi e dati sono dentro questo file |
| `video_main.mp4` | Video dell'intro, ricodificato con un fotogramma chiave per ogni frame: si trascina avanti e indietro senza scatti |
| `poster.jpg` | Primo fotogramma, mostrato mentre il video si carica |
| `fonts/` | Font Archivo (licenza SIL Open Font License, inclusa) |
| `data/*.csv` | I dati usati, scaricabili anche dal fondo della pagina |

## Le sezioni

0. **Intro**: semaforo di partenza come schermata di caricamento, poi il video da trascinare fino ai box.
1. **Quanto vanno veloci?** Dati, frequenze e classi: velocità media sul giro più veloce di ogni pilota, tabella di frequenza, istogramma, numero di classi a scelta.
2. **Quante volte cambiano le gomme?** Grafici, moda, mediana e media: scegli tu le gomme (Soft, Medium, Hard, Intermedia, Wet), strategia giro per giro di ogni pilota, frequenze delle mescole, cambi gomme per pilota.
3. **Sono tutti vicini o sparpagliati?** Percentili con la regola delle slide, quartili, campo di variazione, IQR, varianza, deviazione standard, CV; cambio di unità km/h, m/s, mph.
4. **Chi parte davanti arriva davanti?** Boxplot con valori anomali (regola 1,5 · IQR), simmetria, diagramma a dispersione partenza-arrivo, covarianza e correlazione, per pista o per tutta la stagione.
5. **Quante strategie sono possibili?** Disposizioni con ripetizione e complemento sulle strategie gomme, podi possibili (disposizioni, combinazioni), eventi con unione, intersezione, complemento e De Morgan.
6. **Chi parte in pole vince davvero?** Tabella a doppia entrata su 23 gare e 506 partenze, probabilità condizionata e indipendenza; simulazione frequentista che pesca giri a caso.

## Fonti

- **F1DB** (github.com/f1db/f1db), aggiornato al 9 dicembre 2026: risultati, griglie, giri più veloci, soste ai box della stagione 2026.
- **OpenF1** (openf1.org): gomme per stint nelle gare di Monaco (sessione 11299), Monza (11361) e Abu Dhabi (11436).

Nessuna delle due fonti è affiliata alla Formula 1. I metodi di calcolo sono descritti in fondo alla pagina.
