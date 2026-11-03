[English](Auto-Connect) · [Deutsch](de-Auto-Connect) · [Español](es-Auto-Connect) · [Français](fr-Auto-Connect) · [Italiano](it-Auto-Connect) · [日本語](ja-Auto-Connect) · [한국어](ko-Auto-Connect) · [Polski](pl-Auto-Connect) · [Português (Brasil)](pt-BR-Auto-Connect) · [Русский](ru-Auto-Connect) · [Türkçe](tr-Auto-Connect) · [简体中文](zh-Hans-Auto-Connect) · [繁體中文](zh-Hant-Auto-Connect) · [Български](bg-Auto-Connect) · [Magyar](hu-Auto-Connect) · [Norsk](no-Auto-Connect) · [Українська](uk-Auto-Connect) · [Tiếng Việt](vi-Auto-Connect) · [العربية](ar-Auto-Connect) · [فارسی](fa-Auto-Connect) · [ไทย](th-Auto-Connect)

> Le schermate condivise mostrano l’interfaccia in inglese.

# Auto-connessione

L'auto-connessione tenta di creare nastri trasportatori, condutture, ipertubi e linee elettriche per un'anteprima Smart! quando la connessione è ovvia.

È intenzionalmente cauto. Se Smart! non è sicuro che la connessione sia valida, la salta invece di creare un layout disordinato o rotto.

## Dove modificare le connessioni

Apri **K → Scalatura** e usa la sezione **Auto-connessione** applicabile per il costruibile selezionato. Per i costruibili logistici supportati, `U` apre le impostazioni di connessione. I valori predefiniti globali si trovano in **Opzioni → Impostazioni mod → Smart!**; le scelte per l'anteprima attuale sono nel Pannello. Le preferenze di connessione si aggiornano in tempo reale, indipendentemente da **Applica immediatamente**.

Usa il Pannello, la rotellina o il tastierino numerico per modellare la griglia; ispeziona le connessioni generate e le frecce di direzione nel mondo prima di costruire. HUD riporta i valori di posizionamento invece di fornire un altro modulo per le impostazioni di connessione. Vedi [Comandi](it-Controls) per i tasti predefiniti e il comportamento relativo al giocatore.

## Auto-connessione nastri trasportatori

Usa l'auto-connessione nastri trasportatori durante la scalatura:

- Separatori.
- Unificatori.
- Supporti per trasportatori.
- File di macchine con input o output vicini.

Smart! può previsualizzare nastri trasportatori tra distributori compatibili e dai distributori alle macchine vicine.

Vedi la guida passo-passo [Auto-connessione assistita da nastro trasportatore verticale](it-Lift-Assisted-Auto-Connect).

### Diramazioni del distributore

Una diramazione di un separatore o di un unificatore deve essere rivolta verso la connessione della macchina che serve. Smart! consente una sola diramazione per fabbrica e non invia due diramazioni verso lo stesso lato di una fila di macchine. File di macchine opposte possono utilizzare diramazioni opposte. Queste regole si applicano anche alle varianti Smart, Programmabile e Priorità. Ruota o riposiziona il distributore se la porta desiderata è rivolta nella direzione opposta; una porta inutilizzata rivolta nella direzione opposta è normale e non produce di per sé un avviso.

### Connessioni alle macchine assistite da nastro trasportatore verticale

Scegli **Solo nastri** (predefinito), **Nastro trasportatore verticale al distributore** o **Nastro trasportatore verticale all'Edificio** nel Pannello o nelle impostazioni globali di auto-connessione nastri trasportatori. Le opzioni con nastro trasportatore verticale gestiscono la differenza di altezza mantenendo il livello del nastro piatto alla connessione della macchina. Usa lo sfalsamento e la scalatura Z per posizionare separatori o unificatori a diverse altezze e distanze lungo una linea di Produttori.

Smart riutilizza le regole esistenti di selezione delle porte, preserva il flusso e addebita i costi per i nuovi nastri trasportatori verticali e nastri trasportatori. Gli agganci diretti nativi corrispondenti non richiedono nastri trasportatori extra e non ne addebitano il costo. Un nastro trasportatore verticale non bypassa gli sblocchi, le regole di aggancio native o un percorso non valido.

