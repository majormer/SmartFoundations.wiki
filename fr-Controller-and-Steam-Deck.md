[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# Manette & Steam Deck (Expérimental)

> ⚠️ **Expérimental / contribution communautaire.** Smart! a été conçu pour clavier + souris et n'a pas
> de *liaisons* officielles pour manette — vous mappez ses touches avec **Steam Input** (l'éditeur de
> disposition de manette par jeu de Steam). Depuis la version **34.2.0**, le mod propose un
> paramètre conçu pour les manettes : **Appuyer pour basculer les modes de transformation** (voir ci-dessous),
> qui permet à un menu radial Steam Input de piloter les modes de Smart! nativement.
> Les retours et les meilleures dispositions sont très bienvenus dans le canal #help du [Discord](https://discord.gg/SgXY4CwXYw).

## Pourquoi cela fonctionne sans conflits

Le mode de construction de base de Satisfactory n'utilise que les **boutons de face, les gâchettes, la croix directionnelle et les sticks**.
Il laisse les surfaces les plus utiles du Steam Deck **complètement libres** : les deux **trackpads**, les quatre
**paddles arrière** (L4/L5/R4/R5) et le **gyroscope**. Placez chaque liaison Smart! sur ces surfaces inutilisées et
laissez les boutons natifs tranquilles, et Smart! ajoute **zéro conflit** avec la construction et les déplacements normaux.

> Si vous voyez des actions natives de la manette "casser" après avoir configuré cela, c'est presque toujours
> parce qu'un bouton *natif* a été remappé dans Steam Input — pas le mod. Gardez ABXY / gâchettes / croix directionnelle
> sur leurs valeurs par défaut et n'ajoutez des liaisons Smart! que sur les trackpads, les paddles et le gyroscope.

## La liaison la plus importante : le Panneau Smart

La chose la plus efficace que vous puissiez faire est de lier **un bouton au Panneau Smart** (touche par défaut `K`).
Le Panneau est un formulaire complet à l'écran que vous naviguez avec le stick + `A`, et il expose **chaque** fonctionnalité Smart!
— tous les axes de mise à l'échelle, l'espacement, les paliers, le décalage, la rotation, la recette, la restauration et les bascules — sans
**aucun maintien de touche**. Si vous ne faites rien d'autre, cela seul rend Smart! utilisable avec une manette.

## Navigation des tâches Smart! 35

La même liaison `K` ouvre désormais la fenêtre partagée Mise à l'échelle / Marche / Améliorer / Restaurer. Les tâches disponibles dépendent du bâtiment sélectionné. Gardez une correspondance du pointeur disponible pour les onglets de tâches, les contrôles numériques et les petits boutons d'aide. Liez `F8` si vous souhaitez l'éditeur de disposition HUD/Caméra. Ces ajouts ne remplacent pas votre disposition Steam Input existante ; l'utilisation de la manette reste expérimentale.

## Disposition Steam Deck recommandée

| Surface | Liaison Smart! |
|---|---|
| **R5** (paddle arrière) | **Panneau Smart** — clavier `K` (accès complet aux fonctionnalités) |
| **L4** (maintenir) | Modificateur d'axe X — maintenir la touche clavier `X` |
| **L5** (maintenir) | Modificateur d'axe Y — maintenir la touche clavier `Z` |
| **L4 + L5** (maintenir les deux) | Axe Z — `X`+`Z` ensemble |
| **R4** (maintenir) | Démontage en masse — maintenir `Left Ctrl` |
| **Pavé tactile droit — balayage** | Émulation de molette de souris → ajuste l'axe maintenu / le mode actif (et la rotation native lorsqu'aucun mode n'est actif) |
| **Pavé tactile gauche — radial** | Le pavé numérique : `Num 8`/`Num 5` (X ±), `Num 6`/`Num 4` (Y ±), `Num 9`/`Num 3` (Z ±), `Num 0` (changer d'axe), `Num 1` (basculer les flèches) |
| **Pavé tactile droit — clic** | Radial « Modes Smart » : `;` `I` `Y` `,` `U` — activez **Basculer les modes de transformation par tap** et chaque sélection verrouille son mode (voir ci-dessous) |
| **Gyroscope** *(optionnel)* | Visée souris pour un pointage précis de l'outil de construction |

Avec seulement les paddles et les deux pavés tactiles, vous obtenez : tout le réglage discret de l'échelle (radial du pavé gauche),
le réglage continu de l'échelle (paddle + molette du pavé droit), le changement d'axe, la bascule des flèches, le démontage en masse,
et — via le Panneau sur R5 — littéralement tout le reste. Les contrôles natifs de déplacement/construction restent sur les boutons habituels.

## Configuration étape par étape (Steam Input)

1. Dans Steam, sélectionnez Satisfactory → **⚙ (Paramètres de la manette)** → **Modifier la disposition**.
2. Commencez à partir du modèle intégré **Manette** pour conserver les contrôles de construction natifs.
3. Activez les **Boutons de prise en main arrière** pour l'ensemble d'actions de construction.
4. Attribuez les paddles : **R5** → `K` ; **L4** → `X` (maintenir) ; **L5** → `Z` (maintenir)
   ; **R4** → `Left Ctrl` (maintenir). (L4 + L5 pressés ensemble envoient naturellement `X`+`Z` = l'axe Z.)
5. **Pavé tactile gauche** → ajoutez un **Menu radial**, 8 éléments, liés à `Num 8`, `Num 5`, `Num 6`,
   `Num 4`, `Num 9`, `Num 3`, `Num 0`, `Num 1`. Étiquetez-les X+, X−, Y+, Y−, Z+, Z−, Changer d'axe, Flèches.
6. **Pavé tactile droit** → définissez le comportement au **toucher** sur **Molette de souris** (cela pilote le réglage de l'échelle en direct
   et les changements de valeur). Définissez éventuellement le comportement au **clic** sur un second radial pour les modes (voir ci-dessous).
7. *(Optionnel)* définissez le **Gyroscope** sur « Comme la souris », activé par un bouton ou un toucher du pavé tactile, pour une visée fine.
8. **Enregistrez**, et si vous le souhaitez, **Exportez/Publiez** la disposition communautaire pour que d'autres puissent l'utiliser.

## Modes de transformation sur manette : Basculer par tap

Les **modes** de transformation de Smart! — Espacement (`;`), Paliers (`I`), Décalage (`Y`), Rotation (`,`),
Recette (`U` sur une usine) — sont normalement activés par **maintien** : vous maintenez la touche tout en faisant défiler.
Une sélection radiale via Steam Input est un *tap* momentané, donc un radial ne peut pas maintenir une touche pour vous. C'est
à cela que sert le paramètre **Basculer les modes de transformation par tap** *(Mods → Smart! →
Comportement de construction, désactivé par défaut ; ajouté dans la 34.2.0 —
[issue #482](https://github.com/majormer/SmartFoundations/issues/482))*.

Avec le paramètre **activé** :

- **Tapez une fois sur une touche de mode** → le mode s'active **et reste actif**. Faites défiler le pavé tactile droit
  (molette de souris) pour ajuster ; le `Num 0` du radial du pavé numérique permet toujours de changer l'axe/la cible du mode.
- **Tapez à nouveau sur la même touche** → le mode se désactive et l'hologramme est libéré.
- **Tapez sur une touche de mode différente** → elle **change** directement de mode — exactement ce que veut un radial « Modes Smart ».
  Un seul radial avec `;` `I` `Y` `,` `U` vous donne toute la surface modale, tap par tap.
- Le HUD affiche le mode actif de la même manière que pour une touche maintenue, afin que vous voyiez toujours
  ce qu'un défilement va modifier.

Les actions qui libèrent toujours un mode verrouillé (pour ne pas rester bloqué) : ranger l'outil de construction,
quitter le mode construction, passer à un **bâtiment différent**, ou ouvrir n'importe quel panneau Smart!.
Placer un bâtiment et continuer avec le *même* bâtiment maintient le mode actif — tout comme maintenir la touche
pendant le placement le ferait.

Quelques limites à connaître :

- `U` ne se verrouille que sur les **usines** (mode Recette). Sur les répartiteurs/groupeurs, les jonctions, les supports et les
  poteaux électriques, `U` ouvre l'assistant de paramètres de connexion automatique et reste à maintenir — liez-le à un
  paddle que vous pouvez maintenir si vous utilisez souvent cette surface (ou utilisez le Panneau Smart, qui couvre tout).
- Avec le paramètre **désactivé**, tout se comporte exactement comme avant — maintiens, plus le geste rapide de
  re-tap d'une touche maintenue qui change la cible. (En mode bascule par tap, re-taper quitte le mode ;
  utilisez `Num 0` sur le radial du pavé gauche pour changer de cible.)
- **Si quelque chose semble bizarre, désactivez simplement le paramètre** — il est entièrement autonome, et
  le comportement classique de maintien revient instantanément. Ensuite, dites-nous dans #help ce qui s'est passé.

Le **Panneau Smart** (R5 → `K`) reste l'alternative sans configuration : tous les modes et valeurs dans un seul
formulaire, sans maintien, sans verrouillage, fonctionne quel que soit ce paramètre.

## Variante Steam Controller (original)

La manette Steam originale ne possède que **deux** palettes de prise en main, un stick et
deux pavés tactiles (le gauche est cliquable), elle s'appuie donc davantage sur le Panneau :

- **Palette gauche** → `X` (modificateur d'axe)  •  **Palette droite** → `K` (Panneau Smart)
- **Pavé tactile gauche (radial cliquable)** → le radial des chiffres du pavé numérique (comme ci-dessus)
- **Pavé tactile droit** → molette de souris (ajustement en direct) — c'est déjà le pavé « souris »
- Utilisez un **Changement de mode** (maintenir la palette gauche) pour exposer un second radial pour les touches de mode + `Left Ctrl`
  pour le démantèlement

## Particularités connues

- **Les invites de saisie peuvent clignoter** entre les icônes manette et clavier/souris : les liaisons Smart! sont des
  touches de clavier envoyées par Steam Input, donc Satisfactory détecte une saisie « mixte ». Purement cosmétique.
- **Le défilement du pavé tactile peut sembler saccadé** (inversions haut/bas) selon vos réglages de molette de
  souris — essayez de baisser la sensibilité de la molette ou de configurer le pavé comme
  une *zone* de molette plutôt qu'un balayage. Une alternative par balayage directionnel est à l'étude.
- Vous avez trouvé autre chose ? Dites-le nous dans #help — cette page évolue avec vos retours.

## Crédits

La communauté a ouvert la voie — un grand merci à **BartekS**, dont la configuration Steam `Smart! combos` et
les expérimentations ont façonné le mapping ci-dessus, et à **The teacher** pour avoir poussé le Deck
pour les grandes usines. Si vous créez une meilleure configuration, partagez-la dans #help.

---

_Dernière mise à jour : 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (brouillon de version)_

---

<!-- localized-navigation -->

**Smart!**

[Accueil](fr-Home) · [Démarrage rapide](fr-Quick-Start) · [Vidéos et tutoriels](fr-Videos-and-Tutorials) · [Commandes](fr-Controls) · [Manette et Steam Deck](fr-Controller-and-Steam-Deck) · [Panneau Smart et HUD](fr-Smart-Panel-and-HUD) · [FAQ](fr-FAQ) · [Galerie des fonctionnalités](fr-Feature-Gallery) · [Galerie des constructions](fr-Buildable-Gallery)

**Fonctionnalités**

[Assistance Smart](fr-Smart-Assistance) · [Mise à l'échelle de grille](fr-Grid-Scaling) · [Transformations](fr-Transforms) · [Connexion automatique](fr-Auto-Connect) · [Connexion automatique assistée par convoyeur vertical](fr-Lift-Assisted-Auto-Connect) · [Grilles de convoyeurs verticaux](fr-Conveyor-Lift-Grids) · [Pompes à eau](fr-Water-Extractors) · [Plans](fr-Blueprints) · [Extension](fr-Extend) · [Marche Smart](fr-Smart-Walking) · [Restauration Smart](fr-Smart-Restore) · [Amélioration Smart](fr-Smart-Upgrade) · [Démontage Smart](fr-Smart-Dismantle) · [Smart Camera](fr-Smart-Camera) · [Intégration caméra pour les créateurs de mods](fr-Smart-Camera-Integration)

**Référence**

[Glossaire](fr-Glossary) · [Bâtiments pris en charge](fr-Supported-Buildings) · [Référence des paramètres](fr-Settings-Reference) · [Compatibilité et multijoueur](fr-Compatibility-and-Multiplayer) · [FAQ](fr-FAQ) · [Historique et crédits](fr-History-and-Credits) · [Soutenir le développement](fr-Support-Development) · [Dépannage](fr-Troubleshooting) · [Liste de contrôle des captures d'écran](fr-Screenshot-Checklist)
