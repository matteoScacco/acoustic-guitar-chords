# AcousticChordPro — Piattaforma Accordi & Accordatore per Chitarra Acustica

Applicazione web single-file per lo studio, la consultazione e l'analisi armonica degli accordi per **chitarra acustica a 6 e 12 corde** (accordatura standard `Mi – La – Re – Sol – Si – Mi` / `E – A – D – G – B – E`), completa di accordatore cromatico in tempo reale.

## Caratteristiche Principali

* **Motore Teorico-Musicale Dinamico (`MusicTheoryEngine`):**
  * Supporta tutte le **12 tonalità cromatiche** con spelling diatonico automatico delle alterazioni (`#`, `b`, `bb`) e gestione delle equivalenze enarmoniche.
  * Notazione **Italiana (`Do, Re, Mi, Fa, Sol, La, Si`)** impostata come predefinita con commutazione istantanea alla notazione **Internazionale (`C, D, E, F, G, A, B`)**.
  * Generazione automatica della spiegazione teorica (livello *Principiante* e *Tecnico*) per ogni singolo accordo, inclusa l'analisi delle voci omesse e raddoppiate nella diteggiatura attiva.
* **Archivio Completo (432 Accordi Teorici):**
  * Selettore rapido delle 12 fondamentali in primo piano e filtri per famiglia armonica (Triadi, Seste, Settime, Diminuiti/Aumentati, Sospesi, Estesi `9/11/13`, Alterati) e tipologia di diteggiatura (aperta, barrè, mobile).
* **Diagrammi Vettoriali SVG (`FretboardSVG`):**
  * Generati matematicamente al momento, con indicazione dei numeri di tasto, dita (`1–4`), barrè, corde aperte (`O`), corde mute (`X`), nota reale prodotta su ogni corda e codifica cromatica dei gradi armonici.
* **Slash Chords & Analisi delle Inversioni:**
  * Combina qualsiasi accordo con una nota al basso e distingue automaticamente i **rivolti propri** (1°, 2°, 3° rivolto) dagli **slash chord non-inversione** (pedali o bassi aggiunti).
* **Chord Builder (Costruttore Armonico):**
  * Permette di costruire accordi personalizzati combinando fondamentale, struttura di base, estensioni (`9`, `11`, `13`), alterazioni (`b5`, `#5`, `b9`, `#9`, `#11`, `b13`) e nota al basso.
* **Reverse Chord Finder (Ricerca Inversa):**
  * Tastiera interattiva a 6 corde × 12 tasti, selettore rapido delle classi di altezza e **acquisizione guidata corda per corda via microfono** per riconoscere accordi partendo dalle note (anche senza selezionare esplicitamente le corde a vuoto).
* **Accordatore Cromativo & 6/12 Corde (`TunerEngine`):**
  * Rilevamento microfonico in tempo reale tramite Web Audio API e autocorrelazione (`A4 = 440 Hz`), con stabilizzazione anti-sfarfallio (aggiornamento fluido a ~12 fps, filtro EMA e tempo di tenuta del segnale).
  * L'accesso al microfono viene richiesto **esclusivamente** su azione esplicita dell'utente nella tab dedicata e chiuso automaticamente all'uscita.
* **Preferiti & Cronologia Locale:**
  * Salvataggio persistente tramite `localStorage` senza necessità di registrazione.

## Architettura Tecnica

L'intera applicazione è racchiusa in `index.html` ed è organizzata in **6 moduli incapsulati (IIFE)**:

1. **`MusicTheoryEngine`**: Aritmetica modulare MIDI (`mod 12`), algoritmo di spelling diatonico bi-dimensionale per le alterazioni, classificazione dei rivolti e generatore testuale della teoria musicale.
2. **`VoicingEngine`**: Motore di ricerca e validazione delle diteggiature su 3 livelli (posizioni aperte verificate, forme trasponibili CAGED e risolutore algoritmico con vincolo ergonomico massimo di 4 tasti).
3. **`FretboardSVG`**: Generatore geometrico di diagrammi `<svg>` responsivi.
4. **`ReverseChordEngine`**: Motore di riconoscimento inverso basato su insiemi di *pitch classes*, acquisizione guidata corda per corda e gestione delle ambiguità enarmoniche.
5. **`TunerEngine`**: Analizzatore di frequenza fondamentale in tempo reale basato su autocorrelazione, interpolazione parabolica e filtro di stabilizzazione visiva (on-demand, zero trasmissione dati).
6. **`App`**: Controller dell'interfaccia *mobile-first* a 6 tab, gestione dello stato e persistenza su `localStorage`.

## Utilizzo

1. Apri `index.html` in qualsiasi browser moderno (desktop, iOS Safari, Android Chrome).
2. *(Nota per l'Accordatore)*: Per motivi di sicurezza dei browser, l'accesso al microfono (`getUserMedia`) richiede che la pagina sia servita tramite **`https://`** oppure **`http://localhost`** (non funziona se aperta direttamente come file locale `file://`).
