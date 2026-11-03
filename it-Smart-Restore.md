[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> Le schermate condivise mostrano l’interfaccia in inglese.

# Ripristino Smart

Il Ripristino Smart salva il tuo lavoro con Smart! in modo da poterlo riutilizzare in seguito, condividerlo o posizionare di nuovo un intero modulo di fabbrica nello stesso modo ogni volta. Apri **K → Ripristina** nel [Pannello Smart](it-Smart-Panel-and-HUD) condiviso. Le sue due sotto-schede sono **Preset griglia** e **Moduli**.

È la risposta a "Ho impiegato un'eternità a configurare questo layout — come faccio a recuperarlo?"

![Attività Ripristina con sotto-schede Preset griglia e Moduli](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## Preset griglia

Un Preset griglia salva tutto ciò che hai configurato nel Pannello Smart, come un preset nominato che puoi caricare di nuovo con un clic:

- Dimensioni della griglia (X, Y, Z).
- Spaziatura, Gradini, Sfalsamento e Rotazione.
- L'edificio e la sua ricetta di produzione selezionata.
- Impostazioni di connessione automatica.

Usa la scheda Preset griglia per:

- **Salva dal Pannello** — dai un nome alla tua attuale configurazione del pannello e salvala come preset.
- **Carica nel Pannello** — carica un preset salvato nel pannello per perfezionarlo prima di costruire, o applicalo così com'è.
- **Esporta Codice / Importa Codice** — condividi un preset come codice, o carica uno che qualcuno ha condiviso con te.

Ogni preset mostra un riepilogo in linguaggio semplice di ciò che contiene (edificio, griglia, trasformazioni, ricetta) così puoi distinguerli a colpo d'occhio.

## Moduli

Un Modulo cattura un intero **manifold di Estensione** — un'unità cablata di edifici con i loro nastri, condutture, nastri trasportatori verticali, distributori e alimentazione — che puoi posizionare ripetutamente.

- Dopo aver anteprima o costruito un'[Estensione](it-Extend) Smart, questa finisce negli **Appunti di Estensione** nella parte superiore della scheda. **Salva come Modulo** trasforma quel layout catturato in un Modulo nominato e riutilizzabile.
- **Carica modulo** per un Modulo salvato per ricostruire quel layout: lo strumento costruttore può aprire automaticamente l'edificio sorgente e visualizzare un'anteprima live che puoi **timbrare** (spara per posizionare, ripetutamente) e **ridimensionare con la rotella** al volo.
- Poiché un Modulo ripristinato non è bloccato su un lato come un'Estensione Scalata nuova, puoi **ridimensionare la corsa in entrambe le direzioni** lungo il suo asse prima del posizionamento — ruota la rotella in un senso per ingrandirlo in una direzione, nell'altro senso per ingrandirlo nell'altra.
- **Esporta Codice / Importa Codice** condividono i Moduli nello stesso modo in cui fanno i preset.

Ogni Modulo mostra un riepilogo delle sue parti (quanti nastri, condutture, distributori e così via) così sai cosa ricostruisce.

![La scheda Moduli mostra una disposizione di Costruttori acquisita e la relativa voce salvata accanto agli edifici di origine.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

La scheda Moduli mostra una disposizione di Costruttori acquisita e la relativa voce salvata accanto agli edifici di origine.

## Livelli e Moduli salvati

Usa **Z della griglia** per ripetere il modulo salvato su piani aggiuntivi, e **spaziatura Z** per regolare l'intervallo tra i piani. Ogni livello ricostruisce le fabbriche e le infrastrutture catturate con i normali costi dei materiali.

Salvare dopo un'Estensione scalata cattura **un modulo completo**, così può essere ripetuto di nuovo in Ripristino. Se un modulo più vecchio contiene pali/cavi extra o non riesce a identificare i suoi terminali dei cavi, ricatturalo da un layout funzionante. I layout salvati esistenti non vengono riscritti automaticamente.

I fori per le condutture nei pavimenti mantengono i loro accessori superiore e inferiore catturati sul piano corretto. I cavi di alimentazione preservano ogni faccia di uscita e i suoi slot disponibili. Un cavo oltre la portata normale del gioco rende l'anteprima di Ripristino non valida; riduci la spaziatura o regola il layout prima di costruire. Un layout sorgente modificato o un preventivo dei materiali possono anche richiedere di selezionare di nuovo la sorgente.

I Moduli dell'Estrattore d'acqua rimangono orizzontali e validano la profondità dell'acqua e il terreno per ogni elemento associato. I supporti del percorso associato mantengono il loro posizionamento catturato. Ripristino non abilita la clonazione arbitraria degli edifici di fabbrica di un'altra mod.

**Carica nel pannello** carica i valori di posizionamento modificabili; non costruisce una griglia salvata. **Carica modulo** abilita la selezione di un layout catturato per il posizionamento. Leggi il riepilogo e i costi dei materiali della voce selezionata prima di costruire.

## Controlli del pannello e del mondo

Usa **K → Ripristina** per salvare, selezionare, caricare, importare o esportare layout. Dopo il caricamento, usa il Pannello di Scalatura o i controlli con rotella/tastierino numerico per regolare il posizionamento; l'HUD riporta la griglia risultante e la regolazione attiva. Spara con lo strumento costruttore per costruirlo al costo visualizzato.

Per scorrere i ripristini applicati di recente senza riaprire il Pannello, tieni premuto `U` e premi `Num 9` per il preset recente successivo o `Num 3` per tornare indietro. Vedi [Controlli](it-Controls).

## La condivisione è sicura per la Progressione

I preset e i Moduli condivisi vengono controllati rispetto alle tue attuali sbloccature prima di poter essere importati o applicati. Se uno richiede un edificio, una ricetta, un livello di nastro o conduttura, un trasportatore verticale, un separatore, un unificatore, un componente elettrico o un altro pezzo che non hai ancora sbloccato, Smart! lo rifiuta invece di lasciarti costruire qualcosa che non potresti piazzare manualmente.

Questo mantiene onesti gli assetti condivisi: importarne uno non salta mai la Progressione.

## Contenuto dei nastri trasportatori e completamento

I Moduli salvati descrivono la costruzione e le impostazioni; non duplicano il carico live dei nastri trasportatori. Rivedi il preventivo completo dei materiali prima del posizionamento. Se un'operazione segnala un'operazione incompleta, ispeziona cosa è stato posizionato prima di riprovare; l'annullamento non promette di annullare la costruzione già eseguita.

## Vedi Anche

- [Estensione](it-Extend) — la funzione i cui manifold vengono catturati dalla scheda Moduli.
- [Pannello e HUD di Smart](it-Smart-Panel-and-HUD) — dove si trova la scheda Ripristina.
- [Scalatura griglia](it-Grid-Scaling) e [Trasformazioni](it-Transforms) — ciò che un Preset griglia salva.

---

_Ultimo aggiornamento: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Home](it-Home) · [Avvio rapido](it-Quick-Start) · [Video e tutorial](it-Videos-and-Tutorials) · [Comandi](it-Controls) · [Controller e Steam Deck](it-Controller-and-Steam-Deck) · [Pannello Smart e HUD](it-Smart-Panel-and-HUD) · [FAQ](it-FAQ) · [Galleria funzionalità](it-Feature-Gallery) · [Galleria costruibili](it-Buildable-Gallery)

**Funzionalità**

[Assistenza Smart](it-Smart-Assistance) · [Scalatura griglia](it-Grid-Scaling) · [Trasformazioni](it-Transforms) · [Auto-connessione](it-Auto-Connect) · [Auto-connessione assistita da nastro trasportatore verticale](it-Lift-Assisted-Auto-Connect) · [Griglie di nastri trasportatori verticali](it-Conveyor-Lift-Grids) · [Estrattori d'acqua](it-Water-Extractors) · [Progetti](it-Blueprints) · [Estensione](it-Extend) · [Camminata Smart](it-Smart-Walking) · [Ripristino Smart](it-Smart-Restore) · [Miglioramento Smart](it-Smart-Upgrade) · [Smantellamento Smart](it-Smart-Dismantle) · [Smart Camera](it-Smart-Camera) · [Integrazione fotocamera per autori di mod](it-Smart-Camera-Integration)

**Riferimenti**

[Glossario](it-Glossary) · [Edifici supportati](it-Supported-Buildings) · [Riferimento impostazioni](it-Settings-Reference) · [Compatibilità e multigiocatore](it-Compatibility-and-Multiplayer) · [FAQ](it-FAQ) · [Cronologia e crediti](it-History-and-Credits) · [Supporta lo sviluppo](it-Support-Development) · [Risoluzione dei problemi](it-Troubleshooting) · [Elenco di controllo screenshot](it-Screenshot-Checklist)
