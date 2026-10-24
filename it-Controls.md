[English](Controls) · [Deutsch](de-Controls) · [Español](es-Controls) · [Français](fr-Controls) · [Italiano](it-Controls) · [日本語](ja-Controls) · [한국어](ko-Controls) · [Polski](pl-Controls) · [Português (Brasil)](pt-BR-Controls) · [Русский](ru-Controls) · [Türkçe](tr-Controls) · [简体中文](zh-Hans-Controls) · [繁體中文](zh-Hant-Controls) · [Български](bg-Controls) · [Magyar](hu-Controls) · [Norsk](no-Controls) · [Українська](uk-Controls) · [Tiếng Việt](vi-Controls) · [العربية](ar-Controls) · [فارسی](fa-Controls) · [ไทย](th-Controls)

> Le schermate condivise mostrano l’interfaccia in inglese.

# Controlli

I controlli Smart! sono disponibili in **Opzioni > Assegnazione tasti > "Controlli Mod Smart!"**, quindi puoi riassegnarli. (I tasti di Smart! Camera sono nella sezione adiacente **"Controlli Smart! Camera"**.)

## Scegli un metodo di controllo

| Funzione | Pannello Smart | Controlli e feedback nel mondo |
|---|---|---|
| Griglia e trasformazioni | **K → Scalatura**: conteggi diretti, spaziatura, gradini, sfalsamento e rotazione | Modificatore + rotella o tastierino numerico; HUD mostra il target e il valore attuali |
| Auto-Connect | Sezione di connessione applicabile; `U` apre le impostazioni di connessione sugli oggetti costruibili supportati | Le rotte generate e le frecce di flusso appaiono nell'anteprima; il fuoco normale dello strumento costruttore le costruisce |
| Estensione | **K → Estensione → Seleziona sorgente**; riepilogo sorgente, direzione e controlli di posizionamento | L'hover sulla sorgente corrispondente rimane una scorciatoia; la rotella non modificata cicla la direzione; i controlli di scalatura ripetono il modulo |
| Camminata | **K → Camminata**: controlli di segmento, rotta e connessione | Guida usando i controlli di Camminata documentati; HUD riporta il segmento e la rotta attivi |
| Migliora | **K → Migliora**: Raggio/Rete, target, scansione, livelli e revisione materiali | **Seleziona destinazione** della Rete accetta temporaneamente un clic nel mondo; HUD non è un modulo di miglioramento |
| Ripristina | **K → Ripristina**: Preset griglia e Moduli | Dopo il caricamento, regola l'anteprima con i controlli di scalatura; `U` + `Num 9/3` cicla i ripristini recenti |
| Layout HUD/Camera | `F8` apre la modifica del layout | Trascina/ridimensiona mentre sbloccato; **Fatto / Blocca** conferma; la modalità/zoom della Camera hanno anche i propri tasti |

Vengono offerti solo i controlli applicabili all'oggetto costruibile selezionato. Il HUD è un feedback in tempo reale, non un altro pannello di inserimento diretto. I valori predefiniti sotto possono essere riassegnati; consulta la pagina di ogni funzione per il suo flusso di lavoro e le restrizioni.

