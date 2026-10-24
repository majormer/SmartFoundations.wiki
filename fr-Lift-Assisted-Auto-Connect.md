[English](Lift-Assisted-Auto-Connect) · [Deutsch](de-Lift-Assisted-Auto-Connect) · [Español](es-Lift-Assisted-Auto-Connect) · [Français](fr-Lift-Assisted-Auto-Connect) · [Italiano](it-Lift-Assisted-Auto-Connect) · [日本語](ja-Lift-Assisted-Auto-Connect) · [한국어](ko-Lift-Assisted-Auto-Connect) · [Polski](pl-Lift-Assisted-Auto-Connect) · [Português (Brasil)](pt-BR-Lift-Assisted-Auto-Connect) · [Русский](ru-Lift-Assisted-Auto-Connect) · [Türkçe](tr-Lift-Assisted-Auto-Connect) · [简体中文](zh-Hans-Lift-Assisted-Auto-Connect) · [繁體中文](zh-Hant-Lift-Assisted-Auto-Connect) · [Български](bg-Lift-Assisted-Auto-Connect) · [Magyar](hu-Lift-Assisted-Auto-Connect) · [Norsk](no-Lift-Assisted-Auto-Connect) · [Українська](uk-Lift-Assisted-Auto-Connect) · [Tiếng Việt](vi-Lift-Assisted-Auto-Connect) · [العربية](ar-Lift-Assisted-Auto-Connect) · [فارسی](fa-Lift-Assisted-Auto-Connect) · [ไทย](th-Lift-Assisted-Auto-Connect)

> Les captures d’écran communes montrent l’interface en anglais.

# Connexion automatique assistée par convoyeur vertical

Utilisez des convoyeurs verticaux lorsqu'un répartiteur ou un groupeur se trouve au-dessus ou en dessous de sa connexion machine. Smart peut gérer la différence de hauteur avec un convoyeur vertical et maintenir horizontal le convoyeur relié à la machine.

| Option de connexion usine | Résultat |
|---|---|
| **Convoyeurs uniquement** | Routage standard de convoyeur ; par défaut |
| **Convoyeur vertical au distributeur** | Convoyeur vertical à côté du répartiteur/groupeur, avec un convoyeur plat vers la machine |
| **Convoyeur vertical au Bâtiment** | Convoyeur vertical à côté du bâtiment, avec un convoyeur plat depuis le répartiteur |

## Exemple : une ligne d'entrée de Façonneuse

1. Placez la rangée de Façonneuses et sélectionnez un répartiteur compatible.
2. Ouvrez **K → Mise à l'échelle** et activez la Connexion automatique de convoyeur.
3. Sous **Connexion usine**, choisissez l'emplacement du convoyeur vertical.
4. Utilisez les compteurs de grille, l'espacement, le décalage et la mise à l'échelle Z pour disposer les répartiteurs aux hauteurs et distances d'entrée souhaitées.
5. Inspectez chaque convoyeur vertical, convoyeur plat, flèche de flux et le coût des matériaux complet avant de construire.

Les mêmes choix s'appliquent aux dispositions de sortie/groupeur compatibles. Les règles existantes de sélection de port déterminent toujours quels ports sont éligibles ; choisir un emplacement de convoyeur vertical ne demande pas de connexions à tous les ports de machine à proximité.

Les raccordements directs compatibles du jeu omettent un convoyeur inutile et son coût. Sinon, vous payez pour les nouveaux convoyeurs et convoyeurs verticaux. Les déblocages, les règles de fixation, les limites de forme natives et les ressources disponibles s'appliquent toujours. Un itinéraire qui ne peut pas être construit en toute sécurité ne donne pas la permission de contourner ces règles.

Les valeurs par défaut globales se trouvent sous Connexion automatique de convoyeur ; les options de connexion de la construction actuelle sont actives dans le Panneau. Voir [Connexion automatique](fr-Auto-Connect), [Référence des paramètres](fr-Settings-Reference) et [Grilles de convoyeurs verticaux](fr-Conveyor-Lift-Grids).

## Contrôles et retour d'information

Le choix de l'emplacement du convoyeur vertical est une option du Panneau ou des paramètres du mod, pas un mode de molette. Utilisez **K → Mise à l'échelle → Connexion usine** pour l'aperçu actuel, ou Connexion automatique de convoyeur dans les paramètres du mod pour la valeur par défaut. Disposez la grille de répartiteurs via le Panneau ou les contrôles de [mise à l'échelle](fr-Grid-Scaling) et de [transformation](fr-Transforms) de la molette/pavé numérique. `U` ouvre les paramètres de connexion sur les répartiteurs compatibles.

Le HUD rapporte les valeurs de grille et de transformation ; l'aperçu du monde doit montrer les convoyeurs, convoyeurs verticaux et flèches de flux proposés. Le coût complet est affiché avant la construction. Ne déduisez pas un itinéraire de convoyeur vertical valide uniquement à partir des aperçus flottants de répartiteurs.

## Comparer les positions des convoyeurs verticaux

Ces vues latérales comparables montrent les deux mêmes Constructeurs et la grille de répartiteurs surélevée. Les éléments cyan sont les connexions proposées ; les machines sont déjà construites.

![Convoyeur vertical côté bâtiment : convoyeurs verticaux près des entrées des Constructeurs, reliés aux répartiteurs surélevés par des convoyeurs horizontaux.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

**Convoyeur vertical côté bâtiment :** les convoyeurs verticaux se trouvent près des entrées des Constructeurs. Les convoyeurs horizontaux vont des répartiteurs surélevés jusqu'au sommet des convoyeurs verticaux.

![Convoyeur vertical côté distributeur : convoyeurs verticaux sous les répartiteurs, avec des convoyeurs horizontaux plus bas vers les entrées des Constructeurs.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-distributor-side.png)

**Convoyeur vertical côté distributeur :** les convoyeurs verticaux sont sous les répartiteurs. Les connexions horizontales aux machines sont à la hauteur inférieure des entrées. Ce sont des aperçus non construits ; vérifiez le coût total en matériaux avant de construire.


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
