# 🎸 AcousticChordPro — Motore Armonico & Prontuario per Chitarra Acustica

> **Motore algoritmico di accordi per chitarra acustica, risolutore di diteggiature sulla tastiera e visualizzatore di teoria musicale.**  
> Zero dipendenze runtime, diagrammi vettoriali SVG calcolati in tempo reale, analisi *Slash Chords*, costruttore personalizzato e ricerca inversa.

---

## Panoramica del Progetto

**AcousticChordPro** è un'applicazione web *single-file* (`index.html`) progettata per lo studio, la consultazione e l'analisi teorico-pratica degli accordi per **chitarra acustica a 6 e 12 corde** in accordatura standard (`Mi – La – Re – Sol – Si – Mi` / `E – A – D – G – B – E`).

A differenza dei tradizionali prontuari basati su immagini statiche, ogni accordo, diteggiatura e spiegazione musicale viene **calcolato matematicamente e validato nota per nota** da un motore armonico interno scritto in JavaScript puro (ES6+).

---

## Funzionalità Principali

* **Archivio Completo su 12 Tonalità Cromatiche (432+ Accordi):**
  * Copertura integrale delle 12 fondamentali con gestione automatica delle equivalenze enarmoniche (`Do# / Reb`, `Re# / Mib`, `Fa# / Solb`, `Sol# / Lab`, `La# / Sib`).
  * Famiglie armoniche incluse: *Maggiori, Minori, Settime, Diminuiti, Aumentati, Sospesi (sus2/sus4), Estesi (9, 11, 13), Alterati (b5, #5, b9, #9, #11, b13), Add e Seste*.
  * Selettore rapido delle fondamentali in primo piano e filtri per famiglia armonica e tipologia di posizione (*aperta, barrè, mobile*).
* **Doppia Notazione Istantanea (`Do Re Mi` | `C D E`):**
  * **Notazione Italiana (`Do, Re, Mi, Fa, Sol, La, Si`)** impostata come predefinita.
  * Passaggio immediato alla **Notazione Internazionale (`C, D, E, F, G, A, B`)** con ricalcolo automatico di diagrammi, formule e spiegazioni.
* **Diagrammi Vettoriali SVG Calcolati (`FretboardSVG`):**
  * Rendering nitido a qualsiasi risoluzione e ottimizzato per smartphone.
  * Indicazione esplicita dei numeri dei tasti sul lato sinistro, corde a vuoto (`O`), corde mute (`X`), dita (`1–4`), barrè e nota reale prodotta alla base di ciascuna corda.
  * Codifica cromatica dei gradi armonici (*Fondamentale, Terza, Quinta, Settima, Estensioni, Nota al Basso*) con legenda integrata.
* **Spiegazione Teorico-Musicale Dinamica in Ogni Scheda:**
  * Ogni accordo dispone di una spiegazione generata dinamicamente dai suoi intervalli effettivi, consultabile in modalità **Principiante** o **Tecnico** (con analisi dei semitoni, tritoni, gradi raddoppiati, note omesse e confronto con accordi paralleli).
* **Slash Chords & Note al Basso:**
  * Analisi dedicata per accordi con basso diverso dalla fondamentale (es. `Do/Mi`, `Sol/Si`, `Re/Fa#`, `Lam/Do`, `Fa/Sol`), con distinzione automatica tra **rivolti propri** (1°, 2°, 3° rivolto) e **bassi aggiunti/pedale (non-inversioni)**.
* **Chord Builder (Costruttore Personalizzato):**
  * Strumento interattivo per combinare strutture di base, estensioni, alterazioni e nota al basso, generando diteggiature filtrate per livello di difficoltà.
* **Reverse Chord Finder (Ricerca Inversa):**
  * Tastiera interattiva a 6 corde × 12 tasti e selettore rapido delle classi di altezza per riconoscere accordi partendo dalle note (anche senza selezionare esplicitamente le corde a vuoto).
* **Preferiti & Cronologia Locale:**
  * Salvataggio persistente tramite `localStorage` senza necessità di registrazione.

---

## Architettura Tecnica

L'intera applicazione è racchiusa in `index.html` ed è organizzata in **5 moduli incapsulati (IIFE)**:

1. **`MusicTheoryEngine`**: Aritmetica modulare MIDI (`mod 12`), algoritmo di spelling diatonico bi-dimensionale per le alterazioni, classificazione dei rivolti e generatore testuale della teoria musicale.
2. **`VoicingEngine`**: Motore di ricerca e validazione delle diteggiature su 3 livelli (posizioni aperte verificate, forme trasponibili CAGED e risolutore algoritmico con vincolo ergonomico massimo di 4 tasti).
3. **`FretboardSVG`**: Generatore geometrico di diagrammi `<svg>` responsivi.
4. **`ReverseChordEngine`**: Motore di riconoscimento inverso basato su insiemi di *pitch classes* e gestione delle ambiguità enarmoniche.
5. **`App`**: Controller dell'interfaccia *mobile-first*, gestione dello stato e persistenza su `localStorage`.

---

## Utilizzo e Installazione

Non è richiesto alcun processo di build, bundler o server backend:

1. Clona il repository:
   ```bash
   git clone https://github.com/tuo-utente/acoustic-chord-engine.git
   ```
2. Apri il file `index.html` direttamente in qualsiasi browser moderno (Chrome, Safari, Firefox, Edge) su desktop, tablet o smartphone.

---

## Roadmap & Sviluppi Futuri

* [ ] Integrazione di un foglio di stile CSS interno per rendere l'applicazione 100% operativa anche completamente offline (rimuovendo il CDN di Tailwind).
* [ ] Paginazione progressiva nell'archivio completo per ottimizzare ulteriormente le prestazioni su dispositivi mobile datati.
* [ ] Aggiunta della sezione **Enciclopedia di Teoria Musicale** strutturata per livelli.
* [ ] Calcolatore di **Capotasto Mobile (Capo Calculator)** integrato nella scheda di ogni accordo.

---

## Licenza

Distribuito sotto licenza **MIT**. Consulta il file `LICENSE` per maggiori informazioni.
