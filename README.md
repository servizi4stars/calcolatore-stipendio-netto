# Calcolatore Stipendio Netto, Tragitto e Bilancio in Tasca

Mini-app web **mobile-first** in un singolo file `index.html` per stimare in tempo reale lo stipendio netto italiano partendo da **Lordo Mensile**, **RAL** o **Costo Orario**, integrata con una stima dei **costi di tragitto** (auto o mezzi pubblici) e di **cosa resta realmente in tasca** a fine mese.

Progettata per chi vuole avere una prima idea chiara e immediata senza dover fare calcoli a mente.

## Demo Live
- **GitHub Pages:** `https://TUO-USERNAME.github.io/calcolatore-stipendio-netto/`

## Funzionalità principali

### 1. Stipendio (Netto stimato)
- **Tre modalità di ingresso:** `Lordo Mensile` (default), `RAL (Annua)` e `Costo Orario` (con ore/giorno e giorni/settimana).
- **Mensilità e contratto:** selezione rapida 12/13/14 mensilità e tipologia contratto (Indeterminato, Determinato, Apprendistato).
- **Opzioni avanzate (accordion):** addizionali regionali/comunali, buoni pasto mensili esentasse, coniuge e figli a carico (≥ 21 anni), Regime Impatriati (abbattimento imponibile al 50%).
- **Dettaglio annuale:** riepilogo trasparente di RAL, INPS, imponibile fiscale, IRPEF netta, addizionali e buoni pasto.

### 2. Tragitto (Auto propria o Mezzi pubblici)
- **Auto propria:** selezione tipologia (`utilitaria`, `berlina`, `sportiva`) e alimentazione (`benzina`, `gasolio`, `ibrido`, `EV`), caselle per **€/L** e **€/kWh** (default `0,25 €`), e selettore di efficienza (**km/L** o **km/kWh**) con valori predefiniti automatici ma modificabili.
- **Mezzi pubblici:** calcolo tramite **costo biglietto singolo** (A/R) oppure **abbonamento mensile**.
- Calcolo semplificato su **4 settimane/mese** usando i giorni in ufficio condivisi.

### 3. In tasca (Bilancio di massima)
- Parte dal netto mensile stimato e sottrae **trasporto mensile** e **costo pranzi** (`costo singolo pranzo × giorni in ufficio × 4`).
- Opzione per **scalare i buoni pasto** dal costo del pranzo.

### Altre caratteristiche tecniche
- **Single-file, zero build:** HTML, Tailwind CSS (via CDN HTTPS) e JavaScript puro in un unico `index.html`.
- **Calcolo in tempo reale:** nessun pulsante "Calcola", aggiornamento istantaneo a ogni modifica.
- **Salvataggio locale (`localStorage`):** conserva i dati inseriti tra una visita e l'altra, con tasto **Reset** nell'header per ripristinare i valori di default.
- **Mobile-first:** header riepilogativo sempre visibile (`sticky`) e navigazione a 3 schede posizionata subito sotto l'header.

## Struttura e configurazione annuale

Tutti i parametri fiscali e di default sono raggruppati all'inizio del tag `<script>` dentro l'oggetto `CONFIG`:
- `defaults`: valori iniziali dell'app (input di default, prezzi carburante/kWh, giorni lavorativi, ecc.).
- `inpsRates`: aliquote contributive INPS per tipologia di contratto.
- `irpefBrackets`: scaglioni e aliquote IRPEF.
- `detrazioneLavoro` e `carichiFamiglia`: soglie e importi per le detrazioni.
- `efficienzaDefaults`: consumi medi predefiniti per tipologia auto e alimentazione.

Per aggiornare l'app negli anni futuri è sufficiente modificare i valori dentro `CONFIG`, senza intervenire sulla logica di calcolo.

## Utilizzo in locale
Non serve alcun server o processo di build: clona o scarica il repository e apri `index.html` direttamente in un browser.

## Disclaimer
Questa applicazione fornisce una **stima indicativa** basata sulle aliquote standard italiane e su assunzioni semplificate (es. 4 settimane/mese per tragitto e pranzi). Non costituisce consulenza fiscale, legale o finanziaria.

## Autore
Made with passion by **Il Tuo Nome**