![Il pannello di scalatura offre valori di posizionamento diretti accanto all'anteprima nel mondo.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

Il pannello consente l'inserimento diretto dei valori; rotellina e tastiera regolano lo stesso posizionamento, mentre l'HUD fornisce riscontro.

## Tasti predefiniti

| Tasto | Cosa fa |
|-----|--------------|
| `K` | Apri o chiudi la finestra condivisa Scalatura / Estensione / Camminata / Migliora / Ripristina |
| `F8` | Modifica il layout HUD; con Smart Camera installato, modifica i layout HUD e della camera insieme |
| `Num Decimal` | Attiva/disattiva l'assistenza alla costruzione Smart per questa sessione |
| `Num 8` | Aumenta il valore attivo |
| `Num 5` | Diminuisce il valore attivo |
| `Num 6` | Aumenta il conteggio della griglia Y |
| `Num 4` | Diminuisce il conteggio della griglia Y |
| `Num 9` | Aumenta il conteggio della griglia Z |
| `Num 3` | Diminuisce il conteggio della griglia Z |
| `X` | Tieni premuto per regolare X con i controlli condivisi o la rotella del mouse |
| `Z` | Tieni premuto per regolare Y con i controlli condivisi o la rotella del mouse |
| `X + Z` | Tieni premuti entrambi per regolare Z con i controlli condivisi o la rotella del mouse |
| `;` | Tieni premuta la modalità Spaziatura |
| `I` | Tieni premuta la modalità Gradini |
| `Y` | Tieni premuta la modalità Sfalsamento |
| `,` | Tieni premuta la modalità Rotazione |
| `Num 0` | Cicla l'asse della modalità attiva |
| `U` | Selezione ricetta sugli edifici di produzione; impostazioni di connessione o supporti per cartelli sugli oggetti costruibili applicabili |
| `Num 1` | Attiva/disattiva le frecce di direzione |
| `Mouse Wheel` | Regola la modalità Smart attiva, o ruota in modo vanilla quando nessuna modalità Smart è attiva |

## Disabilitare temporaneamente Smart

Premi **Decimale** per attivare/disattivare l'assistenza alla costruzione Smart per la sessione corrente. La disabilitazione annulla l'anteprima Smart attiva. Seleziona di nuovo una ricetta per posizionare normalmente, inclusi i progetti vanilla troppo grandi per un posizionamento Smart. Premi lo stesso tasto per riabilitare l'assistenza.

Le impostazioni della mod salvate restano intatte. La scelta sopravvive ai cambi di ricetta e al riporre lo strumento, e ogni giocatore in multiplayer controlla la propria assistenza. Riassegna **Attiva/Disattiva Smart (Sessione)** nelle Opzioni se la tua tastiera non ha il tastierino numerico. Questa è separata dalla scorciatoia con doppio tocco di Num 0 descritta sotto.

Vedi [Smart Assistenza](it-Smart-Assistance) per il flusso di lavoro completo.

## Scalatura di base

Quando stai solo scalando una griglia:

- `Num 8` / `Num 5` modifica X.
- `Num 6` / `Num 4` modifica Y.
- `Num 9` / `Num 3` modifica Z.

Per la scalatura con la rotella del mouse, tieni premuto `X`, `Z` o entrambi.

## Tasti di modalità

Alcuni tasti vengono tenuti premuti per cambiare temporaneamente la funzione dei controlli di aumento/diminuzione.

| Tieni premuto | Modalità | Usalo per |
|------|------|------------|
| `;` | Spaziatura | Aggiungere o rimuovere spazi |
| `I` | Gradini | Sollevare ogni riga o colonna |
| `Y` | Sfalsamento | Spostare righe o livelli |
| `,` | Rotazione | Creare un arco orizzontale |
| `U` | Ricetta | Scegliere o cancellare una ricetta |

Mentre tieni premuta una di queste modalità, usa `Num 8`, `Num 5` o la rotella del mouse per regolare il valore. Premi `Num 0` — o **premi di nuovo rapidamente il tasto di modalità che stai tenendo** — per cambiare l'asse che la modalità sta modificando, senza dover raggiungere il tastierino numerico.

## Sfalsamento: Pila e Piatta

Lo Sfalsamento ha quattro pattern, raggruppati in due famiglie:

- **Pila** — una pila verticale che si inclina mentre sale.
- **Piatta** — una fila che devia lateralmente mentre procede.

`Num 0` commuta tra Pila e Piatta, premendo di nuovo il tasto Sfalsamento (`Y`) si cambia la direzione all'interno della famiglia, e `Num 9` / `Num 3` passano direttamente a Pila o Piatta.

## Controlli relativi al giocatore (opzionale)

Attiva **Controlli relativi al giocatore** nelle impostazioni della mod (Comportamento Edifici) e l'edificio seguirà la direzione in cui stai guardando invece degli assi fissi della bussola:

- La **rotella del mouse** estende la costruzione verso la direzione in cui sei rivolto.
- Il tastierino numerico diventa una **bussola**: `Num 8` / `Num 5` lontano da e verso di te, `Num 6` / `Num 4` alla tua destra e sinistra, `Num 9` / `Num 3` su e giù.
- Mentre tieni premuta una modalità di trasformazione, il HUD indica cosa sta guidando la rotella — **Avanti**, **Laterale** o **Verticale** — e una rapida pressione del tasto di modalità commuta tra di essi.

È disattivato per impostazione predefinita, quindi i tuoi controlli classici restano invariati finché non lo attivi. Il Pannello Smart rimane sempre sugli assi X/Y/Z fissi.

## Supporti ruotati e controlli di percorso

Per le corse verticali di Condutture/Ipertubi a parete con Relativo al Giocatore abilitato, **X+Z + rotella** scala verticalmente e **Z + rotella** scala lateralmente. Il Pannello continua a esporre X/Y/Z dell'edificio; le frecce mostrano le direzioni ruotate. I controlli nativi dei pilastri seguono analogamente il sistema di riferimento inclinato accettato.

La Camminata usa controlli relativi al segmento per avanzamento, corsie, livelli, svolta, salita e spostamento. Relativo al Giocatore non rimappa questi significati di percorso. Avvia o riprendi un bus di condutture equipaggiando il suo **supporto impilabile corrispondente**, non la ricetta del tubo/nastro stesso. Vedi [Smart Camminata](it-Smart-Walking).

Impostazioni predefinite della telecamera: `[` cambia l'angolo di visualizzazione dell'edificio, `]` + rotella regola la distanza, e **F8** entra/esce dalla modifica del layout. Ogni azione può essere riassegnata. Fuori dalla Modalità Modifica, le sovrapposizioni non intercettano i clic di posizionamento. Le telecamere fornite con pose mondiali assolute usano i controlli di mira della mod fornitrice piuttosto che i tasti di angolo dell'edificio.

## Ripeti un ripristino recente

Tieni premuto `U` e premi `Num 9` per scorrere i preset Ripristina Smart applicati in questa sessione (dal più recente), o `Num 3` per tornare indietro. Ogni preset viene attivato proprio come premendo **Applica** nel Pannello Smart — quindi posizionare lo stesso ripristino più e più volte è solo mira, clic, `U` + `Num 9`, mira, clic.

## Doppio tocco Num 0

Premere due volte `Num 0` senza tenere premuto alcun tasto di modalità commuta Auto-Connect ed Estensione Smart per la sessione corrente. Questo è utile quando Smart! sta cercando di aiutare ma vuoi un posizionamento normale.

---

_Ultimo aggiornamento: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (bozza di rilascio)_

---

<!-- localized-navigation -->

**Smart!**

[Home](it-Home) · [Avvio rapido](it-Quick-Start) · [Video e tutorial](it-Videos-and-Tutorials) · [Comandi](it-Controls) · [Controller e Steam Deck](it-Controller-and-Steam-Deck) · [Pannello Smart e HUD](it-Smart-Panel-and-HUD) · [FAQ](it-FAQ) · [Galleria funzionalità](it-Feature-Gallery) · [Galleria costruibili](it-Buildable-Gallery)

**Funzionalità**

[Assistenza Smart](it-Smart-Assistance) · [Scalatura griglia](it-Grid-Scaling) · [Trasformazioni](it-Transforms) · [Auto-connessione](it-Auto-Connect) · [Auto-connessione assistita da nastro trasportatore verticale](it-Lift-Assisted-Auto-Connect) · [Griglie di nastri trasportatori verticali](it-Conveyor-Lift-Grids) · [Estrattori d'acqua](it-Water-Extractors) · [Progetti](it-Blueprints) · [Estensione](it-Extend) · [Camminata Smart](it-Smart-Walking) · [Ripristino Smart](it-Smart-Restore) · [Miglioramento Smart](it-Smart-Upgrade) · [Smantellamento Smart](it-Smart-Dismantle) · [Smart Camera](it-Smart-Camera) · [Integrazione fotocamera per autori di mod](it-Smart-Camera-Integration)

**Riferimenti**

[Glossario](it-Glossary) · [Edifici supportati](it-Supported-Buildings) · [Riferimento impostazioni](it-Settings-Reference) · [Compatibilità e multigiocatore](it-Compatibility-and-Multiplayer) · [FAQ](it-FAQ) · [Cronologia e crediti](it-History-and-Credits) · [Supporta lo sviluppo](it-Support-Development) · [Risoluzione dei problemi](it-Troubleshooting) · [Elenco di controllo screenshot](it-Screenshot-Checklist)
