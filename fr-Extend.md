[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> Les captures d’écran communes montrent l’interface en anglais.

# Extension

L'Extension sert à copier quelque chose qui fonctionne déjà.

Au lieu de construire une autre rangée vide, vous visez un module d'usine existant et Smart! prévisualise la prochaine copie de ce module.

## Quand utiliser l'Extension

Utilisez l'Extension lorsque vous avez déjà construit :

- Un Constructeur avec des convoyeurs et de l'alimentation.
- Un segment de ligne de Fonderie.
- Un module de collecteur.
- Un bloc de production connecté par des tuyaux.

Laissez ensuite Smart! continuer le motif.

## Utilisation de base

1. Construisez manuellement un module fonctionnel et équipez le même type de bâtiment dans l'Outil de construction FICSIT.
2. Ouvrez **K → Extension** et appuyez sur **Sélectionner la source**.
3. Cliquez sur le bâtiment source existant dans le monde, en dehors du Panneau. Les sources compatibles sont surlignées lors de la sélection. **Échap** annule la sélection ; les clics à l'intérieur du Panneau restent dans l'interface.
4. Vérifiez le nom de la source, les objets associés capturés et les compteurs de répétition. Utilisez **Changer de direction** et les contrôles de placement pour façonner la prévisualisation.
5. Fermez le Panneau, inspectez les copies proposées et le coût en matériaux, puis utilisez l'Outil de construction FICSIT pour construire normalement.

La sélection d'une source ne construit rien. Un clic manqué conserve la prévisualisation précédente. Remplacer une source ou un placement non trivial non construit demande une confirmation avant de l'annuler. La source sélectionnée reste épinglée pour inspection jusqu'à ce que le placement soit annulé, construit ou que la recette change.

**Raccourci au survol :** avec le bâtiment correspondant sélectionné, visez directement une source existante pour déclencher l'Extension automatiquement. Le HUD identifie la source et affiche la touche du Panneau actuelle pour **Extension**. Vous pouvez continuer à utiliser ce raccourci sans ouvrir l'onglet.

L'onglet est proposé pour les bâtiments d'usine compatibles et les Pompes à eau. S'il est indisponible, équipez d'abord le bâtiment source correspondant.

![L'onglet Extension identifie sa source sélectionnée et les objets associés capturés à côté des contrôles de placement partagés.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

L'onglet **Extension** affiche la Fonderie sélectionnée et ses objets associés capturés. **Sélectionner la source** choisit un autre bâtiment correspondant ; **Changer de direction** change le côté de continuation. Les contrôles de grille et de transformation existants façonnent les copies proposées. La source solide reste en place.

## Exemple d'Extension régulière

![Un module d'Extension actif à côté de sa source Fonderie existante, avec des convoyeurs et des supports de convoyeur copiés.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

La Fonderie solide est la source existante. La Fonderie cyan, les convoyeurs et les supports sont la copie proposée ; le HUD affiche **Extension 1×1**. Ceci est une prévisualisation non construite.

## Changer de direction

Lorsque l'Extension est active, la molette de la souris fait défiler les directions d'extension tant qu'aucune autre touche de mode Smart n'est maintenue.

## Contrôles du Panneau, de la molette et du clavier

Démarrez explicitement via **K → Extension → Sélectionner la source**, ou utilisez le raccourci au survol. L'onglet Extension réutilise les contrôles de placement pour les compteurs de grille, l'espacement et les transformations prises en charge. Vous pouvez également utiliser les mêmes contrôles de molette/pavé numérique que pour la [Mise à l'échelle de grille](fr-Grid-Scaling). Sans modificateur maintenu, la molette sélectionne la direction d'Extension. Le HUD d'exécution identifie le tracé/les rangées et l'ajustement actif afin que vous puissiez vérifier ce qui changera avant de construire.

## Extension mise à l'échelle

L'Extension mise à l'échelle combine l'Extension avec les contrôles de grille. Utilisez-la lorsque vous souhaitez plusieurs copies ou plusieurs rangées du même module.

Utilisez X pour la série, Y pour les rangées supplémentaires, et **Z pour les couches verticales**. L'espacement Z ajuste la distance entre les étages. Chaque étage répète la disposition horizontale capturée de l'usine et de la logistique ; Smart! ne connecte pas automatiquement les convoyeurs ou les tuyaux entre les étages.

L'espacement, les paliers et la rotation horizontale peuvent façonner le résultat. Vérifiez chaque couche avant de construire.

### Exemple d'Extension mise à l'échelle

![Trois modules d'Extension mise à l'échelle actifs à côté de la même source Fonderie existante.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

La même source produit désormais trois copies de modules cyan, y compris leurs tracés de convoyeurs et leurs supports. Le HUD affiche **Extension 3×1** et le coût en matériaux augmente avec les copies. La source solide reste en place.

## Pompes à eau

Les [Pompes à eau](fr-Water-Extractors) prennent en charge l'Extension et la Restauration horizontales. Chaque élément enfant doit passer les mêmes vérifications de profondeur d'eau et de terrain utilisées par la mise à l'échelle. Cela n'active pas les grilles verticales de Pompes à eau ni le placement libre d'autres extracteurs de ressources.

## Ce que l'Extension copie

Selon le module source et la prise en charge actuelle, l'Extension peut copier :

- Des bâtiments.
- Des convoyeurs et des convoyeurs verticaux.
- Des répartiteurs et des groupeurs.
- Des tuyaux et des jonctions.
- Les supports de sol, empilables, muraux et de plafond de convoyeur associés, ainsi que les supports de sol, empilables et muraux de pipeline.
- Des recettes.
- Des connexions d'alimentation.

Vérifiez toujours la prévisualisation avant de construire. Seules les parties connectées prises en charge sont copiées ; les objets à proximité ne font pas automatiquement partie du module. Les copies conservent les poses de support capturées et les paramètres sélectionnés.

Les recettes copiées, les Éclats de charge et les Somersloops utilisent l'inventaire du joueur qui place les objets. Les objets déjà installés sont conservés ; si vous manquez d'éclats ou de Somersloops, une machine copiée peut se retrouver avec moins d'objets installés.

Sur un serveur d'écoute, l'Extension ou la Restauration d'un client conserve ses paramètres et son état de construction séparément de l'aperçu tenu par l'hôte. Les deux joueurs doivent utiliser la même version Smart!.

## Courbes et opérations incomplètes

Une Extension courbée ne peut pas replacer un module sur la source ou une copie antérieure. Si HUD signale un chevauchement avec une copie antérieure, réduisez le nombre ou modifiez la rotation, l'espacement ou les paliers. Cette vérification empêche le placement répété de modules ; ce n'est pas un détecteur de collisions général.

Les copies ne dupliquent pas la cargaison des convoyeurs existants. Inspectez les matériaux cités et les connexions résultantes. Si une opération signale une opération inachevée, vérifiez le monde avant de la répéter ; une partie déjà terminée peut subsister.

## Vérifiez la disposition capturée

L'Extension conserve les formes des tracés capturés. Inspectez le module connecté complet ainsi que le corps de la machine avant de le répéter : de longs tuyaux ou convoyeurs sources peuvent traverser les copies voisines si l'intervalle de répétition est trop petit pour cette disposition.

Consultez la [Galerie de fonctionnalités](fr-Feature-Gallery) pour des exemples de dispositions d'usine connectées.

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
