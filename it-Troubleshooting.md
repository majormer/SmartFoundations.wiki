[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# Risoluzione dei problemi

Per domande comuni più ampie provenienti da Discord e la cronologia delle versioni, consulta la [FAQ](it-FAQ).

## I controlli di Smart! non fanno nulla

Controlla:

- Stai tenendo lo Strumento costruttore FICSIT.
- Hai un ologramma di un edificio attivo.
- I controlli di Smart! sono ancora assegnati in Opzioni > Assegnazione tasti > "Controlli Mod Smart!".
- Non stai scrivendo in una casella di ricerca o in un'altra interfaccia.
- La mod Smart! è abilitata.

Tasto predefinito del pannello: `K`.

## La rotella del mouse ruota invece di scalare

È il comportamento previsto quando nessuna modalità Smart è attiva. Smart! lascia la rotella del mouse alla rotazione nativa a meno che tu non tenga premuto un modificatore Smart o un tasto modalità.

Per scalare con la rotella del mouse:

- Tieni premuto `X` per X.
- Tieni premuto `Z` per Y.
- Tieni premuto `X + Z` per Z.

Per regolare le trasformazioni con la rotella del mouse:

- Tieni premuto `;` per Spaziatura.
- Tieni premuto `I` per Gradini.
- Tieni premuto `Y` per Sfalsamento.
- Tieni premuto `,` per Rotazione.

## Auto-Connect ha saltato qualcosa

Auto-Connect salta le connessioni quando non può effettuarle in sicurezza.

Quando ciò accade, l'HUD di Smart! mostra un breve riepilogo mentre miri — ad esempio, *"2 connessioni nastro saltate: troppo ripide"* — così puoi vedere che qualcosa non si è connesso e perché. Alcuni percorsi di Auto-Connect omettono la connessione non valida; i flussi di lavoro che richiedono un percorso completo e validato possono bloccare l'intera posizione. Leggi il messaggio di anteprima attuale e i costi.

Nastri e condutture si connettono ovunque il gioco ti permetterebbe di posizionarli manualmente, quindi "troppo ripido" o "forma non valida" appare ora solo quando il nastro trasportatore o la conduttura non possono davvero essere instradati — non solo perché i connettori sono ad un angolo scomodo. Se una connessione viene saltata, di solito significa che lo stesso nastro o conduttura manuale non verrebbe costruito.

Motivi comuni:

- Auto-Connect è disabilitato.
- L'impostazione del livello non è corretta.
- Il connettore è **troppo lontano**.
- Il nastro è **troppo ripido** per essere costruito (il gioco stesso rifiuterebbe il nastro trasportatore).
- La forma del nastro è **non valida** (la curva instradata non può essere costruita).
- La direzione del connettore è incompatibile.
- Una **corsia** tra distributori non ha potuto essere completata.
- Il palo elettrico non ha slot di connessione liberi.

Se una connessione viene saltata perché troppo ripida o troppo lontana, spostare leggermente la griglia più lontano dall'edificio, o ridurre l'offset di altezza tra i livelli, di solito la riporta nel raggio. Prova a posizionare un layout di prova più piccolo per vedere quale parte sta confondendo l'anteprima.

## Estensione non si avvia

Controlla:

- Estensione è abilitata.
- Stai mirando a un edificio sorgente esistente.
- Stai tenendo un edificio compatibile.
- C'è spazio nella direzione in cui Smart! sta cercando di estendere.
- Non hai premuto due volte `Num 0` per disabilitare Auto-Connect ed Estensione di Smart per la sessione.

## L'aggiornamento di Smart sembra bloccato o rischioso

Per grandi aggiornamenti di nastri e nastri trasportatori verticali, attendi un momento dopo che l'aggiornamento è terminato. Le reti di nastri trasportatori possono richiedere tempo per stabilizzarsi.

Se le diagnostiche sembrano ancora errate dopo un aggiornamento molto grande, salva e ricarica prima di provare altre azioni di riparazione.

## Camminata non è disponibile mentre si tiene una conduttura o un nastro

Chiudi il Pannello, equipaggia il **supporto impilabile** compatibile, mira a un punto finale esistente aperto, poi riapri **K → Camminata**. Controlla il riepilogo Riprendi. Non posizionare prima un nuovo supporto iniziale. Gli accessori per pareti/pavimenti e i punti finali ambigui o occupati non possono avviare un bus ripreso. Vedi [Camminata Smart](it-Smart-Walking).

## Camera abilitata o layout sembra invariato

I menu nativi nascondono le immagini della camera. Riprendi dopo aver modificato Abilitato. In Camera 2.0, una modifica esplicita a **Tutti i salvataggi** include le sostituzioni salvate per il mondo attuale; scegli **Questo salvataggio** per un'eccezione locale. Le impostazioni del menu vengono salvate immediatamente, mentre le modifiche al layout trascinato/HUD richiedono **Fatto / Blocca**. L'azione condivisa Annulla scarta le modifiche al layout in sospeso. Non è necessario ricaricare il mondo per queste impostazioni.

## Segnalazione dei problemi

Quando segnali un problema, includi:

- Cosa stavi cercando di costruire.
- Il nome dell'oggetto costruibile.
- La dimensione della griglia.
- Quale funzione di Smart era attiva.
- Se erano coinvolti Auto-Connect o Estensione.
- Giocatore singolo o multigiocatore.
- Host o client, se in multigiocatore.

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
