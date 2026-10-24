[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> Le schermate condivise mostrano l’interfaccia in inglese.

# Guida utente Smart Camera 2.0

> **Bozza non rilasciata.** Preparata per il rilascio coordinato di Smart! 35.0.0. Questo candidato non è compatibile con il pacchetto Smart! attuale su SMR. Smart Camera può funzionare da sola; la versione coordinata di Smart! è 35.0.0.

Smart Camera ti offre viste aggiuntive durante la costruzione. Segue un ologramma normale senza Smart!, accetta l'inquadratura della griglia/frontiera di Smart quando una versione compatibile di Smart! è attivo, e permette ad altri mod di fornire viste della fotocamera indipendenti. Non modifica le autorizzazioni di posizionamento, i costi delle risorse o i dati costruibili del tuo mondo.

## Inizia a usarlo

1. Carica una partita e seleziona un oggetto costruibile ordinario con la pistola costruttrice. La vista integrata segue quell'ologramma; i nastri trasportatori verticali usano la vista del punto finale.
2. Con una versione compatibile di Smart! installato e attivo, Smart fornisce la sua vista build-preview. Le viste equivalenti predefinite/Smart non appaiono due volte.
3. Apri **Mod → Smart! Camera** per configurare la vista integrata e le fotocamere registrate. I nomi leggibili delle mod e delle fotocamere di altri mod appaiono automaticamente dopo la registrazione nel mondo caricato; non sono richiesti ID digitati o profili manuali.
4. Disabilita **Vista integrata pistola costruttrice** se vuoi solo fotocamere fornite da altri mod. Le viste registrate hanno controlli Abilitato separati.

### Vista integrata con l'assistenza Smart! disattivata

![La vista integrata di Smart Camera segue un singolo ologramma di Ventola grande mentre l'assistenza alla costruzione di Smart! è disattivata.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

La vista integrata di Smart Camera segue un singolo ologramma di Ventola grande mentre l'assistenza alla costruzione di Smart! è disattivata.

In questo esempio Smart! è installato, ma l'assistenza per la sessione è disattivata. La vista sovrapposta è fornita da Smart Camera, non dalla telecamera della griglia di Smart!. Seleziona di nuovo l'edificio dopo aver disattivato l'assistenza.

## Controlli

| Controllo predefinito | Azione |
|---|---|
| `[` | Cambia l'angolo della telecamera dell'edificio attivo, incluso Off |
| Tieni premuto `]` + rotella del mouse | Regola la distanza della telecamera dell'edificio; scorri verso l'alto per avvicinarti, verso il basso per allontanarti |
| `F8` | Entra in Modalità di modifica del layout live |
| Trascina la barra del titolo di una finestra | Sposta quella finestra registrata |
| Trascina un angolo a L | Ridimensiona quella finestra registrata |
| **Fatto / Blocca** | Salva le modifiche al layout in sospeso e torna alla costruzione |

Riassegna le tre azioni della telecamera nella sezione nativa **Opzioni → Tasti → Controlli Smart! Camera**. Questi controlli non richiedono un tastierino numerico. Al di fuori della Modalità di modifica, la finestra non intercetta i normali clic di costruzione. Le mod che forniscono pose di telecamera assolute gestiscono i propri controlli di puntamento; i tasti di angolo/zoom della telecamera di costruzione non li sostituiscono.

## Angoli e nastri verticali

Le modalità di visualizzazione dell'edificio sono **Sinistra 45, Frontale 45, Destra 45, Indietro 45, Vista dall'alto, Vista orizzontale in avanti** e solo per i nastri verticali **Periscopio**; **Off** nasconde la vista dell'edificio. Periscopio guarda verso l'esterno dal punto finale del nastro trasportatore verticale selezionato, aiutandoti a verificarne la direzione e l'allineamento durante l'impostazione dell'altezza. Viene saltato quando si cicla un'anteprima normale non relativa a un nastro verticale. La distanza regolabile della telecamera dell'edificio è 5–50m.

Un override esplicito dell'angolo può sostituire l'inquadratura automatica del nastro verticale. Per ripristinare il comportamento automatico senza perdere il tuo layout, scegli **Usa inquadratura e distanza della mod** nel menu degli angoli per tutti i salvataggi, o **Usa inquadratura e distanza globali** per questo salvataggio. Modificare solo il layout preserva l'inquadratura e la distanza ereditate.

## Sposta e ridimensiona le viste

Premi **F8** mentre una vista è visibile. Ogni finestra attiva riceve il titolo della mod/telecamera e quattro maniglie agli angoli. Trascina per posizionarla dove ti aiuta nella costruzione; rilascia per completare il gesto di anteprima. La posizione della telecamera nel mondo e il posizionamento nativo dell'ologramma sono indipendenti dal rettangolo dello schermo della sovrapposizione.

![Barra del titolo del layout live e maniglie di ridimensionamento](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

L'editor utilizza l'ultimo ambito **Tutti i salvataggi / Questo salvataggio** selezionato, inizialmente Tutti i salvataggi. Scegli **Tutti i salvataggi / Questo salvataggio** nell'editor, o scegli l'ambito nelle impostazioni della telecamera prima di **Modifica layout finestra dopo Riprendi**. Cambiare l'ambito dell'editor mantiene le tue anteprime attuali. Una modifica esplicita per Tutti i salvataggi include questo salvataggio e qualsiasi altro profilo salvato esistente per quella telecamera. Spostare o ridimensionare con Tutti i salvataggi selezionati aggiorna la sua posizione e dimensione in quei profili. Altre impostazioni, come luminosità o Abilitato, mantengono i propri valori. Scegli Questo salvataggio per modificare il layout solo per questo mondo. Premi **Fatto / Blocca** per salvare tutte le modifiche in sospeso, o **Annulla** / Esc per scartarle. Quando Smart! è installata, le stesse azioni Fatto/Blocca e Annulla completano anche la sua anteprima dell'aspetto HUD; le preferenze HUD si applicano comunque tra i salvataggi. Premere di nuovo F8 salva ed esce. Le viste inattive rimangono nelle impostazioni, ma necessitano di un soggetto attivo per apparire nell'editor del layout live.

## Impostazioni e persistenza

Le telecamere registrate mostrano **Abilitato**, **Attivo/Inattivo**, X/Y dello schermo, larghezza/altezza, scala, frequenza di aggiornamento e luminosità. Le viste applicabili agli edifici mostrano anche angolo e distanza. I valori si applicano in tempo reale e vengono salvati immediatamente; non è richiesto ricaricare il mondo.

| Impostazione | Significato e intervallo |
|---|---|
| Posizione X / Y | Posizione dello schermo normalizzata 0–1 dall'angolo superiore sinistro |
| Larghezza / altezza | Dimensioni del target di rendering 64–2048 pixel per asse |
| Scala | Scala di visualizzazione 0.1–2; la dimensione effettiva dello schermo è dimensioni × scala |
| Frequenza di aggiornamento | 5–60 catture/sec; 20 è il suggerimento predefinito |
| Luminosità | Da -3 a +3 EV; i valori positivi schiariscono l'immagine. Riducila se l'immagine appare sbiadita. |
| Distanza vista edificio | 500–5000cm (5–50m), quando il consumatore usa gli angoli dell'edificio |

Inizia con i suggerimenti del consumatore, poi regola solo ciò che ti serve. Risoluzioni più alte, frequenze di aggiornamento e più viste attive possono aumentare il costo di rendering.

**Tutti i salvataggi** applica il campo modificato globalmente e agli override salvati esistenti di quella telecamera. Ad esempio, disabilitare una telecamera sotto Tutti i salvataggi la disabilita anche nel mondo attuale, anche se avevi precedentemente salvato un layout lì. Cambiare la luminosità non sovrascrive le posizioni delle finestre salvate, e cambiare la posizione non riabilita una telecamera disabilitata. **Questo salvataggio** modifica solo il profilo del salvataggio nativo caricato; altri salvataggi e valori globali non vengono toccati. Le modifiche successive usano l'ambito che scegli esplicitamente. Le preferenze sono locali alla tua installazione/giocatore; non sono impostazioni replicate per tutti sul server. Il nome di un salvataggio non è la chiave di identità, quindi non rinominare i file per gestire i profili della telecamera.

**Usa suggerimenti mod** sotto Tutti i salvataggi reimposta il profilo completo di quella telecamera in tutti i salvataggi, inclusi i suoi override salvati. **Usa impostazioni globali** sotto Questo salvataggio rimuove solo l'override di questo salvataggio. Altre telecamere non cambiano. L'opzione di ereditarietà inquadratura/distanza reimposta solo quei due controlli e preserva il layout. I profili numerici legacy mantengono le loro impostazioni esplicite finché non vengono regolate o reimpostate.

## Più mod

Ogni mod può registrare diverse telecamere con ID stringa stabili e con namespace. I nomi della mod e della telecamera sono visibili anche quando la vista non è attiva. Un soggetto mancante, una vista disabilitata o un menu nativo aperto possono renderla inattiva senza rimuoverne la voce dalle impostazioni.

La **Telecamera Ascensore Spaziale** di riferimento inclusa utilizza `SpaceElevatorCamera:player-look`. La sua origine rimane sopra l'Ascensore Spaziale nativo; ruotare il giocatore ruota la vista di 360°, e guardare in alto/basso cambia l'inclinazione. Il movimento del giocatore non la trasla. Se non c'è un ascensore, non viene renderizzata alcuna vista di riferimento. Questo è un consumatore di esempio separato, non un comportamento integrato della Telecamera né una dipendenza da Smart!.

![L'editor della disposizione mostra due viste indipendenti: l'anteprima di costruzione di Smart! e Space Elevator Camera. Le barre del titolo e le maniglie agli angoli identificano le viste in modifica.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

L'editor della disposizione mostra due viste indipendenti: l'anteprima di costruzione di Smart! e Space Elevator Camera. Le barre del titolo e le maniglie agli angoli identificano le viste in modifica.

La piccola vista di costruzione mantiene nell'inquadratura le due anteprime delle ventole, mentre la vista indipendente dell'Ascensore spaziale mostra un'altra parte del mondo. Sposta e ridimensiona ogni finestra separatamente in modalità modifica; **Fine / Blocca** salva la disposizione scelta.

## Menu, multigiocatore e risoluzione dei problemi

I menu nativi di pausa/interazione nascondono le immagini e sospendono le catture. La ripresa ripristina le viste idonee. La Modalità di modifica è l'eccezione deliberata per consentire di regolare i rettangoli in tempo reale.

Il rendering avviene su ogni client locale, inclusi i client standalone e multigiocatore; un server dedicato non renderizza queste viste. Utilizza pacchetti rilasciati compatibili come richiesto dal gestore delle mod. I salvataggi ordinari rimangono utilizzabili senza Telecamera o Smart!.

Se non appare alcuna vista, controlla l'elenco di registrazione del mondo caricato, lo stato Abilitato, l'interruttore integrato, il soggetto attivo e l'angolo (Off nasconde una vista dell'edificio). Se l'inquadratura del nastro trasportatore verticale differisce dalle aspettative, ripristina l'ereditarietà dell'inquadratura/distanza. Se la telecamera di un consumatore scompare, è possibile che quella mod non abbia più un soggetto valido. I problemi di avvio con schermo nero specifici dell'hardware e le segnalazioni più vecchie sull'ultimo edificio costruito rimangono tracciati separatamente; questa guida non promette che ogni problema grafico/di rete segnalato sia risolto.

Sviluppatori: consulta la [guida all'API del consumatore](it-Smart-Camera-Integration) e il [plugin di riferimento completo](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera).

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
