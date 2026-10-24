[English](Smart-Panel-and-HUD) · [Deutsch](de-Smart-Panel-and-HUD) · [Español](es-Smart-Panel-and-HUD) · [Français](fr-Smart-Panel-and-HUD) · [Italiano](it-Smart-Panel-and-HUD) · [日本語](ja-Smart-Panel-and-HUD) · [한국어](ko-Smart-Panel-and-HUD) · [Polski](pl-Smart-Panel-and-HUD) · [Português (Brasil)](pt-BR-Smart-Panel-and-HUD) · [Русский](ru-Smart-Panel-and-HUD) · [Türkçe](tr-Smart-Panel-and-HUD) · [简体中文](zh-Hans-Smart-Panel-and-HUD) · [繁體中文](zh-Hant-Smart-Panel-and-HUD) · [Български](bg-Smart-Panel-and-HUD) · [Magyar](hu-Smart-Panel-and-HUD) · [Norsk](no-Smart-Panel-and-HUD) · [Українська](uk-Smart-Panel-and-HUD) · [Tiếng Việt](vi-Smart-Panel-and-HUD) · [العربية](ar-Smart-Panel-and-HUD) · [فارسی](fa-Smart-Panel-and-HUD) · [ไทย](th-Smart-Panel-and-HUD)

> Le schermate condivise mostrano l’interfaccia in inglese.

# Pannello Smart e HUD

Premi **K** con un oggetto costruibile supportato selezionato. Gli strumenti di Smart condividono una finestra, con i controlli che si applicano all'edificio attuale.

![Schede attività condivise e controlli di posizionamento allineati](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Scegli un'attività

| Scheda | Usala per |
|---|---|
| **Scalatura** | Ripeti l'edificio selezionato e modifica la sua griglia, spaziatura, gradini, sfalsamento e rotazione |
| **Estensione** | Seleziona un modulo di fabbrica esistente corrispondente, ispeziona gli oggetti associati e ripeti |
| **Camminata** | Guida un percorso connesso, o riprendi un bus esistente compatibile |
| **Migliora** | Scansiona l'infrastruttura esistente, scegli un livello e rivedi i costi di sostituzione |
| **Ripristina** | Salva/carica Preset griglia o Moduli acquisiti |

Le attività disponibili seguono l'edificio selezionato. I binari delle Rotaie e i Percorsi Veicoli aprono direttamente Camminata e non offrono la normale Scalatura. La ricetta di una conduttura senza supporto può aprire Migliora; per iniziare o riprendere una camminata di condutture, equipaggia prima il **supporto impilabile** corrispondente.

Passare a Migliora sospende una camminata attiva. Passare a un'attività che scarterebbe un percorso non costruito chiede conferma. Leggi l'avvertimento prima di continuare; rifiutando si mantiene il percorso.

## Posizionamento e impostazioni in tempo reale

La Scalatura mantiene X/Y/Z in colonne allineate. Questi campi rimangono relativi all'edificio anche con i Controlli relativi al giocatore abilitati. Le frecce colorate mostrano le direzioni effettive.

**Applica immediatamente** controlla la geometria del posizionamento. Quando è disattivato, modifica la griglia e le trasformazioni, poi premi **Applica** per aggiornare l'anteprima nel mondo. Applica non costruisce nulla. Chiudere scarta le modifiche al posizionamento non applicate. **Ripristina** reimposta i controlli di posizionamento.

Le preferenze di connessione, le ricette di produzione e i controlli nativi dell'edificio applicabili sono **impostazioni in tempo reale**. Ad esempio, cambiare il routing delle condutture ricostruisce immediatamente la sua anteprima; la rotazione del supporto a parete modifica il supporto stesso. Sono etichettate separatamente e non aspettano il pulsante Applica del posizionamento. Controlla l'anteprima e il preventivo dei materiali prima di usare lo Strumento costruttore FICSIT.

## Guida e posizione della finestra

Passa il mouse su un piccolo pulsante **?** accanto a un'etichetta di edificio o sezione per la guida. Clicca per mantenere i dettagli espansi; clicca di nuovo per comprimerli. Ogni attività spiega il proprio flusso di lavoro.

Trascina la barra del titolo con il pulsante sinistro del mouse, o usa il gesto esistente di trascinamento con il pulsante destro. Un pannello spostato manualmente ricorda la sua posizione tra i salvataggi. Le impostazioni della mod offrono un ripristino della posizione.

## HUD durante la costruzione

L'HUD mostra il valore attivo, i conteggi della griglia colorati e i suggerimenti sui controlli rilevanti. **Controlli: Relativo all'edificio** o **Controlli: Relativo al giocatore** identifica come si comportano la rotellina e i tasti direzionali. L'etichetta descrive i controlli, non il tema visivo selezionato.

Durante la Camminata, l'HUD identifica la famiglia di percorsi e il segmento corrente. I suggerimenti cambiano per le operazioni sul percorso come avanzare, girare e salire. I controlli rimappati sono riflessi nei suggerimenti.

![HUD condiviso e editor della Camera con una singola azione Fatto / Blocca](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/layout-editor.png)

## Sposta, ridimensiona e personalizza il tema dell'HUD

Entra in **Modalità di modifica** del layout con **F8** per impostazione predefinita, oppure scegli **Modifica il layout dell'HUD dopo la ripresa** nelle impostazioni della mod. Trascina la barra del titolo dell'HUD per spostarlo e usa la maniglia di ridimensionamento o il campo Scala per cambiarne le dimensioni. Scegli tra i sei temi; la famiglia di font multilingue esistente viene mantenuta.

Con Smart Camera installato, la stessa sessione di modifica include le finestre della camera. **Fatto / Blocca** salva insieme le modifiche in sospeso al layout dell'HUD e della camera. **Annulla** o Esc scarta le modifiche in sospeso. L'input normale per la costruzione e il normale HUD di scalatura tornano disponibili quando l'editor si chiude.

L'aspetto dell'HUD e le posizioni dei pannelli si applicano **a tutti i salvataggi nella tua installazione**. Il selettore Tutti i salvataggi / Questo salvataggio dell'editor della Camera si applica solo alle preferenze della camera. **Ripristina l'aspetto dell'HUD** ripristina i valori predefiniti dell'HUD. Al di fuori della Modalità di modifica, l'HUD è bloccato e non intercetta i clic di costruzione.

Vedi [Controlli](it-Controls), [Camminata Smart](it-Smart-Walking), [Migliora Smart](it-Smart-Upgrade), [Ripristina Smart](it-Smart-Restore) e [Smart Camera](it-Smart-Camera).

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
