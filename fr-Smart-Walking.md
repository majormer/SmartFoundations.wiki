[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> Les captures d’écran communes montrent l’interface en anglais.

# Smart Marche

La Marche crée un itinéraire connecté segment par segment. Utilisez-la pour les bus de convoyeurs, les pipelines, les Hypertubes, les rails et les Voies de véhicules. Elle prévisualise l'itinéraire avant la construction et facture les matériaux normaux pour la nouvelle construction.

![Marche de pipeline à trois voies avec un virage et une montée sur une plateforme dégagée](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## Démarrer un nouvel itinéraire

1. Équipez un **Pylône de convoyeur empilable**, un **Support de pipeline empilable** ou un **Support pour hypertube empilable** pour cette famille. Pour les rails ou les Voies de véhicules, sélectionnez l'élément de construction natif correspondant.
2. Visez un emplacement de départ valide, puis ouvrez **K → Marche**. Les éléments de construction uniquement pour l'itinéraire ouvrent directement cette tâche.
3. Ajoutez et dirigez les segments. Vérifiez l'aperçu complet, puis utilisez l'Outil de construction FICSIT pour le construire.

## Reprendre un bus existant

Tenir un pipeline ou un convoyeur seul ne constitue pas le point d'entrée. **Équipez le support empilable correspondant**, même lorsque vous souhaitez continuer à partir d'un pipeline ou d'un convoyeur existant.

1. Fermez le Panneau et équipez ce support.
2. Visez une **extrémité ouverte** de la ligne existante, ou son support empilable compatible à l'extrémité.
3. Ouvrez **K → Marche** sans placer de nouveau support de départ.
4. Vérifiez le résumé **Reprendre** : les voies, les niveaux et l'espacement doivent décrire le bus que vous vouliez continuer.
5. Avancez le nouvel itinéraire et inspectez les connexions avant de construire.

Smart peut reconnaître une section transversale régulière telle que quatre lignes côte à côte, un bus 3×3, ou une grille placée manuellement compatible. Le départ doit être horizontal et les extrémités doivent être ouvertes et sans ambiguïté. Les attaches mur/sol sont exclues. Une extrémité occupée ou une disposition irrégulière n'est pas une cible de reprise valide. La continuation peut monter après le départ horizontal.

Les lignes et supports existants restent en place ; seule la nouvelle construction est facturée.

## Ajouter des voies et travailler à rebours

Augmentez le nombre de voies ou de niveaux du bus repris pour ajouter plus de lignes. Par exemple, reprenez quatre voies et passez à six : les quatre originales restent intactes, tandis que Smart fournit les supports de départ manquants et les nouveaux morceaux d'itinéraire pour les voies ajoutées. L'expansion n'est pas limitée à deux voies supplémentaires.

Après la construction, reprenez depuis le départ ouvert d'une voie ajoutée et marchez à rebours vers sa source. Le flux du convoyeur est préservé par voie, y compris pour les bus dont les convoyeurs fonctionnent dans des directions opposées. Inspectez les flèches de flux ; inverser la direction dans laquelle vous marchez ne doit pas inverser la direction de transport d'un convoyeur existant.

## Diriger et éditer

| Contrôle | Opération de Marche |
|---|---|
| Avancer / Mise à l'échelle X | Ajouter un segment ; diminuer pour supprimer le dernier segment |
| Mise à l'échelle Y / Z | Ajuster les voies / niveaux du bus si pris en charge |
| Espacement | Distance d'avancement du segment |
| Rotation | Virage |
| Paliers | Monter ou descendre |
| Décalage | Déplacer latéralement |

Voir [Contrôles](fr-Controls) pour les valeurs par défaut. La Marche est **relative au segment** ; la mise à l'échelle relative au joueur ne change pas ces significations d'itinéraire. Smart Camera peut suivre le segment de tête pendant que vous restez au départ.

L'onglet Marche liste l'**Avance, Virage, Montée, Décalage** et le cap de **Sortie d'aperçu** de chaque segment. Modifiez un segment précédent pour remodeler le reste de l'aperçu. Avec l'option **Appliquer les modifications de segment immédiatement** désactivée, les valeurs visibles restent en attente jusqu'à Appliquer. Les options de connexion telles que le niveau, le routage et les préférences de flux/style prises en charge sont actives et étiquetées séparément.

![Tableau des segments de marche, cap d'aperçu et options de connexion actives](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## Règles de famille

- Les convoyeurs conservent les restrictions natives de flux, de portée et de pente. Utilisez les convoyeurs verticaux séparément là où un convoyeur ne peut pas effectuer une montée.
- Les pipelines et les Hypertubes suivent leurs propres restrictions de routage natives. Ils n'ont pas de direction de flux d'objets de type convoyeur.
- Les courbes de rail utilisent un routage de style natif et la **limite maximale de 100 m s'applique à la voie courbe complète**, et non seulement à la distance droite entre les extrémités. Raccourcissez un virage ou divisez-le en plusieurs segments si nécessaire. Les lignes séparées conservent des heurtoirs séparés.
- Les Voies de véhicules sont des itinéraires directionnels. Rejoignez l'extrémité libre appropriée et utilisez la bonne direction de voyage. Pour tester un itinéraire fini avec un véhicule, fournissez les connexions de station natives, le carburant, l'alimentation et l'horaire dont il a besoin ; un chemin visible seul ne constitue pas un service de transport en cours.

## Construire ou annuler

Tirez pour valider le nouvel itinéraire. Des matériaux manquants, des extrémités obsolètes ou un segment invalide nativement empêchent la construction ; corrigez l'aperçu avant de réessayer. Annuler ou ranger l'outil permet de jeter un itinéraire non construit. Changer de tâche avertit lorsque cela ferait perdre cet itinéraire.

Les aperçus de marche sont locaux et la construction est vérifiée par le serveur de jeu en multijoueur. Les objets d'itinéraire existants restent des bâtiments Satisfactory normaux. Voir [Compatibilité et multijoueur](fr-Compatibility-and-Multiplayer).

## Exemples d'aperçus de transport

![Une courbe de Marche Rail et son approche sur une plateforme dégagée.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

Une courbe de Marche Rail et son approche sur une plateforme dégagée.

![Une vue latérale surélevée sépare le segment Droit du Chemin de véhicule de sa continuation courbe.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

Une vue latérale surélevée sépare le segment Droit du Chemin de véhicule de sa continuation courbe.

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
