[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> Les captures d’écran communes montrent l’interface en anglais.

# Restauration Smart

La Restauration Smart enregistre votre travail Smart! afin que vous puissiez le réutiliser plus tard, le partager, ou reproduire un module d'usine entier de la même manière à chaque fois. Ouvrez **K → Restaurer** dans le [Panneau Smart](fr-Smart-Panel-and-HUD) partagé. Ses deux sous-onglets sont **Préréglages de grille** et **Modules**.

C'est la réponse à « J'ai passé des heures à régler cette disposition — comment la récupérer ? »

![Tâche de Restauration avec les sous-onglets Préréglages de grille et Modules](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## Préréglages de grille

Un Préréglage de grille enregistre tout ce que vous avez configuré dans le Panneau Smart, sous forme de préréglage nommé que vous pouvez recharger en un clic :

- Taille de la grille (X, Y, Z).
- Espacement, Paliers, Décalage et Rotation.
- Le bâtiment et sa recette de production sélectionnée.
- Les paramètres de Connexion automatique.

Utilisez l'onglet Préréglages de grille pour :

- **Enregistrer depuis le Panneau** — nommez votre configuration actuelle du panneau et enregistrez-la comme préréglage.
- **Charger dans le Panneau** — rechargez un préréglage enregistré dans le panneau pour l'affiner avant la construction, ou appliquez-le tel quel.
- **Exporter le Code / Importer le Code** — partagez un préréglage sous forme de code, ou chargez-en un partagé par quelqu'un d'autre.

Chaque préréglage affiche un résumé en langage clair de son contenu (bâtiment, grille, transformations, recette) afin que vous puissiez les distinguer d'un coup d'œil.

## Modules

Un Module capture un ensemble complet de **manifold Extension** — une unité câblée de bâtiments avec leurs convoyeurs, pipelines, convoyeurs verticaux, répartiteurs et alimentation — que vous pouvez reproduire à plusieurs reprises.

- Après avoir prévisualisé ou construit une [Extension](fr-Extend) Smart, elle se retrouve dans le **Presse-papiers d'Extension** en haut de l'onglet. **Enregistrer comme Module** transforme cette disposition capturée en un Module nommé et réutilisable.
- **Charger le module** pour un Module enregistré afin de reconstruire cette disposition : l'outil de construction peut ouvrir automatiquement son bâtiment source et afficher un aperçu en direct que vous pouvez **estampiller** (tirer pour placer, à plusieurs reprises) et **ajuster par défilement** à la volée.
- Parce qu'un Module restauré n'est pas verrouillé sur un seul côté comme une Extension mise à l'échelle fraîche, vous pouvez **redimensionner la série dans les deux sens** le long de son axe avant de placer — faites défiler dans un sens pour l'agrandir dans un sens, dans l'autre sens pour l'agrandir dans l'autre.
- **Exporter le code / Importer le code** partagent les Modules de la même manière que les préréglages.

Chaque Module affiche un résumé de ses composants (nombre de convoyeurs, pipelines, répartiteurs, etc.) afin que vous sachiez ce qu'il reconstruit.

![L'onglet Modules affiche une disposition de Constructeurs capturée et l'entrée enregistrée correspondante à côté des bâtiments d'origine.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

L'onglet Modules affiche une disposition de Constructeurs capturée et l'entrée enregistrée correspondante à côté des bâtiments d'origine.

## Couches et Modules enregistrés

Utilisez **Z de la grille** pour répéter le module enregistré sur des étages supplémentaires, et **l'espacement Z** pour ajuster l'intervalle entre les étages. Chaque couche reconstruit ses usines et infrastructures capturées avec les coûts de matériaux normaux.

Enregistrer après une Extension mise à l'échelle capture **un module complet**, afin qu'il puisse être répété dans la Restauration. Si un module plus ancien contient des poteaux/câbles supplémentaires ou ne peut pas identifier ses extrémités de câble, recapturez-le depuis une disposition fonctionnelle. Les dispositions enregistrées existantes ne sont pas réécrites automatiquement.

Les trous de plancher pour les pipelines conservent leurs accessoires haut et bas capturés sur le bon étage. Les câbles d'alimentation préservent chaque face de sortie et ses emplacements disponibles. Un câble au-delà de la portée normale du jeu rend la prévisualisation de Restauration invalide ; réduisez l'espacement ou ajustez la disposition avant de construire. Une modification de la disposition source ou du coût des matériaux peut également nécessiter de sélectionner à nouveau la source.

Les Modules Pompe à eau restent horizontaux et valident la profondeur de l'eau et le terrain pour chaque élément associé. Les supports d'itinéraire associés conservent leur placement capturé. La Restauration n'active pas le clonage arbitraire des bâtiments d'usine d'un autre mod.

**Charger dans le panneau** charge les valeurs de placement modifiables ; il ne construit pas une grille enregistrée. **Charger le module** active une disposition capturée pour le placement. Lisez le résumé et le devis des matériaux de l'entrée sélectionnée avant de construire.

## Contrôles du panneau et du monde

Utilisez **K → Restaurer** pour enregistrer, sélectionner, charger, importer ou exporter des dispositions. Après le chargement, utilisez le Panneau de mise à l'échelle ou les contrôles molette/pavé numérique pour ajuster le placement ; le HUD indique la grille résultante et l'ajustement actif. Appuyez sur le bouton de tir de l'Outil de construction FICSIT pour le construire au coût affiché.

Pour parcourir les restaurations récemment appliquées sans rouvrir le Panneau, maintenez `U` et appuyez sur `Num 9` pour le préréglage récent suivant ou sur `Num 3` pour revenir en arrière. Voir [Contrôles](fr-Controls).

## Le partage est sûr pour la progression

Les préréglages partagés et les Modules sont vérifiés par rapport à vos déblocages actuels avant de pouvoir être importés ou appliqués. Si l'un d'eux nécessite un bâtiment, une recette, un niveau de convoyeur ou de pipeline, un convoyeur vertical, un répartiteur, un groupeur, un composant électrique ou une autre pièce que vous n'avez pas encore débloquée, Smart! le rejette au lieu de vous laisser construire quelque chose que vous ne pourriez pas placer manuellement.

Cela garantit l'intégrité des configurations partagées : l'importation de l'une d'elles ne saute jamais une étape de progression.

## Contenu des convoyeurs et achèvement

Les Modules enregistrés décrivent la construction et les paramètres ; ils ne dupliquent pas la cargaison active des convoyeurs. Passez en revue le devis complet des matériaux avant le placement. Si une opération signale une opération inachevée, inspectez ce qui a été placé avant de réessayer ; l'annulation ne promet pas d'annuler la construction déjà effectuée.

## Voir aussi

- [Extension](fr-Extend) — la fonctionnalité dont les Modules capturent les collecteurs.
- [Panneau et HUD de Smart](fr-Smart-Panel-and-HUD) — où se trouve l'onglet Restaurer.
- [Mise à l'échelle de grille](fr-Grid-Scaling) et [Transformations](fr-Transforms) — ce qu'un Préréglage de grille enregistre.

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
