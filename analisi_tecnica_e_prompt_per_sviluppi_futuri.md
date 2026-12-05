# Documento di Analisi Tecnica e Prompt per Sviluppi Futuri

**Progetto:** Piattaforma Accordi Chitarra Acustica (`index.html`)  
**Versione attuale:** 1.2 (6-Module Single-File Architecture + Stabilized Web Audio Tuner)  
**Data:** Dicembre 2026  

---

## PARTE 1: ANALISI TECNICA E ARCHITETTURALE APPROFONDITA

### 1. Architettura Software e Design Pattern
L'applicazione è strutturata come una **Single-Page Application (SPA) monolitica su singolo file (`index.html`)** priva di dipendenze di runtime JavaScript esterne (Vanilla ES6+ puro). L'isolamento logico è ottenuto tramite il **Revealing Module Pattern** (IIFE — *Immediately Invoked Function Expressions*), che incapsula lo stato interno ed espone unicamente API deterministiche e pure:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                          App (UI & State Controller)                    │
│  State Management • 6-Tab Mobile/Desktop Nav • Modal • LocalStorage     │
└───┬──────────────────┬──────────────────┬──────────────────┬────────────┘
    │                  │                  │                  │
    ▼                  ▼                  ▼                  ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────────┐ ┌──────────────────┐
│ MusicTheory  │ │VoicingEngine │ │  ReverseChord    │ │   TunerEngine    │
│   Engine     │◄┤(CAGED/Solver)│ │     Engine       │ │(Web Audio / YIN) │
└──────┬───────┘ └──────┬───────┘ └──────────────────┘ └──────────────────┘
       │                │
       └───────┬────────┘
               ▼
     ┌───────────────────┐
     │   FretboardSVG    │
     │ (Vector Geometry) │
     └───────────────────┘
```

* **Separazione Dati / Presentazione:** Nessun diagramma è salvato come asset statico (PNG/SVG pre-renderizzato). Ogni schermata è il risultato di una pipeline deterministica: `Parametri Armonici -> Calcolo Pitch Class -> Risoluzione Tastiera -> Validazione -> Serializzazione SVG`.
* **Compatibilità 6 e 12 Corde:** Entrambi gli strumenti condividono l'accordatura fondamentale `E2–A2–D3–G3–B3–E4` (sulla 12 corde le coppie raddoppiano all'ottava superiore per le corde 6–3 e all'unisono per le corde 2–1). Dal punto di vista topologico della tastiera, le diteggiature e le classi di altezza (*pitch classes*) risultano isomorfe, evitando duplicazioni strutturali nel database.

---

### 2. Analisi dei 6 Moduli Core

#### 2.1 `MusicTheoryEngine` — Aritmetica Modulare e Ortografia Diatonica
Il motore teorico non si limita a mappare interi $0 \dots 11$ su stringhe statiche, ma implementa un **algoritmo di spelling diatonico bi-dimensionale** (grado diatonico + classe di altezza):

1. **Rappresentazione MIDI e Pitch Class:**
   * Le corde a vuoto sono memorizzate come vettore MIDI:
     $$\text{MIDI}_{\text{open}} = [40, 45, 50, 55, 59, 64] \quad (\text{Mi}_2, \text{La}_2, \text{Re}_3, \text{Sol}_3, \text{Si}_3, \text{Mi}_4)$$
   * Ogni intervallo $I$ in `INTERVAL_DEFS` è definito dalla tupla `(semitones, step, degree, role)`, dove `step` $\in \{0 \dots 6\}$ rappresenta il salto di nome nota diatonica (es. una terza ha `step = 2`, una quinta `step = 4`).
2. **Algoritmo `spellIntervalNoteEn(enRootName, intervalCode)`:**
   * Calcola l'indice della lettera naturale di partenza $L_{\text{root}} \in \{0 \dots 6\}$ (`C`..`B`) e somma il salto diatonico:
     $$L_{\text{target}} = (L_{\text{root}} + \text{step}) \bmod 7$$
   * Calcola il valore cromatico atteso $P_{\text{target}} = (P_{\text{root}} + \text{semitones}) \bmod 12$ e lo confronta con la pitch class naturale della lettera bersaglio $P_{\text{nat}}(L_{\text{target}})$.
   * La differenza con segno $\Delta = ((P_{\text{target}} - P_{\text{nat}} + 12) \bmod 12)$ (normalizzata in $[-6, +6]$) determina l'alterazione esatta (`#`, `b`, `bb`), garantendo che la terza minore di `Do` sia scritta **`Mib`** (e non `Re#`) e la terza maggiore di `Re` sia **`Fa#`** (e non `Solb`).
   * La funzione `formatNoteName` traduce infine la radice anglosassone nella notazione italiana (`Do, Re, Mi, Fa, Sol, La, Si`) preservando le alterazioni.
