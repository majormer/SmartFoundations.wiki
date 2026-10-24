[English](Controls) · [Deutsch](de-Controls) · [Español](es-Controls) · [Français](fr-Controls) · [Italiano](it-Controls) · [日本語](ja-Controls) · [한국어](ko-Controls) · [Polski](pl-Controls) · [Português (Brasil)](pt-BR-Controls) · [Русский](ru-Controls) · [Türkçe](tr-Controls) · [简体中文](zh-Hans-Controls) · [繁體中文](zh-Hant-Controls) · [Български](bg-Controls) · [Magyar](hu-Controls) · [Norsk](no-Controls) · [Українська](uk-Controls) · [Tiếng Việt](vi-Controls) · [العربية](ar-Controls) · [فارسی](fa-Controls) · [ไทย](th-Controls)

> Les captures d’écran communes montrent l’interface en anglais.

# Commandes

Les commandes Smart! sont disponibles dans **Options > Raccourcis clavier > « Commandes du mod Smart! »**, vous pouvez donc les remapper. (Les touches de Smart! Camera se trouvent dans la section adjacente **« Commandes Smart! Camera »**.)

## Choisir une méthode de commande

| Fonctionnalité | Panneau Smart | Commandes et retours dans le monde |
|---|---|---|
| Grille et transformations | **K → Mise à l'échelle** : comptes directs, espacement, paliers, décalage et rotation | Modificateur + molette ou pavé numérique ; HUD affiche la cible et la valeur actuelles |
| Connexion auto | Section de connexion applicable ; `U` ouvre les paramètres de connexion sur les objets constructibles pris en charge | Les itinéraires générés et les flèches de flux apparaissent dans l'aperçu ; le tir normal de l'outil de construction les construit |
| Extension | **K → Extension → Sélectionner la source** ; résumé de la source, direction et contrôles de placement | Le survol de la source correspondante reste un raccourci ; la molette non modifiée fait défiler la direction ; les contrôles de mise à l'échelle répètent le module |
| Marche | **K → Marche** : contrôles de segment, d'itinéraire et de connexion | Dirigez-vous en utilisant les commandes de Marche documentées ; HUD signale le segment et l'itinéraire actifs |
| Amélioration | **K → Améliorer** : Rayon/Réseau, cible, scan, niveaux et revue des matériaux | **Sélectionner la cible** du réseau accepte temporairement un clic dans le monde ; HUD n'est pas un formulaire d'amélioration |
| Restauration | **K → Restaurer** : Préréglages de grille et Modules | Après le chargement, ajustez l'aperçu avec les contrôles de mise à l'échelle ; `U` + `Num 9/3` fait défiler les restaurations récentes |
| Disposition HUD/Caméra | `F8` ouvre l'édition de la disposition | Glisser/redimensionner lorsque déverrouillé ; **Terminer / Verrouiller** valide ; le mode/zoom de la caméra ont aussi leurs propres touches |

Seules les commandes applicables à l'objet constructible sélectionné sont proposées. Le HUD est un retour en direct, pas un autre panneau de saisie directe. Les valeurs par défaut ci-dessous peuvent être remappées ; consultez la page de chaque fonctionnalité pour son flux de travail et ses restrictions.

