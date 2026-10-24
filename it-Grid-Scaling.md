[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> Le schermate condivise mostrano l’interfaccia in inglese.

# Scalatura Griglia

La Scalatura Griglia è la funzione principale di Smart!. Permette a un'anteprima dello strumento costruttore FICSIT di diventare molti edifici.

Usala per:

- Grandi piattaforme di Fondazioni.
- File di macchine.
- Muri di Deposito.
- Muri, Rampe, barriere e altri edifici semplici ripetuti.

![Conteggi della griglia e la relativa anteprima delle Fondazioni](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Come usarla

1. Equipaggia un edificio.
2. Mira dove vuoi posizionare il primo edificio.
3. Aumenta X, Y o Z finché l'anteprima non corrisponde al layout desiderato.
4. Clicca una volta per costruire l'intera griglia.

Smart! mostra l'anteprima completa prima di confermare. Ogni edificio copiato costa materiali.

## Controlli del Pannello, della rotella e della tastiera

- **Pannello:** apri **K → Scalatura**, inserisci i conteggi della **Griglia** X/Y/Z e usa il pulsante di direzione per ogni asse. Premi **Applica** se le modifiche di posizionamento immediate sono disattivate.
- **Rotella del mouse:** tieni premuto `X` per X, `Z` per Y o `X + Z` per Z, poi scorri.
- **Tastierino numerico:** usa `8/5` per X, `6/4` per Y e `9/3` per Z.

L'HUD in tempo reale riporta la griglia e la regolazione attiva. Relativo al giocatore cambia il modo in cui i controlli del mondo scelgono la direzione; il Pannello mantiene gli assi X/Y/Z della griglia. Vedi [Controlli](it-Controls) e [Trasformazioni](it-Transforms).

## Comprendere X, Y e Z

| Asse | In parole semplici |
|------|-------------------|
| X | Avanti/indietro dall'edificio di partenza |
| Y | Sinistra/destra dall'edificio di partenza |
| Z | Livelli su/giù |

La direzione esatta segue la rotazione dell'edificio. Se ruoti l'ologramma, la griglia ruota con esso.

## Valori negativi

Usa i pulsanti di direzione +/− per asse nel Pannello, o i controlli direzionali corrispondenti, per far crescere una griglia nella direzione opposta. Questo è utile quando il punto di partenza è sul lato opposto di un layout e vuoi che la griglia cresca verso di te.

Per l'intero flusso di lavoro di posizionamento dei nastri trasportatori verticali, vedi [Griglie di Nastri Trasportatori Verticali](it-Conveyor-Lift-Grids).

## Forme selezionate e assi speciali

I Nastri Trasportatori Verticali Mk.1–Mk.6 possono essere ripetuti dopo aver selezionato la prima estremità, l'altezza e la direzione superiore. Le copie mantengono la forma e il flusso del nastro trasportatore verticale; ognuna richiede il proprio attacco nativo idoneo. I pilastri nativi usano la loro inclinazione accettata per le copie e la spaziatura. I Supporti da parete per condutture e ipertubi seguono la rotazione del genitore selezionato, incluse le tratte verticali. Le frecce e i controlli relativi al giocatore usano lo stesso sistema di riferimento; il Pannello mantiene i campi X/Y/Z.

Le Travi mantengono la lunghezza e la modalità selezionate, le Scale a pioli mantengono la spaziatura nativa dei segmenti e le Piattaforme di lancio mantengono l'angolo di lancio selezionato. Le griglie di cartelli offrono supporti **Auto / Nessuno**; usa lo spostamento normale per posizionarli. Le autorizzazioni di montaggio e posizionamento native si applicano ancora.

## Grandi griglie

Smart! è progettato per scalare su larga scala. Le anteprime di grandi dimensioni utilizzano rappresentazioni più leggere dove supportato, e l'espansione di una griglia aggiunge la nuova parte — tutto ciò che hai già posizionato rimane al suo posto invece di ridisegnare l'intera anteprima. Passare direttamente a una griglia molto grande riempie i contenuti progressivamente in un paio di istanti invece di bloccarsi mentre tutto appare contemporaneamente. (Le griglie estremamente grandi sono comunque limitate da quanto il motore di gioco può gestire in un dato momento; Smart! ti avviserà mentre ti avvicini a quel limite. Se un posizionamento è troppo grande perché il gioco lo accetti in un singolo clic, Smart! ora lo rifiuta con un messaggio "Posizionamento troppo grande" invece di fallire silenziosamente — la tua anteprima rimane attiva, quindi riduci semplicemente la scala di uno o due gradini, posiziona e continua la griglia da lì.)

## Edifici supportati

Smart! funziona al meglio con gli edifici standard che hanno una dimensione nota e un comportamento di posizionamento normale. Alcuni ologrammi speciali di Satisfactory sono più complessi e potrebbero richiedere un supporto dedicato per Smart!.

Anche gli edifici a palo scalano — Palo per nastro trasportatore, Supporti per condutture e Supporto da parete per condutture — e Smart! mantiene la loro altezza (e l'angolo superiore di un supporto per condutture) lungo tutta la linea. Quando scalate una linea di supporti, Smart! può anche costruire la tratta del nastro o della conduttura tra di essi; vedi [Auto-Connect](it-Auto-Connect).

Le Prese da parete Mk.1-Mk.3 a singolo e doppio lato supportano la scalatura della griglia con un intervallo predefinito di 1 m. Le loro anteprime di energia rispettano la capacità di connessione di ogni faccia della presa.

Se un edificio non scala correttamente, prova prima un test più piccolo e segnala il nome dell'edificio in una segnalazione di problema.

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
