[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> Le schermate condivise mostrano l’interfaccia in inglese.

# Progetti Smart!

Ripeti un Progetto salvato in una griglia Smart e collega gli endpoint compatibili tra copie adiacenti. Ogni copia rimane un Progetto standard separato; Smart aggiunge le connessioni tra di loro al costo di costruzione normale.

## Progetta le connessioni che intendi fare

Lascia **code aperte** ai bordi che vuoi collegare: estremità di nastri, condutture, Ipertubi o rotaie, o endpoint direzionali dei Percorsi Veicolari. Una porta di una macchina o di un distributore di per sé non è una richiesta di collegare ogni porta corrispondente nelle vicinanze. Mantieni endpoint chiari e compatibili e controlla l'anteprima.

1. Salva il modulo ripetibile nel Progettatore standard.
2. Seleziona quel Progetto nello Strumento costruttore FICSIT.
3. Aumenta la griglia e regola la spaziatura.
4. Ispeziona le anteprime delle giunture e il costo totale dei materiali, poi costruisci.

## Giunture supportate

| Famiglia | Cosa controllare |
|---|---|
| Nastri | Code aperte compatibili e flusso degli oggetti; limiti standard di campata, curva e pendenza |
| Condutture | Estremità aperte corrispondenti; limiti standard di instradamento e lunghezza |
| Ipertubi | Estremità aperte compatibili; un percorso continuo e un ingresso alimentato per il viaggio |
| Rotaie | Endpoint corrispondenti liberi; curve valide standard con un limite di 100 m per l'intera spline |
| Percorsi Veicolari | Estremità libere direzionali compatibili; mantieni la direzione di viaggio e la validità standard del percorso |
| Energia | Prese idonee corrispondenti con capacità; abilita anche l'Auto-Connessione Energia |

Le connessioni possono unire file e colonne adiacenti. Gli endpoint verticali di condutture/Ipertubi possono unire copie impilate compatibili. Le connessioni interne esistenti sono preservate; gli endpoint occupati, ambigui o non validi non danno il permesso di inventare un percorso.

## Impila i Progetti usando code di nastri trasportatori verticali

Senza code di nastri trasportatori verticali idonee, le copie impilate usano la **spaziatura Z** predefinita configurata.

Con le code dei nastri trasportatori verticali, Smart cerca endpoint di nastri trasportatori verticali non risolti compatibili rivolti in direzioni opposte con flusso del nastro compatibile. Tenta di allineare le copie impilate usando **una spaziatura Z condivisa per l'intera griglia**. Un nastro di collegamento può avere una leggera pendenza quando le regole standard del nastro lo consentono; gli endpoint non devono formare una linea retta perfettamente livellata.

Non è un offset Z separato per ogni corsia, e non collega ogni porta della macchina. Code in conflitto o ambigue non possono definire diverse altezze di livello. Controlla la spaziatura selezionata e l'anteprima della giuntura piuttosto che assumere che ogni coda possa essere unita. Il posizionamento dei nastri trasportatori verticali, la pendenza del nastro, la lunghezza, gli sblocchi e i materiali mantengono le restrizioni standard.

## Spaziatura e impostazioni

Sotto **Comportamento Edificio**, imposta valori separati di **Spaziatura Predefinita Progetto X/Y/Z (m)**. I valori predefiniti sono 1 m; 0 consente la piastrellatura a filo. La spaziatura attuale del Pannello ha la precedenza per la sessione del Progetto; cambiando Progetto o riponendo lo strumento si ripristinano i valori predefiniti configurati. L'allineamento delle code dei nastri trasportatori verticali può determinare un intervallo Z condiviso per layout impilati idonei come descritto sopra.

**Auto-Connessione Giunture Progetto** è indipendente dalla normale Auto-Connessione Nastri/Condutture nelle vicinanze. Le giunture di energia richiedono inoltre l'**Auto-Connessione Energia**. I fili interni contano verso la capacità delle prese, e ogni faccia della presa da parete ha i propri slot. Circuiti interni separati rimangono separati.

## Proprietà, limiti e multigiocatore

Ogni copia rimane indipendentemente smontabile. All'interno di un Progettatore standard, la costruzione Smart permessa appartiene a quel Progettatore; Smart non concede il permesso di posizionare un edificio che il Progettatore rifiuta.

Il **Limite di sicurezza per il posizionamento dei progetti** sotto Comportamento di costruzione è abilitato per impostazione predefinita. Per un client multigiocatore remoto, blocca una griglia di progetti stimata con oltre 2.000 edifici, contando l'originale e tutte le copie. Puoi disabilitare questa impostazione in tempo reale per tentare un posizionamento più grande, con un rischio maggiore di congelamento, disconnessione e fallimento. Si applicano ancora i normali controlli di materiali, posizionamento e carico di costruzione. Costruisci in sezioni più piccole se un posizionamento viene rifiutato.

Il multigiocatore usa la validazione autorevole e i costi normali. Un endpoint modificato o risorse insufficienti possono invalidare un'anteprima precedentemente valida. Vedi [Auto-Connessione](it-Auto-Connect) e [Compatibilità e Multigiocatore](it-Compatibility-and-Multiplayer).

## Esempio di code di nastri trasportatori verticali impilate


![Due piani di fabbrica realizzati con progetti, ciascuno con un Costruttore e trasportatori verticali esterni. Smart! collega il trasportatore verticale di uscita del piano inferiore a quello di ingresso del piano superiore.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

Due piani di fabbrica realizzati con progetti, ciascuno con un Costruttore e trasportatori verticali esterni. Smart! collega il trasportatore verticale di uscita del piano inferiore a quello di ingresso del piano superiore.

Posiziona i trasportatori verticali all'esterno del piano della fabbrica, in modo che colonne e alloggiamenti non interferiscano con gli edifici ripetuti. Lascia aperte estremità di ingresso e uscita compatibili ai confini dei piani. Smart! può usarle per scegliere una distanza comune tra i piani e collegare le copie. L'immagine mostra la disposizione dei collegamenti; le ricette di produzione e l'alimentazione elettrica devono ancora essere configurate.

## Collegamenti tra progetti di Rotaie e Percorso del veicolo

![In primo piano, Smart! collega due moduli di progetto di Rotaie tramite il segmento centrale. Sono visibili entrambe le estremità esterne ed entrambe le giunzioni.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

In primo piano, Smart! collega due moduli di progetto di Rotaie tramite il segmento centrale. Sono visibili entrambe le estremità esterne ed entrambe le giunzioni.

Lascia un'estremità libera delle Rotaie in corrispondenza di ogni confine previsto. Il binario di collegamento deve rispettare i limiti di curvatura e lunghezza del gioco. L'allineamento visivo non basta: verifica che l'anteprima colleghi davvero entrambe le estremità.

![Tratti direzionati di Percorso del veicolo collegano copie adiacenti dei progetti. Le frecce mostrano i sensi di marcia opposti delle due corsie parallele.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

Tratti direzionati di Percorso del veicolo collegano copie adiacenti dei progetti. Le frecce mostrano i sensi di marcia opposti delle due corsie parallele.

Seleziona un Percorso del veicolo da costruire per visualizzarne le frecce direzionali. Collega un'estremità in uscita a una in entrata compatibile; la sola vicinanza non crea un percorso direzionato. Qui i colori mostrano i tratti del percorso con lo strumento di costruzione, non un nuovo tracciato di Camminata. Questo primo piano evidenzia i collegamenti tra le copie.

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