![Le panneau de mise à l'échelle propose une saisie directe des valeurs de placement à côté de l'aperçu dans le monde.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

Le panneau permet de saisir directement les valeurs ; la molette et le clavier ajustent le même placement, avec un retour visuel dans le HUD.

## Touches par défaut

| Touche | Action |
|-----|--------------|
| `K` | Ouvrir ou fermer la fenêtre commune Mise à l'échelle / Extension / Marche / Amélioration / Restauration |
| `F8` | Modifier la disposition HUD ; avec Smart Camera installé, modifier les dispositions HUD et caméra ensemble |
| `Num Decimal` | Activer/désactiver l'assistance de construction Smart pour cette session |
| `Num 8` | Augmenter la valeur active |
| `Num 5` | Diminuer la valeur active |
| `Num 6` | Augmenter le nombre de grille Y |
| `Num 4` | Diminuer le nombre de grille Y |
| `Num 9` | Augmenter le nombre de grille Z |
| `Num 3` | Diminuer le nombre de grille Z |
| `X` | Maintenir pour ajuster X avec les commandes partagées ou la molette de souris |
| `Z` | Maintenir pour ajuster Y avec les commandes partagées ou la molette de souris |
| `X + Z` | Maintenir les deux pour ajuster Z avec les commandes partagées ou la molette de souris |
| `;` | Maintenir le mode Espacement |
| `I` | Maintenir le mode Paliers |
| `Y` | Maintenir le mode Décalage |
| `,` | Maintenir le mode Rotation |
| `Num 0` | Faire défiler l'axe du mode actif |
| `U` | Sélection de recette sur les bâtiments de production ; paramètres de connexion ou supports de panneau sur les objets constructibles applicables |
| `Num 1` | Activer/désactiver les flèches de direction |
| `Mouse Wheel` | Ajuster le mode Smart actif, ou rotation vanilla si aucun mode Smart n'est actif |

## Désactiver temporairement Smart

Appuyez sur **Num Décimal** pour activer/désactiver l'assistance de construction Smart pour votre session actuelle. La désactivation annule l'aperçu Smart actif. Sélectionnez à nouveau une recette pour placer normalement, y compris les plans vanilla trop grands pour un placement Smart. Appuyez sur la même touche pour réactiver l'assistance.

Vos paramètres de mod sauvegardés restent intacts. Ce choix survit aux changements de recette et au rangement de l'outil, et chaque joueur en multijoueur contrôle sa propre assistance. Réassignez **Activer/Désactiver Smart (Session)** dans les Options si votre clavier n'a pas de pavé numérique. Ceci est distinct du raccourci de double-appui sur Num 0 décrit ci-dessous.

Consultez [Smart Assistance](fr-Smart-Assistance) pour le flux de travail complet.

## Mise à l'échelle de base

Lorsque vous mettez simplement une grille à l'échelle :

- `Num 8` / `Num 5` modifie X.
- `Num 6` / `Num 4` modifie Y.
- `Num 9` / `Num 3` modifie Z.

Pour la mise à l'échelle via la molette de la souris, maintenez `X`, `Z`, ou les deux.

## Touches de mode

Certaines touches sont maintenues pour modifier temporairement l'effet des commandes d'augmentation/diminution.

| Maintenir | Mode | Utiliser pour |
|------|------|------------|
| `;` | Espacement | Ajouter ou retirer des espaces |
| `I` | Paliers | Élever chaque rangée ou colonne |
| `Y` | Décalage | Décaler les rangées ou les couches |
| `,` | Rotation | Créer un arc horizontal |
| `U` | Recette | Choisir ou effacer une recette |

Tout en maintenant l'un de ces modes, utilisez `Num 8`, `Num 5`, ou la molette de la souris pour ajuster la valeur. Appuyez sur `Num 0` — ou appuyez rapidement **de nouveau sur la touche de mode que vous maintenez** — pour changer l'axe édité par le mode, sans avoir à atteindre le pavé numérique.

## Décalage : Empilement et À plat

Le Décalage propose quatre motifs, regroupés en deux familles :

- **Empilement** — une pile verticale qui penche en montant.
- **À plat** — une rangée qui dérive latéralement en avançant.

`Num 0` bascule entre Empilement et À plat, appuyer de nouveau sur la touche de Décalage (`Y`) change la direction au sein de la famille, et `Num 9` / `Num 3` passent directement à Empilement ou À plat.

## Commandes relatives au joueur (optionnel)

Activez **Commandes relatives au joueur** dans les paramètres du mod (Comportement de construction) et la construction suivra la direction où vous regardez au lieu des axes fixes de la boussole :

- La **molette de la souris** agrandit la construction dans la direction où vous regardez.
- Le pavé numérique devient une **boussole** : `Num 8` / `Num 5` loin de vous et vers vous, `Num 6` / `Num 4` à votre droite et à votre gauche, `Num 9` / `Num 3` vers le haut et vers le bas.
- Tout en maintenant un mode de transformation, le HUD indique ce que la molette contrôle — **Avant**, **Latéral**, ou **Vertical** — et un appui rapide sur la touche de mode bascule entre eux.

C'est désactivé par défaut, donc vos commandes classiques restent inchangées jusqu'à ce que vous l'activiez. Le Panneau Smart reste toujours sur les axes fixes X/Y/Z.

## Supports pivotés et commandes de route

Pour les parcours muraux verticaux de Pipeline/Hypertube avec l'option Relative au joueur activée, **X+Z + molette** met à l'échelle verticalement et **Z + molette** met à l'échelle latéralement. Le Panneau continue d'exposer les axes X/Y/Z du bâtiment ; les flèches indiquent les directions pivotées. Les commandes natives des piliers suivent de même le cadre incliné accepté.

La Marche utilise des commandes relatives au segment pour l'avancement, les voies, les niveaux, les virages, la montée et le décalage. L'option Relative au joueur ne remappe pas ces significations de route. Démarrez ou reprenez un bus de conduit en maintenant son **support empilable correspondant**, et non la recette du tuyau/convoyeur elle-même. Consultez [Smart Marche](fr-Smart-Walking).

Paramètres par défaut de la caméra : `[` fait défiler les angles de la caméra de construction, `]` + molette ajuste la distance, et **F8** entre/sort du mode d'édition de disposition. Chaque action peut être réassignée. En dehors du Mode Édition, les superpositions n'interceptent pas les clics de placement. Les caméras fournies avec des poses absolues dans le monde utilisent les commandes de visée du mod qui les fournit plutôt que les touches d'angle de la caméra de construction.

## Répéter une restauration récente

Maintenez `U` et appuyez sur `Num 9` pour parcourir les préréglages de Restauration Smart appliqués durant cette session (du plus récent au plus ancien), ou `Num 3` pour revenir en arrière. Chaque préréglage s'active comme si vous appuyiez sur **Appliquer** dans le Panneau Smart — ainsi, placer la même restauration à répétition se résume à viser, cliquer, `U` + `Num 9`, viser, cliquer.

## Double-appui sur Num 0

Un double-appui sur `Num 0` sans maintenir de touche de mode active/désactive la Connexion automatique et l'Extension Smart pour la session en cours. Ceci est utile lorsque Smart! essaie d'aider mais que vous souhaitez un placement normal unique.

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