3. **Analisi dei Rivolti vs Slash Chords (`buildChordTheory`):**
   * Dato un accordo con insieme di pitch classes $T = \{p_1, p_2, \dots, p_n\}$ e una nota al basso $b \neq p_1$:
     * Se $b \in T$, il sistema identifica l'intervallo corrispondente (`3`/`b3` $\rightarrow$ **1° Rivolto**, `5`/`b5`/`#5` $\rightarrow$ **2° Rivolto**, `7`/`b7`/`bb7` $\rightarrow$ **3° Rivolto**).
     * Se $b \notin T$, classifica l'accordo come **Slash Chord non-inversione (basso aggiunto o pedale)** e calcola la distanza in semitoni $(b - p_1 + 12) \bmod 12$.
4. **Generatore Dinamico delle Spiegazioni (`generateDynamicExplanation`):**
   * Costruisce in runtime quattro blocchi testuali parametrici: livello *Principiante* (analisi qualitativa della 3ª/sospensione e funzione del basso), livello *Tecnico* (calcolo dei semitoni consecutivi tra voci adiacenti, individuazione del tritono `3–b7` nei dominanti e funzione tonale I/II/IV/V/VII), *Analisi del Voicing attivo* (rilevamento automatico delle quinte omesse e dei gradi raddoppiati) e *Confronto armonico* con accordi paralleli.

#### 2.2 `VoicingEngine` — Risoluzione dei Vincoli Fisici e Validazione
Il sottosistema di diteggiatura opera su array di 6 elementi `frets = [s6, s5, s4, s3, s2, s1]` dove $s_i \in \{-1, 0, 1 \dots 15\}$ (`-1` = corda muta `X`, `0` = corda a vuoto `O`).

1. **Pipeline di Ricerca a 3 Livelli (`searchPlayableVoicings`):**
   * **Livello 1 (`CURATED_OPEN_VOICINGS`):** Posizioni aperte idiomatiche in prima posizione verificate manualmente.
   * **Livello 2 (`MOVABLE_TEMPLATES`):** Forme trasponibili del sistema CAGED (con fondamentale su 6ª corda *E-shape* o 5ª corda *A-shape/C-shape*). Lo scorrimento lungo il manico è calcolato tramite:
     $$\text{shift} = (P_{\text{root}} - P_{\text{open}}(\text{rootStr}) + 12) \bmod 12 \quad (\text{con } \text{shift} = 12 \text{ se } 0)$$
     I risultati vengono ordinati per `minFret` crescente (es. per `Rem`: prima posizione aperta tasti 1–3, poi barrè al 5° tasto forma `Lam`, poi barrè al 10° tasto forma `Mim`).
   * **Livello 3 (`algorithmicVoicingFinder`):** Risolutore euristico su 8 finestre di tastiera (`[0..4]`, `[1..4]`, ..., `[8..11]`) utilizzato per *Slash Chords* e accordi estesi privi di template fisso. Ancora la nota al basso richiesta su una delle corde gravi (`s` $\in \{0, 1, 2\}$) e massimizza una funzione obiettivo:
     $$\text{Score} = 20 \cdot \mathbb{I}(\text{nuova PC}) + 15 \cdot \mathbb{I}(\text{grado essenziale}) + 10 \cdot \mathbb{I}(\text{corda vuota}) + 6 \cdot \mathbb{I}(\text{stesso tasto del basso})$$
