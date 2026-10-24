[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> Le schermate condivise mostrano l’interfaccia in inglese.

# Camminata di Smart

La modalità Camminata crea un percorso connesso un segmento alla volta. Usala per bus di nastri trasportatori, condutture, ipertubi, rotaie e percorsi per veicoli. Mostra l’anteprima del percorso prima della costruzione e addebita i costi dei materiali per la nuova costruzione.

![Camminata di condutture a tre corsie con una curva e una salita su una piattaforma libera](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## Avvia un nuovo percorso

1. Equipaggia un **Palo per nastro trasportatore impilabile**, un **Supporto per condutture impilabile** o un **Supporto per ipertubi impilabile** per quella famiglia. Per rotaie o percorsi per veicoli, seleziona l'oggetto costruibile standard corrispondente.
2. Punta verso una posizione di partenza valida, poi apri **K → Camminata**. Gli oggetti costruibili solo per percorsi aprono direttamente questa attività.
3. Aggiungi e guida i segmenti. Rivedi l'intera anteprima, poi usa lo strumento costruttore FICSIT per costruire.

## Riprendi un bus esistente

Tenere in mano una conduttura o un nastro trasportatore non è il punto di accesso. **Equipaggia il supporto impilabile corrispondente**, anche quando vuoi continuare da una conduttura o un nastro trasportatore esistenti.

1. Chiudi il Pannello ed equipaggia quel supporto.
2. Punta verso un **punto finale aperto** della linea esistente, o il suo supporto impilabile compatibile al punto finale.
3. Apri **K → Camminata** senza posizionare un nuovo supporto di partenza.
4. Controlla il riepilogo **Riprendi**: corsie, livelli e spaziatura dovrebbero descrivere il bus che intendevi continuare.
5. Avanza nel nuovo percorso e ispeziona le connessioni prima di costruire.

Smart può riconoscere una sezione trasversale regolare come quattro linee affiancate, un bus 3×3 o una griglia posizionata manualmente compatibile. La partenza deve essere orizzontale e i punti finali devono essere aperti e non ambigui. Gli accessori per muri/pavimenti sono esclusi. Un punto finale occupato o una disposizione irregolare non sono un valido obiettivo di ripresa. La continuazione può salire dopo la partenza orizzontale.

Le linee e i supporti esistenti rimangono in posizione; solo la nuova costruzione viene addebitata.

## Aggiungi corsie e lavora all'indietro

Aumenta il numero di corsie o livelli del bus ripreso per aggiungere più linee. Ad esempio, riprendi quattro corsie e cresci fino a sei: le quattro originali restano intatte, mentre Smart fornisce i supporti di partenza mancanti e i nuovi pezzi di percorso per le corsie aggiunte. L'espansione non è limitata a due corsie aggiuntive.

Dopo la costruzione, riprendi dall'inizio aperto di una corsia aggiunta e cammina all'indietro verso la sua sorgente. Il flusso del nastro trasportatore è preservato per corsia, inclusi i bus i cui nastri scorrono in direzioni opposte. Ispeziona le frecce di flusso; invertire la direzione in cui cammini non deve invertire la direzione di trasporto di un nastro trasportatore esistente.

## Guida e modifica

| Controllo | Operazione di camminata |
|---|---|
| Avanzamento / Scala X | Aggiungi un segmento; diminuisci per rimuovere l'ultimo segmento |
| Scala Y / Z | Regola le corsie / i livelli del bus dove supportato |
| Spaziatura | Distanza di avanzamento del segmento |
| Rotazione | Curva |
| Gradini | Salita o discesa |
| Sfalsamento | Spostamento laterale |

Vedi [Controlli](it-Controls) per i valori predefiniti. La camminata è **relativa al segmento**; la scalatura relativa al giocatore non cambia questi significati di percorso. Smart Camera può seguire il segmento principale mentre tu rimani all'inizio.

La scheda Camminata elenca **Avanzamento, Curva, Salita, Spostamento** e l'intestazione di **Uscita anteprima** di ogni segmento. Modifica un segmento precedente per rimodellare il resto dell'anteprima. Con **Applica modifiche al segmento immediatamente** disattivato, i valori visibili restano in sospeso fino ad Applica. Le opzioni di connessione come livello, instradamento e preferenze di flusso/stile supportate sono attive ed etichettate separatamente.

![Tabella dei segmenti di camminata, intestazione dell'anteprima e opzioni di connessione attive](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## Regole per famiglia

- I nastri trasportatori mantengono le restrizioni standard di flusso, campata e pendenza. Usa i nastri trasportatori verticali separatamente dove un nastro non può effettuare una salita.
- Le condutture e gli ipertubi seguono le proprie restrizioni di instradamento standard. Non hanno una direzione di flusso degli oggetti in stile nastro trasportatore.
- Le curve delle rotaie usano l'instradamento in stile standard e il **massimo di 100 m si applica alla traccia curva completa**, non solo alla distanza rettilinea tra i punti finali. Accorcia una curva o suddividila in più segmenti se necessario. Le linee separate mantengono paraurti ferroviari separati.
- I percorsi per veicoli sono percorsi diretti. Collega il punto finale libero appropriato e usa la corretta direzione di viaggio. Per testare un percorso finito con un veicolo, fornisci le connessioni alla stazione standard, il carburante, l'energia e la pianificazione di cui ha bisogno; un percorso visibile da solo non è un servizio di trasporto operativo.

## Costruisci o annulla

Spara per confermare il nuovo percorso. Materiali mancanti, costi di costruzione non risolti o un segmento non valido nativamente impediscono la costruzione; correggi l'anteprima prima di riprovare. Annulla o riponi per scartare un percorso non costruito. Il cambio di attività avvisa quando perderebbe quel percorso.

L'anteprima di camminata è locale e la costruzione viene verificata dal server in multiplayer. Gli oggetti di percorso esistenti rimangono edifici standard di Satisfactory. Vedi [Compatibilità e Multiplayer](it-Compatibility-and-Multiplayer).

## Esempi di anteprima di trasporto

![Una curva di Camminata delle Rotaie e il suo approccio su una piattaforma libera.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

Una curva di Camminata delle Rotaie e il suo approccio su una piattaforma libera.

![Una vista laterale sopraelevata separa il segmento dritto del Percorso Veicolare dalla sua continuazione curva.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

Una vista laterale sopraelevata separa il segmento dritto del Percorso Veicolare dalla sua continuazione curva.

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
