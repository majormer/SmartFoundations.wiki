[English](Transforms) · [Deutsch](de-Transforms) · [Español](es-Transforms) · [Français](fr-Transforms) · [Italiano](it-Transforms) · [日本語](ja-Transforms) · [한국어](ko-Transforms) · [Polski](pl-Transforms) · [Português (Brasil)](pt-BR-Transforms) · [Русский](ru-Transforms) · [Türkçe](tr-Transforms) · [简体中文](zh-Hans-Transforms) · [繁體中文](zh-Hant-Transforms) · [Български](bg-Transforms) · [Magyar](hu-Transforms) · [Norsk](no-Transforms) · [Українська](uk-Transforms) · [Tiếng Việt](vi-Transforms) · [العربية](ar-Transforms) · [فارسی](fa-Transforms) · [ไทย](th-Transforms)

> Les captures d’écran communes montrent l’interface en anglais.

# Transformations

Les transformations modifient la forme d'une grille mise à l'échelle. C'est ce qui transforme une simple rangée ou un rectangle en quelque chose avec des espaces, des changements de hauteur, des décalages ou des arcs.

![Valeurs d'espacement, de paliers et de décalage à côté de la grille transformée](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/transforms.png)

## Choisir comment ajuster les transformations

Ouvrez **K → Mise à l'échelle → Placement** pour saisir directement **Espacement (m)**, **Paliers (m)**, **Décalage (m)** et **Décalage Z (m)** dans le Panneau Smart. Utilisez la ligne **Rotation** ci-dessous pour l'angle par copie et son sélecteur de progression X/Y. Le Panneau conserve les axes X/Y/Z de la grille même lorsque les contrôles relatifs au joueur sont activés.

Alternativement, utilisez les touches de modification avec la molette de la souris ou le pavé numérique décrits ci-dessous. Le HUD d'exécution affiche la transformation active, l'axe cible et la valeur pendant que vous l'ajustez ; ce n'est pas un panneau de saisie de valeur séparé. Avec **Appliquer le placement immédiatement** désactivé, les modifications de géométrie du Panneau attendent **Appliquer**. L'application met à jour l'aperçu ; tirer avec l'Outil de construction FICSIT le construit.

## Espacement

L'espacement ajoute une distance supplémentaire entre chaque copie.

Utilisez-le pour :

- Les rangées de machines qui ont besoin d'espace pour les convoyeurs.
- Les fondations avec des espaces délibérés.
- Des dispositions de production plus propres.

Commandes :

- Maintenez `;`.
- Utilisez `Num 8`, `Num 5`, ou la molette de la souris.
- Appuyez sur `Num 0` pour basculer entre l'espacement X, Y et Z.

## Paliers

Les paliers montent ou descendent chaque rangée ou colonne.

Utilisez-le pour :

- Dispositions de fondations en escalier.
- Usines en terrasses.
- Travail sur les rampes et les structures décoratives.

Commandes :

- Maintenez `I`.
- Utilisez `Num 8`, `Num 5`, ou la molette de la souris.
- Appuyez sur `Num 0` pour basculer entre le palier X et Y.

## Décalage

Le décalage décale les rangées ou les couches.

Utilisez-le pour :

- Motifs à allure diagonale.
- Rangées de machines décalées.
- Dispositions multi-couches inclinées ou angulaires.

Commandes :

- Maintenez `Y`.
- Utilisez `Num 8`, `Num 5` ou la molette de la souris.
- Appuyez sur `Num 0` pour basculer entre les familles de décalage **Empilement** et **Plat** ; appuyez à nouveau sur `Y` pour changer de direction au sein d'une famille (`Num 9` / `Num 3` accèdent directement à Empilement ou Plat).

## Rotation

La rotation place les copies autour d'un arc horizontal — chaque copie est légèrement plus pivotée en lacet que la précédente.

Utilisez-le pour :

- Murs courbes.
- Motifs de fondations circulaires.
- Arcs décoratifs.

Commandes :

- Maintenez `,`.
- Utilisez `Num 8`, `Num 5` ou la molette de la souris pour définir l'angle par copie.
- Appuyez sur `Num 0` (ou utilisez le **sélecteur X/Y sur la ligne Rotation du panneau Smart!**) pour choisir l'axe de grille le long duquel la rotation s'accumule :
  - **X** (par défaut) — la rotation s'accumule le long des colonnes, donc le **tracé** se courbe à mesure qu'il s'étend.
  - **Y** — la rotation s'accumule le long des rangées, donc les **rangées** s'évasent autour de la verticale à la place.

La rotation de grille crée un arc de lacet horizontal ; elle n'ajoute pas d'outil d'arc vertical. La **rotation des murs** sur les supports muraux pour pipelines/hypertubes est un contrôle natif distinct de 45° qui tourne le support lui-même, y compris sur les tracés verticaux. Les piliers natifs inclinés conservent également leur cadre parent sélectionné lorsqu'ils sont répétés.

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
