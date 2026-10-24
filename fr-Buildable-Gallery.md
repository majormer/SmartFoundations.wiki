[English](Buildable-Gallery) · [Deutsch](de-Buildable-Gallery) · [Español](es-Buildable-Gallery) · [Français](fr-Buildable-Gallery) · [Italiano](it-Buildable-Gallery) · [日本語](ja-Buildable-Gallery) · [한국어](ko-Buildable-Gallery) · [Polski](pl-Buildable-Gallery) · [Português (Brasil)](pt-BR-Buildable-Gallery) · [Русский](ru-Buildable-Gallery) · [Türkçe](tr-Buildable-Gallery) · [简体中文](zh-Hans-Buildable-Gallery) · [繁體中文](zh-Hant-Buildable-Gallery) · [Български](bg-Buildable-Gallery) · [Magyar](hu-Buildable-Gallery) · [Norsk](no-Buildable-Gallery) · [Українська](uk-Buildable-Gallery) · [Tiếng Việt](vi-Buildable-Gallery) · [العربية](ar-Buildable-Gallery) · [فارسی](fa-Buildable-Gallery) · [ไทย](th-Buildable-Gallery)

> Les captures d’écran communes montrent l’interface en anglais.

# Galerie des constructions

Ces exemples se concentrent sur les objets constructibles ayant un comportement de placement ou d'état sélectionné distinct. Les usines ordinaires qui partagent les mêmes contrôles n'ont pas besoin d'un exemple séparé pour chaque machine ou niveau. Voir [Bâtiments pris en charge](fr-Supported-Buildings) pour le périmètre et [Galerie de fonctionnalités](fr-Feature-Gallery) pour les workflows complets.

## Convoyeurs verticaux

Les [Grilles de convoyeurs verticaux](fr-Conveyor-Lift-Grids) répètent la hauteur et la direction natives choisies.

![Les convoyeurs verticaux conservent la hauteur et la direction sélectionnées dans la grille.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-grid.png)

Les convoyeurs verticaux conservent la hauteur et la direction sélectionnées dans la grille.

## Supports muraux

Les supports muraux natifs pour Pipeline et Hypertube exposent des paliers de rotation de 45°. L'axe Y de la grille suit la rotation du parent sélectionnée, y compris pour les trajets verticaux. Les axes du panneau restent absolus X/Y/Z ; les contrôles relatifs au joueur mappent la molette et les touches sur ces axes. Voir [Contrôles](fr-Controls) et [Connexion automatique](fr-Auto-Connect).

