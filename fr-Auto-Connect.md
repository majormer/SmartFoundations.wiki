[English](Auto-Connect) · [Deutsch](de-Auto-Connect) · [Español](es-Auto-Connect) · [Français](fr-Auto-Connect) · [Italiano](it-Auto-Connect) · [日本語](ja-Auto-Connect) · [한국어](ko-Auto-Connect) · [Polski](pl-Auto-Connect) · [Português (Brasil)](pt-BR-Auto-Connect) · [Русский](ru-Auto-Connect) · [Türkçe](tr-Auto-Connect) · [简体中文](zh-Hans-Auto-Connect) · [繁體中文](zh-Hant-Auto-Connect) · [Български](bg-Auto-Connect) · [Magyar](hu-Auto-Connect) · [Norsk](no-Auto-Connect) · [Українська](uk-Auto-Connect) · [Tiếng Việt](vi-Auto-Connect) · [العربية](ar-Auto-Connect) · [فارسی](fa-Auto-Connect) · [ไทย](th-Auto-Connect)

> Les captures d’écran communes montrent l’interface en anglais.

# Connexion automatique

La connexion automatique tente de créer des convoyeurs, des pipelines, des hypertubes et des lignes électriques pour un aperçu Smart! lorsque la connexion est évidente.

Elle est intentionnellement prudente. Si Smart! n'est pas sûr que la connexion est valide, il l'ignore au lieu de construire une disposition désordonnée ou cassée.

## Où modifier les connexions

Ouvrez **K → Mise à l'échelle** et utilisez la section **Connexion automatique** applicable pour l'objet sélectionné. Sur les objets logistiques pris en charge, `U` ouvre les paramètres de connexion. Les valeurs par défaut globales se trouvent dans **Options → Paramètres du mod → Smart!** ; les choix de l'aperçu actuel se trouvent dans le Panneau. Les préférences de connexion sont mises à jour en direct, indépendamment de l'option **Appliquer le placement immédiatement**.

Utilisez le Panneau, la molette ou le pavé numérique pour façonner la grille ; inspectez les connexions générées et les flèches de direction dans le monde avant de construire. HUD rapporte les valeurs de placement plutôt que de fournir un autre formulaire de paramètres de connexion. Voir [Commandes](fr-Controls) pour les touches par défaut et le comportement Relatif au joueur.

## Connexion automatique des convoyeurs

Utilisez la connexion automatique des convoyeurs lors de la mise à l'échelle :

- Répartiteurs.
- Groupeurs.
- Supports de convoyeur.
- Rangées de machines avec des entrées ou sorties à proximité.

Smart! peut prévisualiser des convoyeurs entre des répartiteurs/groupeurs compatibles et depuis des répartiteurs/groupeurs vers des machines à proximité.

Voir le guide étape par étape [Connexion automatique assistée par convoyeur vertical](fr-Lift-Assisted-Auto-Connect).

### Branches de distributeur

Une branche de répartiteur ou de groupeur doit être orientée vers la connexion de la machine qu'elle dessert. Smart! autorise une branche par usine et n'envoie pas deux branches vers le même côté d'une rangée de machines. Des rangées de machines opposées peuvent utiliser des branches opposées. Ces règles s'appliquent également aux variantes Smart, Programmable et Prioritaire. Faites pivoter ou repositionnez le distributeur si le port souhaité est orienté vers l'extérieur ; un port inutilisé orienté vers l'extérieur est normal et ne génère pas en soi d'avertissement.

### Connexions de machines assistées par convoyeur vertical

Choisissez **Convoyeurs uniquement** (par défaut), **Convoyeur vertical au distributeur** ou **Convoyeur vertical au Bâtiment** dans le Panneau ou les paramètres globaux de connexion automatique des convoyeurs. Les options de convoyeur vertical gèrent la différence de hauteur tout en maintenant le niveau du convoyeur plat à la connexion de la machine. Utilisez le décalage et la mise à l'échelle en Z pour placer des répartiteurs ou des groupeurs à différentes hauteurs et distances le long d'une ligne de Façonneuse.