2. **Validazione Rigorosa e Euristica Ergonomica (`analyzeVoicing` & `assignRealisticFingers`):**
   * **Controllo Pitch Class:** Per ogni corda $s$ con `frets[s] >= 0`, verifica che $(\text{MIDI}_{\text{open}}[s] + \text{frets}[s]) \bmod 12 \in T \cup \{b\}$. Se `hasInvalidPitch === true`, la diteggiatura viene scartata.
   * **Vincolo di Estensione (Span):** Verifica che $\max(\text{activeFrets}) - \min(\text{activeFrets}) \le 3$ (massimo 4 tasti di apertura della mano).
   * **Continuità delle Corde:** Scarta diteggiature con più di 1 corda muta interna tra la corda più grave e la più acuta suonate (`internalMutes > 1`).
   * **Assegnazione Dita e Rilevamento Barrè (`detectBarre`):** Se 2 o più corde premono il tasto minimo della finestra senza corde a vuoto interposte, assegna il dito `1` come barrè (`fromString` $\rightarrow$ `toString`) e distribuisce le dita `2, 3, 4` in ordine crescente di tasto e corda.

#### 2.3 `FretboardSVG` — Motore Grafico Vettoriale
Genera stringhe `<svg viewBox="0 0 W H">` scalabili senza perdita di risoluzione:
* **Finestra Dinamica:** Se `maxFret <= 4`, imposta `baseFret = 1` e disegna il capotasto superiore spesso (`5px`) con i numeri dei tasti `1, 2, 3, 4` sul margine sinistro; altrimenti imposta `baseFret = minFret` e annota `<baseFret>fr` sul primo spazio.
* **Codifica Cromatica dei Gradi (`ROLE_COLORS`):** Ogni pallino è colorato in base alla sua funzione armonica (`#1D4ED8` Fondamentale, `#0D9488` Terza, `#475569` Quinta, `#7C3AED` Settima, `#D97706` Estensioni, `#BE123C` Nota al Basso) e riporta al centro il numero del dito (`1–4`).
* **Trasparenza Armonica:** Alla base di ciascuna delle 6 corde viene renderizzata la nota reale prodotta (o `X`), consentendo una verifica immediata tra diagramma e formula teorica.