![Supports muraux pour Pipeline à 45°, avec le tuyau de connexion suivant leur orientation.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Supports muraux pour Pipeline à 45°, avec le tuyau de connexion suivant leur orientation.

![Supports muraux pour Hypertube et leur aperçu de connexion à 45°.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Supports muraux pour Hypertube et leur aperçu de connexion à 45°.

## Poutres, échelles et Tremplins

Sélectionnez d'abord la longueur, la hauteur ou l'angle de lancement natif. Les copies conservent cet état choisi.

![Longueur de poutre sélectionnée répétée sur toute la grille.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/beam-length.png)

Longueur de poutre sélectionnée répétée sur toute la grille.

![La hauteur d'échelle sélectionnée est répétée, plutôt que réinitialisée pour chaque copie.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/ladder-height.png)

La hauteur d'échelle sélectionnée est répétée, plutôt que réinitialisée pour chaque copie.

![Les copies de Tremplin conservent l'angle de lancement choisi ; l'aperçu de la trajectoire reste visible.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/jump-pad-angle.png)

Les copies de Tremplin conservent l'angle de lancement choisi ; l'aperçu de la trajectoire reste visible.

## Panneaux

Le même réseau X/Z est vu de face sur les deux images. Le réglage des supports de Panneau modifie les supports natifs applicables sans changer la grille.

![Le même réseau de panneaux planaire X/Z avec les supports de Panneau réglés sur Auto.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-auto.png)

Le même réseau de panneaux planaire X/Z avec les supports de Panneau réglés sur Auto.

![Le même réseau de panneaux et point de vue avec les supports de Panneau réglés sur Aucun.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-none.png)

Le même réseau de panneaux et point de vue avec les supports de Panneau réglés sur Aucun.

## Piliers natifs

La grille suit le cadre de pilier natif sélectionné. Les axes du panneau correspondent au cadre de l'objet constructible ; le retour de la molette/des touches doit être cohérent avec celui-ci. Les contenus de Plan inclinés de manière externe constituent un cas distinct.

![Les copies de piliers natifs conservent le cadre composite sélectionné. Ceci n'implique pas une pente longitudinale.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/native-pillar-frame.png)

Les copies de piliers natifs conservent le cadre composite sélectionné. Ceci n'implique pas une pente longitudinale.

## Ventilateurs, Bouches d'aération et coins de toit

Un point de vue surélevé rend la géométrie du sol et la répétition visibles. Les restrictions de montage natives restent en vigueur.

![Une vue surélevée rend visibles les quatre Ventilateurs montés au sol.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-grid.png)

Une vue surélevée rend visibles les quatre Ventilateurs montés au sol.

![Quatre Bouches d'aération natives vues d'en haut, à côté des contrôles de placement.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-grid.png)

Quatre Bouches d'aération natives vues d'en haut, à côté des contrôles de placement.

![Coins de toit intérieurs répétés avec leur forme native sélectionnée.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/roof-corners.png)

Coins de toit intérieurs répétés avec leur forme native sélectionnée.

### Ventilateurs et grilles d'aération sur les murs

Choisissez d'abord un emplacement mural valide, puis réglez la grille et l'espacement dans **K → Mise à l'échelle** ou avec la molette/le pavé numérique. Le HUD indique les mêmes quantités et espacements.

![Deux aperçus de Grand ventilateur fixés à un mur, avec 1 m d'espacement supplémentaire en Y. Smart! répète l'orientation de fixation choisie.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-wall-grid.png)

Deux aperçus de Grand ventilateur fixés à un mur, avec 1 m d'espacement supplémentaire en Y. Smart! répète l'orientation de fixation choisie.

![Deux aperçus de Grande grille d'aération fixés à un mur, avec le même espacement de 1 m. Les restrictions de placement du jeu s'appliquent toujours.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-wall-grid.png)

Deux aperçus de Grande grille d'aération fixés à un mur, avec le même espacement de 1 m. Les restrictions de placement du jeu s'appliquent toujours.

## Passages de sol

Placez un Passage de sol pour convoyeurs verticaux sur une surface de fondation valide, puis répétez-le via **K → Mise à l'échelle** ou les commandes de grille habituelles. Inspectez les ouvertures du dessus pour voir leurs positions de destination. Cela répète les passages de sol ; aucun convoyeur vertical connecté ne les traverse automatiquement.

![Deux aperçus de Passage de sol pour convoyeurs verticaux sont répétés sur la fondation. Le HUD indique une grille de 2×1×1 ; les passages ne sont pas encore construits.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/floor-hole-grid.png)

Deux aperçus de Passage de sol pour convoyeurs verticaux sont répétés sur la fondation. Le HUD indique une grille de 2×1×1 ; les passages ne sont pas encore construits.

## Ascenseur

Smart! peut répéter un nouvel ensemble d'Ascenseur en utilisant sa hauteur sélectionnée et sa disposition des arrêts d'étage, afin que vous n'ayez pas à configurer chaque copie séparément. Lorsque vous allongez ultérieurement un puits existant construit avec Smart en utilisant les contrôles normaux du jeu, il reste dans son groupe de Démanteler Smart d'origine, y compris après sauvegarde et chargement.

Les arrêts d'étage font partie de l'ensemble ; ils ne peuvent pas être mis à l'échelle indépendamment. Utilisez les contrôles natifs pour allonger un puits. Les règles de placement normales, les coûts en matériaux et les exigences d'alimentation s'appliquent.

![Un aperçu d'Ascenseur en grille de 2×1×1 répète l'ensemble sélectionné de 5 m. Le panneau de mise à l'échelle contrôle la grille et l'espacement.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/elevator-selected-height.png)

Un aperçu d'Ascenseur en grille de 2×1×1 répète l'ensemble sélectionné de 5 m. Le panneau de mise à l'échelle contrôle la grille et l'espacement.

## Pompes à eau

Consultez [Pompes à eau](fr-Water-Extractors) pour la mise à l'échelle horizontale, l'Extension et la Restauration. Chaque élément enfant doit passer les vérifications de profondeur d'eau et de terrain ; les copies préservent la géométrie connectée capturée.

![Un aperçu horizontal de deux Pompes à eau avec Smart à côté de leurs contrôles de Mise à l'échelle, avec la répétition verticale désactivée.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

Cet aperçu **2×1×1** répète deux Pompes à eau horizontalement dans de l'eau réelle. Les deux destinations ont passé la validation de placement ; **Grille Z** et **Espacement Z** sont désactivés. Les aperçus bleus ne sont pas construits, et aucun collecteur de tuyaux n'est affiché. La mise en chaîne de l'alimentation est activée dans cet exemple.

![Deux Pompes à eau répétées horizontalement, avec de courtes branches Auto-Connect vers un pipeline commun.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

Deux Pompes à eau répétées horizontalement, avec de courtes branches Auto-Connect vers un pipeline commun.

## FICSMAS

Ces familles nécessitent leurs recettes saisonnières natives normales. Smart ne rend pas l'événement disponible toute l'année. Les exemples montrent des Cannes à sucre, des Couronnes, des Bonhommes de neige, des Distributeurs de neige, des Arbres géants et des Canons à neige ; les formes natives sélectionnées, les coûts en matériaux et les restrictions de placement s'appliquent toujours.

![Aperçus de Canne à sucre saisonnière.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/candy-canes.png)

Aperçus de Canne à sucre saisonnière.

![Aperçus de Couronne vus d'en haut pour que leur géométrie en anneau soit visible.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/wreath-grid.png)

Aperçus de Couronne vus d'en haut pour que leur géométrie en anneau soit visible.

![Aperçus de Bonhomme de neige saisonnier.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snowmen.png)

Aperçus de Bonhomme de neige saisonnier.

![Une vue surélevée des aperçus de Distributeur de neige saisonnier.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-dispenser-grid.png)

Une vue surélevée des aperçus de Distributeur de neige saisonnier.

![L'arbre saisonnier natif complet. Le jaune est un avertissement de dégagement natif, pas une variante d'arbre différente.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/giant-tree.png)

L'arbre saisonnier natif complet. Le jaune est un avertissement de dégagement natif, pas une variante d'arbre différente.

![Aperçus de Canon à neige saisonnier.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-cannons.png)

Aperçus de Canon à neige saisonnier.

---

_Dernière mise à jour : 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (brouillon de version)_

---

<!-- localized-navigation -->

**Smart!**

[Accueil](fr-Home) · [Démarrage rapide](fr-Quick-Start) · [Vidéos et tutoriels](fr-Videos-and-Tutorials) · [Commandes](fr-Controls) · [Manette et Steam Deck](fr-Controller-and-Steam-Deck) · [Panneau Smart et HUD](fr-Smart-Panel-and-HUD) · [FAQ](fr-FAQ) · [Galerie des fonctionnalités](fr-Feature-Gallery) · [Galerie des constructions](fr-Buildable-Gallery)

**Fonctionnalités**

[Assistance Smart](fr-Smart-Assistance) · [Mise à l'échelle de grille](fr-Grid-Scaling) · [Transformations](fr-Transforms) · [Connexion automatique](fr-Auto-Connect) · [Connexion automatique assistée par convoyeur vertical](fr-Lift-Assisted-Auto-Connect) · [Grilles de convoyeurs verticaux](fr-Conveyor-Lift-Grids) · [Pompes à eau](fr-Water-Extractors) · [Plans](fr-Blueprints) · [Extension](fr-Extend) · [Marche Smart](fr-Smart-Walking) · [Restauration Smart](fr-Smart-Restore) · [Amélioration Smart](fr-Smart-Upgrade) · [Démontage Smart](fr-Smart-Dismantle) · [Smart Camera](fr-Smart-Camera) · [Intégration caméra pour les créateurs de mods](fr-Smart-Camera-Integration)

**Référence**

[Glossaire](fr-Glossary) · [Bâtiments pris en charge](fr-Supported-Buildings) · [Référence des paramètres](fr-Settings-Reference) · [Compatibilité et multijoueur](fr-Compatibility-and-Multiplayer) · [FAQ](fr-FAQ) · [Historique et crédits](fr-History-and-Credits) · [Soutenir le développement](fr-Support-Development) · [Dépannage](fr-Troubleshooting) · [Liste de contrôle des captures d'écran](fr-Screenshot-Checklist)
