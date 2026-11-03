[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> Le schermate condivise mostrano l’interfaccia in inglese.

# Estensione

Estensione serve per copiare qualcosa che funziona già.

Invece di costruire un'altra fila vuota, punti a un modulo di fabbrica esistente e Smart! mostra l'anteprima della copia successiva di quel modulo.

## Quando usare Estensione

Usa Estensione quando hai già costruito:

- Un Costruttore con nastri e alimentazione.
- Un segmento di linea di Fonderia.
- Un modulo collettore.
- Un blocco di produzione collegato a condutture.

Lascia poi che Smart! continui il modello.

## Uso di base

1. Costruisci manualmente un modulo funzionante e equipaggia lo stesso tipo di edificio nello Strumento costruttore FICSIT.
2. Apri **K → Estensione** e premi **Seleziona sorgente**.
3. Clicca sull'edificio sorgente esistente nel mondo esterno al Pannello. Le sorgenti compatibili vengono evidenziate durante la selezione. **Esc** annulla la selezione; i clic all'interno del Pannello rimangono nell'interfaccia.
4. Controlla il nome della sorgente, gli oggetti associati e i conteggi di ripetizione. Usa **Cambia direzione** e i controlli di posizionamento per modellare l'anteprima.
5. Chiudi il Pannello, ispeziona le copie proposte e il preventivo dei materiali, poi usa lo Strumento costruttore FICSIT per costruire normalmente.

Selezionare una sorgente non costruisce nulla. Un errore mantiene l'anteprima precedente. Sostituire una sorgente o una posizione non banale non ancora costruita richiede una conferma prima di scartarla. La sorgente selezionata rimane fissata per l'ispezione fino a quando il posizionamento non viene annullato, costruito o la ricetta cambia.

**Scorciatoia al passaggio del mouse:** con l'edificio corrispondente selezionato, punta direttamente a una sorgente esistente per attivare automaticamente Estensione. L'HUD identifica la sorgente e mostra il tasto del Pannello corrente per **Estensione**. Puoi continuare a usare questa scorciatoia senza aprire la scheda.

La scheda è disponibile per gli edifici di fabbrica compatibili e gli Estrattori d'acqua. Se non è disponibile, equipaggia prima l'edificio sorgente corrispondente.

![La scheda Estensione identifica la sorgente selezionata e gli oggetti associati accanto ai controlli di posizionamento condivisi.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

La scheda **Estensione** mostra la Fonderia selezionata e i suoi oggetti associati. **Seleziona sorgente** sceglie un altro edificio corrispondente; **Cambia direzione** cambia il lato di continuazione. I controlli di griglia e trasformazione esistenti modellano le copie proposte. La sorgente solida rimane in posizione.

## Esempio di Estensione regolare

![Un modulo Estensione attivo accanto alla sua sorgente Fonderia esistente, con nastri e supporti per trasportatori copiati.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

La Fonderia solida è la sorgente esistente. La Fonderia, i nastri e i supporti ciano sono la copia proposta; l'HUD indica **Estensione 1×1**. Questa è un'anteprima non ancora costruita.

## Cambiare direzione

Quando Estensione è attiva, la rotella del mouse cicla la direzione di estensione finché non viene tenuto premuto un altro tasto di modalità Smart.

## Controlli del Pannello, della rotella e della tastiera

Avvia esplicitamente tramite **K → Estensione → Seleziona sorgente**, oppure usa la scorciatoia al passaggio del mouse. La scheda Estensione riutilizza i controlli di posizionamento per i conteggi della griglia, la spaziatura e le trasformazioni supportate. Puoi anche usare gli stessi controlli della rotella/tastierino numerico di [Scalatura griglia](it-Grid-Scaling). Senza un modificatore tenuto premuto, la rotella seleziona la direzione di Estensione. L'HUD runtime identifica il percorso/le righe e la regolazione attiva, così puoi verificare cosa cambierà prima di costruire.

## Estensione scalata

L'Estensione scalata combina Estensione con i controlli della griglia. Usala quando vuoi più copie o più righe dello stesso modulo.

Usa X per il percorso, Y per righe aggiuntive e **Z per i livelli verticali**. La spaziatura Z regola la distanza tra i piani. Ogni piano ripete il layout orizzontale di fabbrica e logistica catturato; Smart! non collega automaticamente nastri o condutture tra i piani.

Spaziatura, gradini e rotazione orizzontale possono modellare il risultato. Controlla ogni piano prima di costruire.

### Esempio di Estensione scalata

![Tre moduli Estensione scalata attivi accanto alla stessa sorgente Fonderia esistente.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

La stessa sorgente ora produce tre copie di moduli ciano, inclusi i loro percorsi di nastri e supporti. L'HUD indica **Estensione 3×1** e il preventivo dei materiali aumenta con le copie. La sorgente solida rimane in posizione.

## Estrattori d'acqua

Gli [Estrattori d'acqua](it-Water-Extractors) supportano Estensione e Ripristino orizzontali. Ogni copia deve superare gli stessi controlli di profondità dell'acqua e del terreno usati dalla scalatura. Questo non abilita griglie verticali di Estrattori d'acqua o il posizionamento libero di altri estrattori di risorse.

## Cosa copia Estensione

A seconda del modulo sorgente e del supporto attuale, Estensione può copiare:

- Edifici.
- Nastri e nastri trasportatori verticali.
- Separatori e unificatori.
- Condutture e giunzioni.
- Supporti per pavimento, impilabili, a parete e a soffitto associati ai nastri trasportatori, e supporti per pavimento, impilabili e a parete associati alle condutture.
- Ricette.
- Connessioni di energia.

Controlla sempre l'anteprima prima di costruire. Vengono copiate solo le parti collegate supportate; gli oggetti vicini non fanno automaticamente parte del modulo. Le copie mantengono le pose dei supporti catturati e le impostazioni selezionate.

Le ricette, i Frammenti di energia e i Somersloop copiati utilizzano l'inventario del giocatore che effettua il posizionamento. Gli oggetti già installati vengono mantenuti; se i frammenti o i Somersloop terminano, la macchina copiata potrebbe avere meno oggetti installati.

Su un server di ascolto, le operazioni di Estensione o Ripristino di un client mantengono le impostazioni e lo stato di costruzione separati dall'anteprima di costruzione selezionata dall'host. Entrambi i giocatori dovrebbero usare la stessa versione di Smart!.

## Curve e operazioni incomplete

Un'Estensione curva non può posizionare un modulo sulla sorgente o su una copia precedente. Se HUD segnala una sovrapposizione con una copia precedente, riduci il conteggio o modifica la rotazione, la spaziatura o i gradini. Questo controllo impedisce il posizionamento ripetuto dei moduli; non è un rilevatore di collisioni generale.

Le copie non duplicano il carico dai nastri trasportatori esistenti. Ispeziona i materiali preventivati e le connessioni risultanti. Se un'operazione segnala un'operazione incompleta, controlla il mondo prima di ripeterla; una parte già completata potrebbe rimanere.

## Controlla il layout catturato

L'Estensione preserva le forme dei percorsi catturati. Ispeziona l'intero modulo connesso così come il corpo della macchina prima di ripeterlo: tubi o nastri di origine lunghi possono attraversare le copie adiacenti se l'intervallo di ripetizione è troppo piccolo per quel layout.

Vedi la [Galleria delle funzionalità](it-Feature-Gallery) per esempi di layout di fabbrica connessi.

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