![Trasportatore verticale presso l'edificio: le anteprime ciano di nastri e trasportatori verticali collegano gli separatori rialzati agli ingressi dei Costruttori esistenti.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

Trasportatore verticale presso l'edificio: le anteprime ciano di nastri e trasportatori verticali collegano gli separatori rialzati agli ingressi dei Costruttori esistenti.

## Auto-connessione condutture

Usa l'auto-connessione condutture durante la scalatura:

- Giunzioni per condutture.
- Supporti per condutture (da terra e da parete).
- Macchine per liquidi.
- Cisterne per liquidi.

Smart! può previsualizzare connessioni di condutture dove gli endpoint delle condutture sono compatibili.

**I supporti per condutture scalati creano una tratta di conduttura.** Quando scalate una linea di Supporti per condutture o Supporti da parete per condutture, Smart! installa una tratta di conduttura connessa tra le copie — nello stesso modo in cui una linea scalata di Palo per nastro trasportatore crea una tratta di nastro trasportatore. Il fluido scorre attraverso l'intera tratta e il punto di aggancio di ogni supporto rimane libero, quindi puoi ancora collegare manualmente una conduttura. L'altezza del supporto da terra e l'angolo del pezzo superiore si estendono a tutta la linea, quindi una tratta inclinata rimane coerente.

Le condutture generate ereditano la verniciatura da una conduttura sorgente connessa. Un raccordo eredita la verniciatura solo se le condutture connesse hanno la stessa verniciatura; spostare un'anteprima su una connessione senza sorgente di verniciatura ripristina la verniciatura originale.

Le impostazioni di connessione sono in tempo reale: modificare il livello, lo stile o il percorso della conduttura aggiorna immediatamente l'anteprima. **Applica immediatamente** controlla la geometria della griglia, non queste preferenze.

![Una griglia ruotata di Supporti da parete per condutture con l'anteprima della conduttura di collegamento.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Una griglia ruotata di Supporti da parete per condutture con l'anteprima della conduttura di collegamento.

### Diramazioni delle giunzioni per condutture

Le diramazioni delle giunzioni per condutture seguono le stesse regole di orientamento e lato macchina. Le porte delle giunzioni a T e a croce mantengono le loro direzioni effettive quando ruotate. Smart! ignora una diramazione inadatta mantenendo le connessioni valide. I controlli sulla lunghezza del percorso e sulla pendenza dei nastri trasportatori utilizzano i limiti di costruzione nativi applicabili, anziché un limite universale di 25 m per le condutture o di 30 gradi per i nastri.

## Auto-connessione ipertubi

Usa l'auto-connessione ipertubi durante la scalatura:

- Supporti per ipertubi impilabili.
- Supporti da parete per ipertubi.

**I supporti per ipertubi scalati creano una tratta di ipertubo.** Quando scalate una linea di Supporti per ipertubi impilabili, Smart! posiziona una tratta di ipertubo connessa tra le copie — nello stesso modo in cui una linea scalata di Palo per nastro trasportatore crea una tratta di nastro trasportatore o i Supporti per condutture creano una tratta di conduttura. La tratta segue la spaziatura e l'altezza della linea e può salire ripidamente, e il punto di aggancio di ogni supporto rimane libero, quindi puoi ancora collegare manualmente un ipertubo.

L'auto-connessione ipertubi ha la sua **propria attivazione e modalità di percorso**, indipendente dalle condutture — impostale dal Pannello Smart, dalle impostazioni di auto-connessione durante la costruzione (tieni premuto `U`) o dalla configurazione del mod. Vedi [Riferimento impostazioni](it-Settings-Reference).

## Tratte di supporti da parete ruotati

I figli dei supporti da parete per condutture e ipertubi seguono la rotazione completa del genitore. La **Rotazione parete** del Pannello offre **passi di 45°** nativi, inclusa una tratta verticale. Questo è separato dalla Rotazione della griglia, che piega una sequenza di copie.

Nei controlli Relativi all'Edificio, Y segue la direzione della parete ruotata. Nei controlli Relativi al Giocatore, l'input verticale segue la direzione supportata più verticale: per una parete verticale, **X+Z + rotella** estende la fila verticalmente mentre **Z + rotella** la estende lateralmente. Il Pannello mantiene le colonne X/Y/Z; usa le frecce per vedere quegli assi. I connettori a parete per i nastri trasportatori mantengono le loro restrizioni di orientamento standard e usano i nastri trasportatori verticali per il trasporto verticale.

![Le copie del Supporto da parete per ipertubi mantengono l'angolo selezionato, con un'anteprima del percorso di collegamento.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Le copie del Supporto da parete per ipertubi mantengono l'angolo selezionato, con un'anteprima del percorso di collegamento.

## Auto-Connessione Energia

Usa l'Auto-Connessione Energia quando ridimensioni:

- Pali elettrici.
- Prese da parete a singolo e doppio lato, Mk.1-Mk.3.
- File di macchine alimentate.

Smart! può collegare i pali elettrici a pali vicini e, a seconda delle impostazioni e della capacità, collegare le macchine ai pali elettrici. La modalità automatica unisce una catena continua attraverso griglie di prese orizzontali e verticali. Le prese a doppio lato contano separatamente gli slot disponibili su ogni faccia e possono alimentare edifici non collegati vicini da una qualsiasi delle due facce. La portata standard dei cavi e le capacità delle prese dipendenti dagli sblocchi si applicano ancora.

## Se una Connessione è Mancante

Controlla:

- L'Auto-Connessione è abilitata nel Pannello Smart.
- Il livello del nastro, della conduttura o dell'energia è disponibile.
- La distanza è ragionevole.
- I connettori sono rivolti in direzioni compatibili.
- I pali elettrici hanno ancora slot di connessione liberi.

Alcuni layout richiedono comunque una connessione manuale in seguito. È normale.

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