#### 2.4 `ReverseChordEngine` — Riconoscimento Inverso Basato su Insiemi & Acquisizione Microfonica
L'algoritmo `identifyChords(selectedPcs, bassPc)` risolve il problema inverso (da insieme di note a simbolo armonico):
* Estrae il set deduplicato delle classi di altezza $U = \text{unique}(\text{selectedPcs})$.
* Filtra i candidati imponendo due condizioni necessarie:
  1. $P_{\text{root}} \in U$ (la fondamentale deve essere presente).
  2. $U \setminus T = \emptyset$ (zero tolleranza per note estranee all'accordo).
* Calcola il rapporto di copertura $R = |T \cap U| / |T| \ge 0.65$. Quando $U = T$ (tutte le note dell'accordo presenti, anche se l'utente ha omesso di cliccare una corda a vuoto sulla tastiera interattiva, come `{Fa#, Re, La}` per `Re Maggiore`), assegna `score = 100` e applica un `tieBreaker` (+5 per triadi maggiori/minori, +3 per settime/sospesi) per ordinare le interpretazioni più naturali in cima.
* **Acquisizione Guidata da Microfono (`toggleReverseListening`):** Permette di suonare le corde una alla volta dalla 6ª (`Mi`) alla 1ª (`mi`), mappando automaticamente il tasto premuto su ciascuna corda o consentendo di marcarla come muta (`X`).
* Segnala esplicitamente con il badge `Enarmonico / Ambiguo` i casi in cui due accordi condividono lo stesso identico set di pitch classes e lo stesso punteggio (es. `Lam7` `{La, Do, Mi, Sol}` vs `Do6` `{Do, Mi, Sol, La}`).

#### 2.5 `TunerEngine` — Rilevatore di Frequenza Web Audio Stabilizzato
Implementa un accordatore cromatico e per chitarra acustica (`E2-A2-D3-G3-B3-E4`, $A_4 = 440\text{ Hz}$) completamente client-side tramite Web Audio API:
* **Privacy & On-Demand:** Nessuna richiesta `navigator.mediaDevices.getUserMedia` viene eseguita all'avvio o durante la navigazione tra gli accordi. L'accesso al microfono viene richiesto esclusivamente al clic esplicito su *"Attiva Microfono"* nella tab **Accordatore** (o *"Rileva da Chitarra"* nella Ricerca Inversa) e chiuso automaticamente (`track.stop()` + `audioCtx.close()`) al cambio di tab.
* **Autocorrelazione con Interpolazione Parabolica (`autoCorrelate`):** Analizza buffer temporali (`fftSize = 4096`), scarta i frame sotto soglia RMS (`0.015`) e raffina il lag di picco tramite interpolazione parabolica per una risoluzione sub-centesimale.
* **Pipeline Anti-Sfarfallio (UX Stabilization):**
  * **Throttling UI (~12 fps):** Il DOM viene aggiornato al massimo ogni `85 ms`, evitando tremolii numerici a 60 Hz.
  * **Filtro Passa-Basso (EMA) e Reiezione Salti d'Ottava:** Le frequenze rilevate vengono smussate con media mobile esponenziale ($\alpha = 0.25$) e i salti improvvisi > 1.5 semitoni richiedono conferma su più campioni consecutivi prima di commutare nota.
  * **Hold Delay (`650 ms`):** Al decadimento del suono della corda, l'ultima nota rilevata rimane visualizzata per `650 ms` prima di resettarsi a `--`, eliminando il lampeggio continuo dell'interfaccia.

---

### 3. Gestione dello Stato, Persistenza e Performance
* **Pre-indicizzazione all'Avvio (`buildFullArchiveIndex`):** Al `DOMContentLoaded`, l'applicazione pre-calcola in memoria l'intero catalogo ($12 \text{ tonalità} \times 36 \text{ tipologie} = 432 \text{ accordi teorici}$ con relativi voicing validati) in meno di ~35 ms su dispositivi moderni, rendendo istantaneo il filtraggio per fondamentale, famiglia e tipo di diteggiatura senza latenze di ricalcolo.
* **Persistenza Locale (`localStorage`):**
  * Chiave `acpro_favorites`: array JSON di oggetti `{ key, rootPc, typeId, bassPc }`.
  * Chiave `acpro_history`: coda FIFO limitata agli ultimi 16 accordi consultati.
  * Il salvataggio è indipendente dalla lingua/notazione attiva (`it` o `en`), poiché memorizza gli indici numerici (`rootPc`, `bassPc`) e gli ID canonici (`typeId`), ricalcolando le etichette al volo al cambio di notazione.
* **Debiti Tecnici e Miglioramenti Raccomandati:**
  1. **Dipendenza Esterna Tailwind CDN:** L'inclusione di `https://cdn.tailwindcss.com` impedisce il caricamento degli stili in assenza totale di rete. Estrarre il CSS compilato in un tag `<style>` interno renderà `index.html` un artefatto *offline-first* al 100% (nota: l'accordatore via microfono richiede comunque `https://` o `localhost` per policy di sicurezza dei browser).
  2. **Virtualizzazione / Paginazione Archivio:** Con 432 accordi renderizzati contemporaneamente quando è selezionato `"Tutte"` le fondamentali, su smartphone datati il DOM contiene oltre 400 elementi `<svg>`. L'introduzione di un caricamento progressivo (*Load More* a blocchi di 24–36 schede o `IntersectionObserver`) ridurrebbe drasticamente l'uso di memoria e il tempo di reflow al cambio di notazione.
  3. **Disambiguazione Etichette Posizioni:** Sostituire il prefisso `#1, #2...` nei pulsanti delle posizioni con `Pos. 1, Pos. 2...` per evitare confusione visiva con il simbolo musicale diesis `#`.
  4. **Branding:** Sostituire il nome provvisorio `AcousticChordPro` con un marchio originale verificato.

