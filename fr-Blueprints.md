[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> Les captures d’écran communes montrent l’interface en anglais.

# Plans Smart!

Répétez un Plan enregistré dans une grille Smart et connectez les extrémités compatibles entre les copies voisines. Chaque copie reste un Plan natif distinct ; Smart ajoute les connexions entre elles au coût de construction normal.

## Concevez les connexions prévues

Laissez des **extrémités ouvertes** aux bords que vous souhaitez connecter : fins de convoyeurs, de pipelines, d'Hypertubes ou de rails, ou points de fin de Trajet de véhicule dirigés. Un port de machine ou de répartiteur seul ne signifie pas une demande de connexion à tous les ports correspondants à proximité. Préservez des extrémités claires et compatibles et vérifiez l'aperçu.

1. Enregistrez le module répétable dans le Modeleur de plan natif.
2. Sélectionnez ce Plan dans l'Outil de construction FICSIT.
3. Augmentez la grille et ajustez l'espacement.
4. Inspectez les aperçus des jonctions et le coût total en matériaux, puis construisez.

## Jonctions prises en charge

| Famille | À vérifier |
|---|---|
| Convoyeurs | Extrémités ouvertes compatibles et flux d'objets ; portée, courbe et limites de pente natives |
| Pipelines | Extrémités ouvertes correspondantes ; routage et limites de longueur natifs |
| Hypertubes | Extrémités ouvertes compatibles ; un trajet continu et une entrée alimentée pour le voyage |
| Voies ferrées | Points de fin correspondants libres ; courbes valides nativement avec une limite de 100 m pour la spline complète |
| Trajets de véhicule | Extrémités libres dirigées compatibles ; préservez la direction de voyage et la validité native du trajet |
| Alimentation | Prises éligibles correspondantes avec capacité ; activez également l'Auto-connexion de l'alimentation |

Les connexions peuvent joindre les rangées et colonnes voisines. Les points de fin de pipeline/Hypertube verticaux peuvent joindre des copies empilées compatibles. Les connexions internes existantes sont préservées ; les points de fin occupés, ambigus ou invalides ne donnent pas le droit d'inventer un trajet.

## Empiler des Plans en utilisant des extrémités de convoyeur vertical

Sans extrémités ouvertes de convoyeur vertical éligibles, les copies empilées utilisent l'**espacement Z** par défaut configuré.

Avec des extrémités de convoyeur vertical, Smart recherche des points de fin de convoyeur vertical non résolus compatibles, orientés dans des directions opposées avec un flux de convoyeur compatible. Il tente d'aligner les copies empilées en utilisant **un seul espacement Z partagé pour toute la grille**. Un convoyeur de connexion peut avoir une légère pente lorsque les règles natives des convoyeurs le permettent ; les points de fin n'ont pas besoin de former une ligne droite parfaitement horizontale.

Ce n'est pas un décalage Z séparé pour chaque voie, et cela ne connecte pas tous les ports de machine. Les extrémités conflictuelles ou ambiguës ne peuvent pas définir plusieurs hauteurs de couche différentes. Vérifiez l'espacement sélectionné et l'aperçu de la jonction plutôt que de supposer que chaque extrémité peut être jointe. Le placement du convoyeur vertical, la pente du convoyeur, la longueur, les déverrouillages et les matériaux conservent les restrictions natives.

## Espacement et paramètres

Sous **Comportement du bâtiment**, définissez des valeurs distinctes pour **Espacement X/Y/Z par défaut du Plan (m)**. Les valeurs par défaut sont de 1 m ; 0 permet un pavage sans joint. L'espacement actuel du panneau prime pour la session de Plan ; changer de Plan ou ranger l'outil restaure les valeurs par défaut configurées. L'alignement des extrémités de convoyeur vertical peut déterminer un intervalle Z partagé pour les dispositions empilées éligibles comme décrit ci-dessus.

**Auto-connexion des jonctions de Plan** est indépendante de l'Auto-connexion habituelle des convoyeurs/pipelines à proximité. Les jonctions d'alimentation nécessitent également l'**Auto-connexion de l'alimentation**. Les fils internes comptent pour la capacité des prises, et chaque face de prise murale a ses propres emplacements. Les circuits internes séparés restent séparés.

## Propriété, limites et multijoueur

Chaque copie reste indépendamment démontable. Au sein d'un Modeleur natif, la construction Smart autorisée appartient à ce Modeleur ; Smart n'accorde pas la permission de placer un bâtiment que le Modeleur rejette.

La **Limite de sécurité du placement des plans** sous Comportement de construction est activée par défaut. Pour un client multijoueur distant, elle bloque une grille de plan estimée à plus de 2 000 bâtiments, en comptant l'original et toutes les copies. Vous pouvez désactiver ce paramètre en direct pour tenter un placement plus grand, avec un risque accru de gel, de déconnexion et d'échec. Les vérifications normales de matériaux, de placement et de charge utile de construction s'appliquent toujours. Construisez en sections plus petites si un placement est refusé.

Le multijoueur utilise une validation par le serveur et des coûts normaux. Un point de fin modifié ou des ressources insuffisantes peuvent invalider un aperçu précédemment valide. Voir [Auto-connexion](fr-Auto-Connect) et [Compatibilité et multijoueur](fr-Compatibility-and-Multiplayer).

## Exemple d'empilement avec extrémités de convoyeur vertical


![Deux étages d'usine réalisés avec des plans, chacun contenant un Constructeur et des convoyeurs verticaux extérieurs. Smart! relie le convoyeur vertical de sortie de l'étage inférieur à celui d'entrée de l'étage supérieur.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

Deux étages d'usine réalisés avec des plans, chacun contenant un Constructeur et des convoyeurs verticaux extérieurs. Smart! relie le convoyeur vertical de sortie de l'étage inférieur à celui d'entrée de l'étage supérieur.

Placez les convoyeurs verticaux à l'extérieur de l'étage pour que leurs colonnes et boîtiers ne heurtent pas les bâtiments répétés. Laissez des extrémités d'entrée et de sortie compatibles libres aux limites des étages. Smart! peut s'appuyer sur ces extrémités pour choisir un espacement commun entre les étages et relier les copies. Cette image illustre les connexions ; les recettes de production et l'alimentation électrique restent à configurer.

## Jonctions entre plans de rails et de trajets de véhicules

![Au premier plan, Smart! relie deux modules de plan de Rail par le tronçon central. Les deux extrémités extérieures et les deux jonctions sont visibles.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

Au premier plan, Smart! relie deux modules de plan de Rail par le tronçon central. Les deux extrémités extérieures et les deux jonctions sont visibles.

Laissez une extrémité de Rail libre à chaque limite prévue. Le rail de liaison doit respecter les limites de courbure et de longueur du jeu. Un alignement visuel ne suffit pas : vérifiez que l'aperçu relie bien les deux extrémités.

![Des tronçons orientés de Trajet de véhicule relient les copies de plans voisines. Les flèches montrent les sens de circulation opposés des deux voies parallèles.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

Des tronçons orientés de Trajet de véhicule relient les copies de plans voisines. Les flèches montrent les sens de circulation opposés des deux voies parallèles.

Sélectionnez un Trajet de véhicule à construire pour voir ses flèches de direction. Reliez une extrémité sortante à une extrémité entrante compatible ; la proximité seule ne crée pas un trajet orienté. Ici, les couleurs représentent les tronçons avec l'outil de construction, et non un nouveau parcours de Marche. Ce gros plan met en évidence les jonctions entre les copies.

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
