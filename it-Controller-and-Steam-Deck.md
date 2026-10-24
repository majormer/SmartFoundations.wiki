[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# Controller e Steam Deck (Sperimentale)

> ⚠️ **Sperimentale / contributo della community.** Smart! è stato progettato per tastiera + mouse e
> non ha *associazioni* ufficiali per controller — mappi i suoi tasti con **Steam Input** (l'editor
> di layout controller per gioco di Steam). A partire dalla **34.2.0** la mod include
> un'impostazione pensata per i controller: **Tocca per alternare le modalità di trasformazione** (vedi sotto),
> che consente a un menu radiale di Steam Input di pilotare nativamente le modalità
> di Smart!. Feedback e layout migliori sono molto graditi nel canale #help di [Discord](https://discord.gg/SgXY4CwXYw).

## Perché funziona senza conflitti

La modalità di costruzione base di Satisfactory utilizza solo i **pulsanti frontali, i grilletti, il D-pad e gli stick**.
Lascia completamente libere le superfici più utili di Steam Deck: entrambi i **trackpad**, tutti e quattro i
**paddle posteriori** (L4/L5/R4/R5) e il **giroscopio**. Metti ogni associazione di Smart! su quelle superfici inutilizzate e
lascia invariati i pulsanti nativi, e Smart! aggiunge **zero conflitti** con la normale costruzione e movimento.

> Se dopo aver configurato questo vedi che le azioni native del controller "si rompono", è quasi sempre
> perché un pulsante *nativo* è stato rimappato in Steam Input — non la mod. Mantieni ABXY / grilletti / D-pad
> sui loro valori predefiniti e aggiungi solo le associazioni di Smart! ai trackpad, ai paddle e al giroscopio.

## L'associazione più importante: il Pannello Smart

La cosa più efficace che puoi fare è associare **un pulsante al Pannello Smart** (tasto predefinito `K`).
Il Pannello è un modulo completo a schermo che navighi con lo stick + `A`, ed espone **ogni** funzionalità di Smart!
— tutti gli assi di scalatura, spaziatura, gradini, sfalsamento, rotazione, ricetta, ripristino e interruttori — con
**nessun tasto da tenere premuto**. Se non fai nient'altro, questo da solo rende Smart! utilizzabile con un controller.

## Navigazione delle attività di Smart! 35

La stessa associazione di `K` ora apre la finestra condivisa Scalatura / Camminata / Migliora / Ripristina. Le attività disponibili dipendono dall'edificio selezionato. Mantieni disponibile una mappatura del puntatore per le schede delle attività, i controlli numerici e i piccoli pulsanti di aiuto. Associa `F8` se desideri l'editor di layout HUD/Camera. Queste aggiunte non sostituiscono il tuo layout Steam Input esistente; l'uso del controller rimane sperimentale.

## Layout consigliato per Steam Deck

| Superficie | Assegnazione Smart! |
|---|---|
| **R5** (paddle posteriore) | **Pannello Smart** — tastiera `K` (accesso completo alle funzionalità) |
| **L4** (tieni premuto) | Modificatore asse X — tieni premuto `X` sulla tastiera |
| **L5** (tieni premuto) | Modificatore asse Y — tieni premuto `Z` sulla tastiera |
| **L4 + L5** (tieni premuti entrambi) | Asse Z — `X`+`Z` insieme |
| **R4** (tieni premuto) | Smantellamento in blocco — tieni premuto `Left Ctrl` |
| **Trackpad destro — scorrimento** | Emulazione rotella del mouse → regola l'asse selezionato / modalità attiva (e la rotazione nativa quando nessuna modalità è attiva) |
| **Trackpad sinistro — radiale** | Il tastierino numerico: `Num 8`/`Num 5` (X ±), `Num 6`/`Num 4` (Y ±), `Num 9`/`Num 3` (Z ±), `Num 0` (cambia asse), `Num 1` (attiva/disattiva frecce) |
| **Trackpad destro — clic** | Menu radiale "Modalità Smart": `;` `I` `Y` `,` `U` — attiva **Attiva/disattiva modalità di trasformazione con tocco** e ogni selezione blocca la modalità corrispondente (vedi sotto) |
| **Giroscopio** *(opzionale)* | Mira del mouse per puntare con precisione lo strumento costruttore FICSIT |

Con i soli paddle e i due trackpad, ottieni: tutta la scalatura discreta (radiale del pad sinistro), la scalatura continua
(paddle + rotella del pad destro), il cambio asse, l'attivazione/disattivazione delle frecce, lo smantellamento in blocco e — tramite il Pannello
su R5 — letteralmente tutto il resto. I controlli nativi di movimento/costruzione rimangono sui pulsanti normali.

## Configurazione passo dopo passo (Steam Input)

1. In Steam, seleziona Satisfactory → **⚙ (Impostazioni controller)** → **Modifica layout**.
2. Parti dal modello integrato **Gamepad** per preservare i controlli di costruzione nativi.
3. Attiva i **Pulsanti impugnatura posteriore** per il set di azioni di costruzione.
4. Assegna i paddle: **R5** → `K`; **L4** → `X` (tieni premuto); **L5** → `Z` (tieni premuto); **R4** → `Left Ctrl`
   (tieni premuto). (Premere L4 + L5 insieme invia naturalmente `X`+`Z` = l'asse Z.)
5. **Trackpad sinistro** → aggiungi un **Menu radiale**, 8 elementi, assegnati a `Num 8`, `Num 5`, `Num 6`, `Num 4`,
   `Num 9`, `Num 3`, `Num 0`, `Num 1`. Etichettali X+, X−, Y+, Y−, Z+, Z−, Cambia asse, Frecce.
6. **Trackpad destro** → imposta il comportamento del **tocco** su **Rotella del mouse** (questo gestisce la scalatura in tempo reale e
   le modifiche dei valori). Opzionalmente, imposta il comportamento del **clic** su un secondo menu radiale per le modalità (vedi sotto).
7. *(Opzionale)* imposta il **Giroscopio** su "Come mouse", attivato da un pulsante o dal tocco del trackpad, per una mira fine.
8. **Salva** e, se vuoi, **Esporta/Pubblica** come layout della community così che altri possano scaricarlo.

## Modalità di trasformazione su controller: Attiva/disattiva con tocco

Le **modalità** di trasformazione di Smart! — Spaziatura (`;`), Gradini (`I`), Sfalsamento (`Y`), Rotazione (`,`),
Ricetta (`U` su una fabbrica) — sono normalmente **da tenere premute per attivare**: tieni premuto il tasto mentre scorri.
Una selezione radiale di Steam Input è un *tocco* momentaneo, quindi un menu radiale non può tenere premuto un tasto per te. Questo è
lo scopo dell'impostazione **Attiva/disattiva modalità di trasformazione con tocco** *(Mod → Smart! →
Comportamento costruzione, disattivata per impostazione predefinita; aggiunta nella 34.2.0 —
[issue #482](https://github.com/majormer/SmartFoundations/issues/482))*.

Con l'impostazione **attiva**:

- **Tocca una volta un tasto modalità** → la modalità si **attiva** e rimane attiva. Scorri il trackpad destro
  (rotella del mouse) per regolare; il `Num 0` del menu radiale del tastierino numerico cambia comunque l'asse/destinazione della modalità.
- **Tocca di nuovo lo stesso tasto** → la modalità si **disattiva** e l'ologramma viene rilasciato.
- **Tocca un tasto di una modalità diversa** → **cambia** modalità direttamente — esattamente ciò che un menu radiale "Modalità Smart"
  desidera. Un singolo menu radiale con `;` `I` `Y` `,` `U` ti offre l'intera superficie modale, tocco dopo tocco.
- L'HUD mostra la modalità attiva nello stesso modo in cui lo fa per un tasto tenuto premuto, così vedi sempre cosa
  cambierà uno scorrimento.

Le azioni che rilasciano sempre una modalità bloccata (così non rimani bloccato in una): riporre lo strumento costruttore FICSIT,
uscire dalla modalità costruzione, passare a un **edificio diverso** o aprire qualsiasi pannello Smart!.
Posizionare un edificio e continuare con lo *stesso* edificio mantiene la modalità attiva — proprio come se tenessi premuto
il tasto durante il posizionamento.

Alcuni limiti da conoscere:

- `U` si blocca solo sulle **fabbriche** (Modalità Ricetta). Su separatori/unificatori, giunzioni, supporti e
  pali elettrici, `U` apre la vista delle impostazioni di connessione automatica e rimane da tenere premuto per l'uso — assegnalo a un
  paddle che puoi tenere premuto se usi spesso quella superficie (o usa il Pannello Smart, che copre tutto).
- Con l'impostazione **disattiva**, tutto si comporta esattamente come ha sempre fatto — tenute premute, più il
  gesto rapido di doppio tocco di un tasto tenuto premuto che cambia la destinazione. (Nella modalità attiva/disattiva con tocco, ritoccare esce
  dalla modalità invece; usa `Num 0` sul menu radiale del pad sinistro per cambiare destinazione.)
- **Se qualcosa sembra sbagliato, basta disattivare l'impostazione** — è completamente autonoma, e
  il comportamento classico di tenuta premuta ritorna istantaneamente. Poi, per favore, dicci in #help cosa è successo.

Il **Pannello Smart** (R5 → `K`) rimane l'alternativa a configurazione zero: ogni modalità e valore in un unico
modulo, senza tenere premuto, senza blocco, funziona indipendentemente da questa impostazione.

## Variante Steam Controller (originale)

Lo Steam Controller originale ha solo **due** paddle per la presa, una levetta
e due trackpad (quello di sinistra cliccabile), quindi si appoggia maggiormente al Pannello:

- **Presa sinistra** → `X` (modificatore asse) • **Presa destra** → `K` (Pannello Smart)
- **Trackpad sinistro (radiale clic)** → i numeri del tastierino numerico radiali (come sopra)
- **Trackpad destro** → rotella del mouse (regolazione in tempo reale) — è già il pad "mouse"
- Usa uno **Shift di modalità** (tieni premuta la presa sinistra) per esporre
  un secondo radiale per i tasti di modalità + smantellamento `Left Ctrl`

## Peculiarità note

- **I prompt di input possono sfarfallare** tra le icone del controller e della tastiera/mouse: i binding Smart!
  sono tasti della tastiera inviati da Steam Input, quindi Satisfactory rileva un input "misto". Solo cosmetico.
- **Lo scorrimento del trackpad può sembrare scattoso** (inversioni su/giù) a seconda delle impostazioni della Rotella del
  Mouse — prova ad abbassare la sensibilità della rotella o a impostare il pad come una
  *regione* di scorrimento della rotella anziché uno swipe. È in considerazione un'alternativa a swipe direzionale.
- Hai trovato qualcos'altro? Faccelo sapere in #help — questa pagina evolve con le tue segnalazioni.

## Crediti

La comunità ha aperto la strada — un grande ringraziamento a **BartekS**, il cui layout Steam
`Smart! combos` e la sperimentazione hanno plasmato la mappatura sopra, e a **The teacher** per aver spinto
per il gioco su Deck con fabbriche grandi. Se crei un layout migliore, condividilo in #help.

---

_Ultimo aggiornamento: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (bozza di rilascio)_

---

<!-- localized-navigation -->

**Smart!**

[Home](it-Home) · [Avvio rapido](it-Quick-Start) · [Video e tutorial](it-Videos-and-Tutorials) · [Comandi](it-Controls) · [Controller e Steam Deck](it-Controller-and-Steam-Deck) · [Pannello Smart e HUD](it-Smart-Panel-and-HUD) · [FAQ](it-FAQ) · [Galleria funzionalità](it-Feature-Gallery) · [Galleria costruibili](it-Buildable-Gallery)

**Funzionalità**

[Assistenza Smart](it-Smart-Assistance) · [Scalatura griglia](it-Grid-Scaling) · [Trasformazioni](it-Transforms) · [Auto-connessione](it-Auto-Connect) · [Auto-connessione assistita da nastro trasportatore verticale](it-Lift-Assisted-Auto-Connect) · [Griglie di nastri trasportatori verticali](it-Conveyor-Lift-Grids) · [Estrattori d'acqua](it-Water-Extractors) · [Progetti](it-Blueprints) · [Estensione](it-Extend) · [Camminata Smart](it-Smart-Walking) · [Ripristino Smart](it-Smart-Restore) · [Miglioramento Smart](it-Smart-Upgrade) · [Smantellamento Smart](it-Smart-Dismantle) · [Smart Camera](it-Smart-Camera) · [Integrazione fotocamera per autori di mod](it-Smart-Camera-Integration)

**Riferimenti**

[Glossario](it-Glossary) · [Edifici supportati](it-Supported-Buildings) · [Riferimento impostazioni](it-Settings-Reference) · [Compatibilità e multigiocatore](it-Compatibility-and-Multiplayer) · [FAQ](it-FAQ) · [Cronologia e crediti](it-History-and-Credits) · [Supporta lo sviluppo](it-Support-Development) · [Risoluzione dei problemi](it-Troubleshooting) · [Elenco di controllo screenshot](it-Screenshot-Checklist)
