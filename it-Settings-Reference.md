[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# Riferimento alle impostazioni

Questa pagina spiega a cosa servono le impostazioni di Smart!. I nomi possono variare leggermente tra le versioni.

Trovale dal **Menu principale → Mod → Smart!**. Le modifiche apportate qui **persistono tra i salvataggi e tra le sessioni**. (I tasti di scelta rapida sono separati — vedi [Controlli](it-Controls).)

## Auto-connessione nastri trasportatori

Usa queste impostazioni per controllare le anteprime dei nastri.

- Abilita o disabilita Auto-Connect dei nastri.
- Includi la logistica di tipo distributore come separatori e unificatori.
- Scegli il livello del nastro principale.
- Scegli il livello del nastro per le connessioni alle macchine.
- Scegli lo stile di instradamento: predefinito, curva o dritto.
- Scegli la gestione dell'altezza di connessione alle macchine: **Solo nastri**, **Nastro trasportatore verticale al distributore** o **Nastro trasportatore verticale all'Edificio**. Solo nastri è l'impostazione predefinita.
- Abilita il comportamento del supporto per nastri impilabile.

## Auto-connessione condutture

Usa queste impostazioni per controllare le anteprime delle condutture.

- Abilita o disabilita Auto-Connect delle condutture.
- Scegli il livello della conduttura principale.
- Scegli il livello della conduttura per le connessioni alle macchine.
- Scegli lo stile di instradamento: automatico, automatico 2D, dritto, curva, spaghetti o orizzontale-a-verticale.
- Scegli lo stile dell'indicatore della conduttura dove disponibile.

Le preferenze di connessione sono in tempo reale: le modifiche a livello, stile e instradamento aggiornano immediatamente l'anteprima. L'opzione Applica del posizionamento controlla la geometria della griglia separatamente.

## Auto-Connect degli Ipertubi

Un interruttore separato per le anteprime degli ipertubi, indipendente da Auto-Connect delle condutture.

- **Auto-Connect degli Ipertubi** — abilita o disabilita la connessione automatica degli ipertubi. **Attivo per impostazione predefinita.** (Aggiunto nella 33.1.0.)
- Scegli la modalità di instradamento degli ipertubi.

## Auto-Connessione Energia

Usa queste impostazioni per controllare le anteprime dei cavi di energia.

- Abilita o disabilita Auto-Connect dell'energia.
- Scegli la modalità di connessione.
- Imposta la portata della connessione.
- Riserva le connessioni ai pali in modo che Smart! non riempia ogni slot.
- **Collega in serie l'energia durante la Scalatura** — quando i Connettori di alimentazione potenziati sono sbloccati, scalare una fabbrica o un generatore lungo l'asse X di Smart collega ogni copia direttamente alla successiva invece di far passare un palo a ciascuna, corrispondendo al layout comune del collettore senza un passaggio di Estensione separato. Il Pannello Smart può sovrascriverlo per la costruzione attuale, e l'HUD riporta la scelta effettiva. Rispetta la capacità disponibile di ogni connettore. **Attivo per impostazione predefinita.** (Aggiunto nella 34.2.0.)

## Auto-Connect dei Progetti

Un interruttore separato per le giunzioni tra le copie scalate dei tuoi **propri** progetti — indipendente dall'Auto-Connessione di Nastri e Condutture sopra, così le copie dei progetti possono mantenere il cablaggio unito anche quando l'auto-connessione standard è disattivata.

- **Auto-Connessione Giunzioni Progetto** — attiva o disattiva l'auto-connessione di nastri trasportatori, condutture, Ipertubi, binari ferroviari, Percorsi Veicolari diretti e connessioni elettriche idonee tra le copie scalate dei progetti. **Attiva per impostazione predefinita.** (Aggiunto nella 34.2.0.)

Le connessioni elettriche alle giunzioni richiedono inoltre l'**Auto-Connessione Energia**. Ogni cavo utilizza una presa per palo della corrente compatibile con capacità disponibile; i fili interni e le due facce di una presa da parete contano separatamente.

## Limite di sicurezza per il posizionamento dei progetti

Il **Limite di sicurezza per il posizionamento dei progetti** sotto Comportamento di costruzione è abilitato per impostazione predefinita. Per un client multigiocatore remoto, blocca una griglia di progetti stimata con oltre 2.000 edifici, contando l'originale e tutte le copie. Puoi disabilitare questa impostazione in tempo reale per tentare un posizionamento più grande, con un rischio maggiore di congelamento, disconnessione e fallimento. Si applicano ancora i normali controlli di materiali, posizionamento e carico di costruzione. Costruisci in sezioni più piccole se un posizionamento viene rifiutato. Non è richiesto un ricaricamento del mondo.

## Impostazioni Predefinite Spaziatura Progetti

In **Comportamento Edifici**, **Spaziatura Predefinita X/Y/Z Progetto (m)** scegli lo spazio iniziale per ogni asse di una nuova sessione di costruzione di un progetto. Il valore predefinito è **1 m** e accetta **0-100 m**. Lo zero consente l'accostamento a filo; spazi molto brevi potrebbero non lasciare spazio per le giunzioni di nastri o condutture.

Le sostituzioni della spaziatura del pannello durano per la sessione di progetto corrente, incluse le posizioni ripetute. Selezionare un progetto diverso o riporre lo strumento costruttore avvia una nuova sessione con le tue impostazioni predefinite. Le code dei nastri trasportatori verticali non risolti idonei possono allineare le copie impilate utilizzando un unico spazio Z condiviso e pendenze dei nastri valide nativamente. Senza queste code, lo spazio Z predefinito rimane in uso. Vedi [Progetti](it-Blueprints). Le impostazioni vengono lette in tempo reale; non è necessario ricaricare il mondo.

## Comportamento Auto-Connessione

- **Portata Logistica Vicina** — quanto lontano separatori, unificatori, giunzioni per condutture e fori per condutture a pavimento raggiungono le porte degli edifici durante l'auto-connessione. Riducilo per impedire all'Auto-Connessione di raggiungere gruppi di edifici vicini. **Predefinito a 25 m** (il comportamento fisso precedente). (Aggiunto nella 34.2.0.)

## Estensione

- Attiva o disattiva l'Estensione.
- Attiva o disattiva la copia dell'energia durante l'Estensione dove supportato.
- Collega in serie l'energia da edificio a edificio lungo la corsia (una volta sbloccati i Connettori di alimentazione potenziati).
- Collega in serie l'energia su sorgenti senza pali quando si avvia un nuovo collettore.

## Scalatura

- Il Blocco Automatico al cambio griglia blocca l'ologramma dopo aver modificato la griglia, così un'anteprima grande non si muove accidentalmente. **Attivo per impostazione predefinita** (dalla 32.1.2) — disattivalo qui se preferisci che l'ologramma rimanga libero di riposizionarsi, e il tasto Blocco nativo rilascia qualsiasi blocco individuale.
- **Controlli Relativi al Giocatore** — fa sì che l'edificio segua la direzione in cui stai guardando invece degli assi bussola fissi: la rotella del mouse estende la costruzione verso dove sei rivolto, e il tastierino numerico diventa una bussola (lontano/verso, destra/sinistra, su/giù). Si applica a scalatura, spaziatura, gradini, sfalsamento e rotazione. **Disattivo per impostazione predefinita** — i tuoi controlli classici restano invariati finché non lo attivi, e il Pannello Smart rimane sempre su X/Y/Z fissi. Vedi [Controlli](it-Controls) per la spiegazione completa. (Aggiunto nella 34.1.0.)
- **Tocca per Alternare Modalità di Trasformazione** — tocca un tasto di trasformazione (Spaziatura, Gradini, Sfalsamento, Rotazione o Ricetta su un edificio) per attivare quella modalità; toccalo di nuovo per disattivarla; toccane uno diverso per cambiare modalità. Pensato per controller, Steam Deck e configurazioni di accessibilità — i menu radiali/touch di Steam Input inviano tocchi rapidi e non possono tenere premuto un tasto. Riporre lo strumento, cambiare edificio o aprire un pannello rilascia sempre la modalità. **Disattivo per impostazione predefinita** — il comportamento classico a pressione continua è intatto finché non lo attivi, e disattivare l’opzione lo ripristina istantaneamente. Vedi [Controller & Steam Deck](it-Controller-and-Steam-Deck) per le configurazioni dei menu radiali. (Aggiunto nella 34.2.0.)

## Incrementi di Scorrimento

Trovato sotto **Comportamento Edifici** nelle impostazioni della mod. Quanto cambia ogni scatto della rotella del mouse una trasformazione della griglia. Questi quattro incrementi sono condivisi dalla Scalatura Griglia, Estensione, Ripristino e Camminata Smart, quindi regolarli qui cambia la sensazione ovunque tu scorra per costruire. (Aggiunto nella 33.5.3.)

- **Incremento Spaziatura** (m) — metri di spaziatura aggiunti per scatto della rotella (anche spaziatura di Estensione e avanzamento di un segmento di Camminata).
- **Incremento Gradini** (m) — metri di gradino per scatto (anche salita di un segmento di Camminata).
- **Incremento Sfalsamento** (m) — metri di sfalsamento per scatto (anche spostamento di un segmento di Camminata).
- **Incremento Rotazione** (gradi) — gradi di rotazione per scatto (anche svolta di un segmento di Camminata).

I valori predefiniti sono 0,5 m e 5°. Gli incrementi di distanza accettano 0,1–8 m; la rotazione accetta 0,5–90°.

## Pannello Smart

- **Applica posizione immediatamente** controlla la geometria della griglia/trasformazione. Quando disattivato, Applica aggiorna l'anteprima; chiudendo si scartano le modifiche alla posizione non applicate.
- **Applica modifiche ai segmenti immediatamente** è il corrispondente controllo della geometria di Camminata.
- Le preferenze di connessione, le ricette e i controlli nativi degli edifici applicabili rimangono attivi e sono etichettati separatamente.
- Un Pannello spostato manualmente ricorda la sua posizione tra i salvataggi; usa il ripristino della posizione per riportarlo alla posizione originale.

## Miglioramento Smart

- **Preserva gruppi di smantellamento** è attivo per impostazione predefinita. Le sostituzioni supportate mantengono il loro gruppo originale; disattivarlo salta il trasferimento di Smart senza rimuovere l'appartenenza nativa.

## HUD

- Mostra o nascondi l'HUD.
- Cambia la scala dell'HUD.
- Cambia la posizione dell'HUD.
- Scegli uno dei sei temi dell'HUD.
- Inserisci **Modifica layout HUD dopo Riprendi**, poi sposta/ridimensiona, anteprima, salva o annulla.
- **Ripristina aspetto HUD** ripristina i valori predefiniti. L'aspetto dell'HUD e le posizioni dei pannelli si applicano a tutti i salvataggi in locale; l'ambito della fotocamera non li modifica.

## Ambiti Smart Camera 2.0

In **Mod → Smart! Camera**, le viste appaiono automaticamente sotto il nome del mod che le fornisce e della fotocamera, incluse le viste inattive. La vista integrata della pistola costruttrice ha un controllo di attivazione indipendente. La posizione per vista è normalizzata 0–1, la risoluzione è 64–2048 pixel per asse, la scala è 0.1–2, la frequenza di cattura è 5–60/sec e la luminosità è da −3 a +3 EV. Le distanze della fotocamera applicabili agli edifici sono 5–50 m. Le impostazioni della fotocamera si applicano immediatamente; le viste nascoste dai menu si aggiornano quando riprendi. **Tutti i salvataggi** modifica solo il campo modificato tra i profili globali e quelli salvati esistenti per quella fotocamera, incluso il mondo attuale. **Questo salvataggio** modifica solo il profilo di salvataggio nativo attuale. I campi non correlati e le altre fotocamere rimangono intatti.

**Usa suggerimenti mod** in Tutti i salvataggi reimposta quella fotocamera tra i salvataggi. **Usa impostazioni globali** in Questo salvataggio rimuove solo l'override attuale. La reimpostazione dell'inquadratura/distanza modifica solo quei due campi. Le modifiche al layout sono in anteprima fino al **Fatto / Blocca** condiviso; Annulla scarta le modifiche al layout/HUD in sospeso. Vedi [Smart Camera](it-Smart-Camera).

## Frecce

- Mostra o nascondi le frecce di direzione.
- Abilita l'animazione orbitale.
- Mostra o nascondi le etichette X/Y/Z.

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