---

## PARTE 2: MASTER PROMPT PER MODIFICHE E SVILUPPI FUTURI

Copia e incolla il prompt seguente nelle prossime sessioni per estendere, ottimizzare o rifinire l'applicazione mantenendo intatti tutti i vincoli tecnici e musicali.

```text
Agisci come Senior Full-Stack Developer, Software Architect, Music Theory Specialist e UX/UI Mobile-First Designer.
Lavoriamo sull'applicazione web single-file `index.html` dedicata agli accordi per chitarra acustica (6 e 12 corde in accordatura standard Mi-La-Re-Sol-Si-Mi).

VINCOLI ARCHITETTURALI E MUSICALI OBBLIGATORI (NON MODIFICARE):
1. Mantieni l'architettura modulare IIFE esistente (`MusicTheoryEngine`, `VoicingEngine`, `FretboardSVG`, `ReverseChordEngine`, `TunerEngine`, `App`) senza introdurre framework esterni o dipendenze di runtime.
2. Notazione predefinita: Italiana (`Do, Re, Mi, Fa, Sol, La, Si`) con selettore rapido per Internazionale (`C, D, E, F, G, A, B`). Enarmonia gestita sempre automaticamente dallo spelling diatonico del motore senza selettori manuali.
3. Gestione Microfono (Accordatore & Ricerca Inversa): l'accesso al microfono (`getUserMedia`) deve essere richiesto ESCLUSIVAMENTE su azione esplicita dell'utente dentro la tab dedicata e chiuso automaticamente al cambio tab. Mantieni la stabilizzazione anti-sfarfallio (throttling UI ~12 fps, filtro EMA, hold delay, zero lampeggi CSS). Nessun sintetizzatore o riproduzione audio di accordi.
4. Validazione rigorosa: ogni diteggiatura mostrata deve superare il controllo pitch-class nota per nota (`!analyzed.hasInvalidPitch`). Non mostrare mai diteggiature inventate, fisicamente impossibili (span > 4 tasti) o con note estranee all'accordo.
5. Regola globale: OGNI accordo (nell'Archivio, negli Slash Chords, nel Costruttore e nella Ricerca Inversa) deve avere la propria spiegazione teorico-musicale calcolata dinamicamente dal motore (livello Principiante e Tecnico).
6. Design minimale, professionale, sfondo chiaro, testo antracite, un solo colore di accento, ottimizzato mobile-first (barra inferiore a 6 tab, modale dettaglio ottimizzata per smartphone, target touch >= 44px, zero overflow orizzontale).

MODIFICHE / NUOVE FUNZIONALITÀ DA IMPLEMENTARE ORA:
[INSERISCI QUI LE TUE RICHIESTE SPECIFICHE, AD ESEMPIO:]
- Sostituisci il nome "AcousticChordPro" con "[NUOVO NOME DEL SITO]".
- Rendi `index.html` 100% autonomo offline sostituendo il CDN di Tailwind con un foglio di stile CSS interno puro.
- Ottimizza le prestazioni dell'Archivio aggiungendo paginazione progressiva ("Mostra altri accordi" a blocchi di 24 schede) quando sono visualizzate tutte le tonalità.
- Sostituisci le etichette `#1, #2...` delle posizioni con `Pos. 1, Pos. 2...` per evitare ambiguità con il simbolo diesis.
- Aggiungi la sezione "Teoria Musicale" con enciclopedia strutturata a due livelli (Principiante / Tecnico).
- Aggiungi un simulatore di Capotasto Mobile (Capo Calculator) integrato nella scheda dettaglio di ogni accordo.

Restituisci il file `index.html` completo, funzionante e verificato in ogni sua parte.
```
