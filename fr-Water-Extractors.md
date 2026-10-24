[English](Water-Extractors) · [Deutsch](de-Water-Extractors) · [Español](es-Water-Extractors) · [Français](fr-Water-Extractors) · [Italiano](it-Water-Extractors) · [日本語](ja-Water-Extractors) · [한국어](ko-Water-Extractors) · [Polski](pl-Water-Extractors) · [Português (Brasil)](pt-BR-Water-Extractors) · [Русский](ru-Water-Extractors) · [Türkçe](tr-Water-Extractors) · [简体中文](zh-Hans-Water-Extractors) · [繁體中文](zh-Hant-Water-Extractors) · [Български](bg-Water-Extractors) · [Magyar](hu-Water-Extractors) · [Norsk](no-Water-Extractors) · [Українська](uk-Water-Extractors) · [Tiếng Việt](vi-Water-Extractors) · [العربية](ar-Water-Extractors) · [فارسی](fa-Water-Extractors) · [ไทย](th-Water-Extractors)

> Les captures d’écran communes montrent l’interface en anglais.

# Pompes à eau

Les Pompes à eau prennent en charge les grilles horizontales Smart, l'Extension et la Restauration. Leurs destinations doivent rester des emplacements d'eau valides.

## Mettre à l'échelle ou étendre une rangée

Sélectionnez une Pompe à eau et utilisez les compteurs de grille X/Y et l'espacement pour une disposition horizontale. Pour étendre, maintenez la pompe correspondante et visez une pompe existante, puis inspectez la pompe copiée et les connexions de pipeline prises en charge avant de construire. Voir [Extension](fr-Extend) pour la direction et les contrôles des modules capturés.

Chaque élément enfant utilise les vérifications de profondeur d'eau et de terrain déjà appliquées par la mise à l'échelle de Smart. Une première pompe valide ne rend pas les autres destinations valides. Déplacer la rangée sur des eaux peu profondes ou du terrain peut l'invalider.

![Un aperçu horizontal de deux Pompes à eau avec Smart à côté de leurs contrôles de Mise à l'échelle, avec la répétition verticale désactivée.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

Cet aperçu **2×1×1** répète deux Pompes à eau horizontalement dans de l'eau réelle. Les deux destinations ont passé la validation de placement ; **Grille Z** et **Espacement Z** sont désactivés. Les aperçus bleus ne sont pas construits, et aucun collecteur de tuyaux n'est affiché. La mise en chaîne de l'alimentation est activée dans cet exemple.

## Relier les sorties

Après avoir placé la grille horizontale de pompes, alignez une rangée correspondante de Jonctions de pipeline sur leurs sorties. Avec Auto-Connect des tuyaux activé, inspectez les courtes branches et le pipeline commun avant de construire. Évitez la rive et les rochers sur tout le trajet. Les règles de placement et les coûts en matériaux habituels s'appliquent.

![Deux Pompes à eau répétées horizontalement, avec de courtes branches Auto-Connect vers un pipeline commun.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

Deux Pompes à eau répétées horizontalement, avec de courtes branches Auto-Connect vers un pipeline commun.

Cet exemple montre l'ensemble connecté. Alimentez les pompes en électricité pour les faire fonctionner.

## Choisir les contrôles

Pour une grille horizontale, ouvrez **K → Mise à l'échelle** et entrez **Grille X/Y** et **Espacement X/Y**, ou utilisez les [contrôles de mise à l'échelle via molette et pavé numérique](fr-Controls). Le HUD d'exécution indique la grille et l'espacement actifs, tandis que l'aperçu dans le monde montre où chaque pompe à eau sera placée. Les contrôles de grille verticale n'activent pas une autre couche d'eau.

Pour l'Extension, visez un extracteur existant compatible avec la recette correspondante équipée, puis ajustez la ligne capturée à l'aide du Panneau ou des contrôles du monde. Pour un Module enregistré, utilisez le flux de travail Restauration ci-dessous. Dans tous les cas, inspectez chaque destination et son routage de pipeline avant d'utiliser l'Outil de construction FICSIT.

## Restaurer une disposition enregistrée

Capturez la disposition d'Extension prise en charge en tant que Module, puis utilisez **K → Restaurer → Modules → Charger le module** pour la prévisualiser à nouveau. Revérifiez chaque destination et le coût total en matériaux ; la Restauration valide toujours les emplacements d'eau.

Les Pompes à eau restent horizontales : les grilles verticales et les couches d'Extension/Restauration verticales sont exclues. Les autres extracteurs de ressources ne bénéficient pas de la mise à l'échelle par placement libre grâce à cette prise en charge. Les Foreuses peuvent plutôt utiliser [Smart Améliorer](fr-Smart-Upgrade) sur leurs nœuds de ressources d'origine.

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
