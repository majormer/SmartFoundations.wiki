[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> Les captures d’écran communes montrent l’interface en anglais.

# Mise à l'échelle de grille

La Mise à l'échelle de grille est la principale fonctionnalité de Smart!. Elle permet à un aperçu de l'outil de construction de devenir de nombreuses constructions.

Utilisez-la pour :

- De grandes plateformes de fondations.
- Des rangées de machines.
- Des murs de stockage.
- Des murs, rampes, barrières et autres constructions simples répétés.

![Comptes de grille et leur aperçu de fondations correspondant](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Comment l'utiliser

1. Équipez une construction.
2. Visez l'endroit où vous souhaitez placer la première construction.
3. Augmentez X, Y ou Z jusqu'à ce que l'aperçu corresponde à la disposition souhaitée.
4. Cliquez une fois pour construire toute la grille.

Smart! affiche l'aperçu complet avant que vous ne confirmiez. Chaque construction copiée coûte des matériaux.

## Contrôles du Panneau, de la molette et du clavier

- **Panneau :** ouvrez **K → Mise à l'échelle**, entrez les comptes de **Grille** X/Y/Z et utilisez le bouton de direction de chaque axe. Appuyez sur **Appliquer** si les modifications de placement immédiat sont désactivées.
- **Molette de la souris :** maintenez `X` pour X, `Z` pour Y ou `X + Z` pour Z, puis faites défiler.
- **Pavé numérique :** utilisez `8/5` pour X, `6/4` pour Y et `9/3` pour Z.

Le HUD en temps réel indique la grille et l'ajustement actif. Relatif au joueur modifie la façon dont les contrôles du monde choisissent la direction ; le Panneau conserve les axes X/Y/Z de la grille. Voir [Contrôles](fr-Controls) et [Transformations](fr-Transforms).

## Comprendre X, Y et Z

| Axe | En langage simple |
|------|-------------------|
| X | Avant/arrière par rapport à la construction de départ |
| Y | Gauche/droite par rapport à la construction de départ |
| Z | Couches haut/bas |

La direction exacte suit la rotation de la construction. Si vous tournez l'hologramme, la grille tourne avec lui.

## Valeurs négatives

Utilisez les boutons de direction +/− par axe du Panneau, ou les contrôles directionnels correspondants, pour étendre une grille dans la direction opposée. Ceci est utile lorsque le point de départ est à l'extrémité opposée d'une disposition et que vous souhaitez que la grille s'étende vers vous.

Pour le flux de travail complet de placement des convoyeurs verticaux, voir [Grilles de convoyeurs verticaux](fr-Conveyor-Lift-Grids).

## Formes sélectionnées et axes spéciaux

Les Convoyeurs verticaux Mk.1–Mk.6 peuvent être répétés après avoir sélectionné la première extrémité, la hauteur et la direction supérieure. Les copies conservent la forme et le flux du convoyeur vertical ; chacune nécessite sa propre attache native appropriée. Les piliers natifs utilisent leur inclinaison acceptée pour les copies et l'espacement. Les supports muraux de Pipeline et d'Hypertube suivent la rotation du parent sélectionné, y compris les trajets verticaux. Les flèches et les commandes relatives au joueur utilisent le même repère ; le Panneau conserve les champs X/Y/Z.

Les Poutres conservent la longueur et le mode sélectionnés, les Échelles conservent l'espacement natif des segments, et les Tremplins conservent leur angle de lancement sélectionné. Les grilles de Panneaux offrent des supports **Auto / Aucun** ; utilisez le décalage ordinaire pour les positionner. Les permissions de montage et de placement natives s'appliquent toujours.

## Grandes grilles

Smart! est conçu pour s'étendre à grande échelle. Les grandes prévisualisations utilisent des représentations allégées lorsque cela est pris en charge, et l'agrandissement d'une grille ajoute la nouvelle partie — tout ce que vous avez déjà placé reste en place au lieu de redessiner l'ensemble de la prévisualisation. Le passage direct à une très grande grille remplit la prévisualisation progressivement en un instant ou deux plutôt que de geler pendant que tout apparaît d'un coup. (Les grilles extrêmement grandes sont toujours limitées par la capacité du moteur de jeu à gérer un certain nombre d'objets à la fois ; Smart! vous avertira lorsque vous approcherez de cette limite. Si un placement est trop grand pour être accepté par le jeu en un seul clic, Smart! le refuse désormais avec un message « Placement trop grand » au lieu d'échouer silencieusement — votre prévisualisation reste affichée, il suffit donc de réduire l'échelle d'un ou deux paliers, de placer, puis de continuer la grille à partir de là.)

## Éléments constructibles pris en charge

Smart! fonctionne mieux avec les éléments constructibles standard ayant une taille connue et un comportement de placement normal. Certains hologrammes spéciaux de Satisfactory sont plus complexes et peuvent nécessiter une prise en charge dédiée de Smart!.

Les éléments constructibles de type poteau sont également mis à l'échelle — Pylônes de convoyeur, Supports de pipeline et Supports muraux pour pipeline — et Smart! conserve leur hauteur (et l'angle supérieur d'un support de pipeline) sur toute la ligne. Lorsque vous mettez à l'échelle une ligne de supports, Smart! peut également construire le convoyeur ou le pipeline entre eux ; voir [Connexion automatique](fr-Auto-Connect).

Les Prises murales Mk.1-Mk.3 simples et doubles faces prennent en charge la mise à l'échelle de grille avec un intervalle par défaut de 1 m. Leurs prévisualisations d'alimentation respectent la capacité de connexion de chaque face de prise.

Si un élément constructible ne se met pas à l'échelle correctement, essayez d'abord un test plus petit et signalez le nom de l'élément constructible dans un ticket.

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
