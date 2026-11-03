[English](Smart-Upgrade) · [Deutsch](de-Smart-Upgrade) · [Español](es-Smart-Upgrade) · [Français](fr-Smart-Upgrade) · [Italiano](it-Smart-Upgrade) · [日本語](ja-Smart-Upgrade) · [한국어](ko-Smart-Upgrade) · [Polski](pl-Smart-Upgrade) · [Português (Brasil)](pt-BR-Smart-Upgrade) · [Русский](ru-Smart-Upgrade) · [Türkçe](tr-Smart-Upgrade) · [简体中文](zh-Hans-Smart-Upgrade) · [繁體中文](zh-Hant-Smart-Upgrade) · [Български](bg-Smart-Upgrade) · [Magyar](hu-Smart-Upgrade) · [Norsk](no-Smart-Upgrade) · [Українська](uk-Smart-Upgrade) · [Tiếng Việt](vi-Smart-Upgrade) · [العربية](ar-Smart-Upgrade) · [فارسی](fa-Smart-Upgrade) · [ไทย](th-Smart-Upgrade)

> Le schermate condivise mostrano l’interfaccia in inglese.

# Migliora Smart

Migliora Smart aiuta a sostituire le infrastrutture più vecchie dopo aver sbloccato livelli migliori.

Usalo quando vuoi migliorare molti nastri, trasportatori verticali, condutture o pali elettrici senza sostituirli uno per uno a mano.

## Cosa può migliorare

| Tipo | Supportato |
|------|-----------|
| Nastri trasportatori | Sì, Mk1-Mk6 |
| Trasportatori verticali | Sì, Mk1-Mk6 |
| Condutture | Sì, Mk1-Mk2 |
| Pali elettrici | Sì, Mk1-Mk3 |
| Prese da parete | Sì, Mk1-Mk3 |
| Trivelle | Solo miglioramento; mantieni il nodo di risorsa standard |
| Tralicci | Solo contesto di scansione/attraversamento |

## Flusso di base

1. Apri **K → Migliora** tenendo selezionato un edificio supportato. Nastri, condutture e fili/linee elettriche possono aprire direttamente questa attività.
2. Scegli una modalità di scansione.
3. Scansiona gli oggetti vicini o una rete connessa.
4. Scegli la famiglia e il livello di destinazione — e, in una scansione di rete, opzionalmente un singolo livello di origine da migliorare solo quello.
5. Rivedi il costo dei materiali.
6. Esegui il miglioramento.

I pali elettrici e le prese da parete aprono comunque il normale Pannello Smart quando selezionati, così possono essere scalati. Per migliorarli, apri Migliora Smart da un filo/linea elettrica o usa le modalità di scansione.

## Modalità di scansione

Migliora Smart può scansionare:

- Un raggio attorno a te.
- Tutta la mappa usando il raggio `0`.
- Una rete connessa a partire da un edificio ancoraggio.

L'attraversamento di rete è utile quando vuoi migliorare una linea di nastri, una linea di condutture o una rete elettrica senza toccare gli oggetti vicini non correlati. Per **Rete**, premi **Seleziona destinazione**, poi clicca sull'edificio previsto nel mondo fuori dal Pannello. Il Pannello stesso non lascia passare i clic. Un clic sulla destinazione completa la selezione; Esc la annulla. Un colpo non valido mantiene la destinazione precedente. Selezionare una nuova destinazione cancella la vecchia scansione e i costi dei materiali, quindi scansiona di nuovo prima di migliorare. Il livello selezionato non sceglie la rete di destinazione. L'attraversamento segue le condutture attraverso giunzioni a croce e a T e si aggiorna dopo un miglioramento.

## Selezione da livello a livello

Una scansione di rete elenca i livelli trovati nel percorso connesso e ti permette di scegliere quali migliorare:

- Clicca su un livello specifico — ad esempio **Mk.2** — per migliorare **solo** quel livello al tuo obiettivo. Passa i tuoi nastri Mk.2 a Mk.3 e lascia intatti gli Mk.4.
- Scegli **Tutti i livelli** per portare ogni livello diverso di nastro, trasportatore verticale o conduttura al livello di destinazione selezionato. Questo può migliorare alcuni livelli e degradarne altri nello stesso percorso.

Questo corrisponde al controllo del livello già presente nella scansione a raggio.

## Degradare la Logistica

Scegli un livello di destinazione inferiore sbloccato per degradare nastri, trasportatori verticali o condutture. Una riga di livello di origine specifico cambia solo quel livello; **Tutti i livelli** cambia ogni livello logistico diverso nella rete selezionata.

I pali elettrici e le prese da parete rimangono solo migliorabili, anche in una selezione Tutti i livelli. Le degradazioni usano la stessa contabilità di costi di sostituzione e rimborsi descritta sotto.

## Costi e Rimborsi

Migliora Smart calcola il costo del nuovo oggetto e sottrae il rimborso dell'oggetto vecchio. Usa il tuo inventario e il deposito centrale secondo le tue preferenze normali.

Se c'è un eccesso dai rimborsi, Smart! può generare una cassa di smantellamento vicino a te.

## Mantieni i gruppi di smantellamento

**Preserva i gruppi di smantellamento** è attivo per impostazione predefinita. Le sostituzioni supportate mantengono il loro gruppo Smart originale, inclusi i gruppi con un solo edificio. La proprietà nativa del Progettatore viene mantenuta all'interno di un Progettatore. Disattivando l'opzione si salta il trasferimento di appartenenza di Smart; non rimuove l'appartenenza già preservata dalla sostituzione nativa.

Le famiglie di trivelle e di energia/capacità sono aggiornabili solo in avanti. I downgrade della logistica restano disponibili per nastri, nastri trasportatori verticali e condutture. Una sostituzione rifiutata o risorse insufficienti lasciano l'edificio originale in posizione.

## Avvertenza sui nastri trasportatori

Smart! coordina la sostituzione di nastri e nastri verticali con la proprietà nativa dei nastri trasportatori e il trasferimento degli oggetti. Il carico esistente appartiene all'operazione di sostituzione; non deve essere duplicato o scartato. Un preflight fallito lascia l'originale intatto. Una volta iniziata la costruzione, un'operazione incompleta o annullata non è una promessa di un completo rollback. Se Smart! segnala un'operazione incompleta, ispeziona il risultato e conserva il log di gioco prima di riprovare. Un salvataggio/ricaricamento non è una riparazione garantita.

## Esempi in gioco

![Un risultato Raggio selezionato mostra il livello di destinazione e i costi/rimborsi dei materiali prima di Migliora.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-materials.png)

Un risultato Raggio selezionato mostra il livello di destinazione e i costi/rimborsi dei materiali prima di Migliora.

![Migliora Rete ha un nastro trasportatore esistente selezionato e risultati di scansione popolati. La scansione non consuma materiali.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-network.png)

Migliora Rete ha un nastro trasportatore esistente selezionato e risultati di scansione popolati. La scansione non consuma materiali.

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