Smart réutilise les règles existantes de sélection de port, préserve le flux et facture les nouveaux convoyeurs verticaux et convoyeurs. Les raccordements directs compatibles du jeu ne nécessitent pas de convoyeur supplémentaire et ne sont pas facturés. Un convoyeur vertical ne contourne pas les déblocages, les règles d'attache natives ou un tracé invalide.

![Convoyeur vertical côté bâtiment : les aperçus cyan des convoyeurs relient les répartiteurs surélevés aux entrées des Constructeurs existants.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

Convoyeur vertical côté bâtiment : les aperçus cyan des convoyeurs relient les répartiteurs surélevés aux entrées des Constructeurs existants.

## Connexion automatique des pipelines

Utilisez la connexion automatique des pipelines lors de la mise à l'échelle :

- Jonctions de pipeline.
- Supports de pipeline (sol et mur).
- Machines fluides.
- Réservoirs.

Smart! peut prévisualiser des connexions de pipeline lorsque les extrémités des pipelines sont compatibles.

**Les supports de pipeline mis à l'échelle construisent un tracé de pipeline.** Lorsque vous mettez à l'échelle une ligne de Supports de pipeline ou de Supports muraux pour pipeline, Smart! installe un tracé de pipeline connecté entre les copies — de la même manière qu'une ligne de Pylônes de convoyeur mise à l'échelle construit un tracé de convoyeur. Le fluide circule dans tout le tracé, et le point d'accroche propre à chaque support reste libre, afin que vous puissiez toujours y connecter un pipeline manuellement. La hauteur du support au sol et l'angle de sa pièce supérieure se propagent sur toute la ligne, de sorte qu'un tracé incliné reste cohérent.

Les pipelines générés héritent de la peinture d'un pipeline source connecté. Un raccord hérite de la peinture uniquement si les couleurs des pipelines connectés correspondent ; déplacer un aperçu vers une connexion sans source de peinture restaure sa peinture d'origine.

Les paramètres de connexion sont en direct : changer le niveau du pipeline, le style ou le routage actualise l'aperçu immédiatement. **Appliquer le placement immédiatement** contrôle la géométrie de la grille, pas ces préférences.

![Une grille de Supports muraux pour pipeline pivotée, avec l'aperçu du pipeline de liaison.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Une grille de Supports muraux pour pipeline pivotée, avec l'aperçu du pipeline de liaison.

### Branches de jonction de pipeline

Les branches de jonction de pipeline suivent les mêmes règles d'orientation et de côté de machine. Les ports des jonctions en T et en croix conservent leurs directions réelles lors de la rotation. Smart! ignore une branche inadaptée tout en conservant les connexions valides. Les vérifications de longueur de route et de pente de convoyeur utilisent les limites de construction natives applicables, plutôt qu'une limite universelle de 25 m pour les pipelines ou de 30 degrés pour les convoyeurs.

## Connexion automatique des hypertubes

Utilisez la connexion automatique des hypertubes lors de la mise à l'échelle :

- Supports pour hypertube empilables.
- Supports muraux pour hypertube.

**Les supports d'hypertube mis à l'échelle construisent un tracé d'hypertube.** Lorsque vous mettez à l'échelle une ligne de Supports pour hypertube empilables, Smart! pose un tracé d'hypertube connecté entre les copies — de la même manière qu'une ligne de Pylônes de convoyeur mise à l'échelle construit un tracé de convoyeur ou que des Supports de pipeline construisent un tracé de pipeline. Le tracé suit l'espacement et la hauteur de la ligne et peut monter abruptement, et le point d'accroche propre à chaque support reste libre, afin que vous puissiez toujours y connecter un hypertube manuellement.

La connexion automatique des hypertubes a sa **propre bascule d'activation et son propre mode de routage**, indépendants des pipelines — définissez-les depuis le Panneau Smart, les paramètres de connexion automatique en cours de construction (maintenez `U`), ou la configuration du mod. Voir [Référence des paramètres](fr-Settings-Reference).

## Lignes de supports muraux pivotées

Les copies des supports muraux de pipeline et d'hypertube suivent la rotation complète du parent. La **Rotation murale** du Panneau propose des **paliers de 45°** natifs, y compris un tracé vertical. Ceci est distinct de la Rotation de grille, qui courbe une séquence de copies.

Dans les contrôles relatifs au bâtiment, Y suit la direction du mur pivoté. Dans les contrôles relatifs au joueur, l'entrée verticale suit la direction supportée la plus verticale : pour une direction de mur verticale, **X+Z + molette** étend la direction verticalement tandis que **Z + molette** l'étend latéralement. Le panneau conserve ses colonnes X/Y/Z ; utilisez les flèches pour visualiser ces axes. Les connecteurs muraux de convoyeur conservent leurs restrictions d'orientation natives et utilisent des convoyeurs verticaux pour le transport vertical.

![Les copies du Support mural pour hypertube conservent l'angle choisi, avec un aperçu du trajet de liaison.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Les copies du Support mural pour hypertube conservent l'angle choisi, avec un aperçu du trajet de liaison.

## Auto-connexion de l'alimentation

Utilisez l'auto-connexion de l'alimentation lors de la mise à l'échelle :

- Poteaux électriques.
- Prises murales simples et doubles faces, Mk.1-Mk.3.
- Rangées de machines alimentées.

Smart! peut connecter les poteaux aux poteaux voisins et, selon les paramètres et la capacité, connecter les machines aux poteaux. Le mode Auto joint une chaîne continue à travers les grilles de prises horizontales et verticales. Les prises doubles faces comptent séparément les emplacements disponibles de chaque face et peuvent alimenter les bâtiments non connectés à proximité depuis l'une ou l'autre face. La portée native des câbles et les capacités des prises dépendant des déverrouillages s'appliquent toujours.

## Si une connexion est manquante

Vérifiez :

- L'auto-connexion est activée dans le panneau Smart.
- Le niveau de convoyeur, de pipeline ou d'alimentation est disponible.
- La distance est raisonnable.
- Les connecteurs sont orientés dans des directions compatibles.
- Les poteaux électriques ont encore des emplacements de connexion libres.

Certaines dispositions nécessitent encore une connexion manuelle par la suite. C'est normal.

---

_Dernière mise à jour : 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Accueil](fr-Home) · [Démarrage rapide](fr-Quick-Start) · [Vidéos et tutoriels](fr-Videos-and-Tutorials) · [Commandes](fr-Controls) · [Manette et Steam Deck](fr-Controller-and-Steam-Deck) · [Panneau Smart et HUD](fr-Smart-Panel-and-HUD) · [FAQ](fr-FAQ) · [Galerie des fonctionnalités](fr-Feature-Gallery) · [Galerie des constructions](fr-Buildable-Gallery)

**Fonctionnalités**

[Assistance Smart](fr-Smart-Assistance) · [Mise à l'échelle de grille](fr-Grid-Scaling) · [Transformations](fr-Transforms) · [Connexion automatique](fr-Auto-Connect) · [Connexion automatique assistée par convoyeur vertical](fr-Lift-Assisted-Auto-Connect) · [Grilles de convoyeurs verticaux](fr-Conveyor-Lift-Grids) · [Pompes à eau](fr-Water-Extractors) · [Plans](fr-Blueprints) · [Extension](fr-Extend) · [Marche Smart](fr-Smart-Walking) · [Restauration Smart](fr-Smart-Restore) · [Amélioration Smart](fr-Smart-Upgrade) · [Démontage Smart](fr-Smart-Dismantle) · [Smart Camera](fr-Smart-Camera) · [Intégration caméra pour les créateurs de mods](fr-Smart-Camera-Integration)

**Référence**

[Glossaire](fr-Glossary) · [Bâtiments pris en charge](fr-Supported-Buildings) · [Référence des paramètres](fr-Settings-Reference) · [Compatibilité et multijoueur](fr-Compatibility-and-Multiplayer) · [FAQ](fr-FAQ) · [Historique et crédits](fr-History-and-Credits) · [Soutenir le développement](fr-Support-Development) · [Dépannage](fr-Troubleshooting) · [Liste de contrôle des captures d'écran](fr-Screenshot-Checklist)
