[English](Smart-Panel-and-HUD) · [Deutsch](de-Smart-Panel-and-HUD) · [Español](es-Smart-Panel-and-HUD) · [Français](fr-Smart-Panel-and-HUD) · [Italiano](it-Smart-Panel-and-HUD) · [日本語](ja-Smart-Panel-and-HUD) · [한국어](ko-Smart-Panel-and-HUD) · [Polski](pl-Smart-Panel-and-HUD) · [Português (Brasil)](pt-BR-Smart-Panel-and-HUD) · [Русский](ru-Smart-Panel-and-HUD) · [Türkçe](tr-Smart-Panel-and-HUD) · [简体中文](zh-Hans-Smart-Panel-and-HUD) · [繁體中文](zh-Hant-Smart-Panel-and-HUD) · [Български](bg-Smart-Panel-and-HUD) · [Magyar](hu-Smart-Panel-and-HUD) · [Norsk](no-Smart-Panel-and-HUD) · [Українська](uk-Smart-Panel-and-HUD) · [Tiếng Việt](vi-Smart-Panel-and-HUD) · [العربية](ar-Smart-Panel-and-HUD) · [فارسی](fa-Smart-Panel-and-HUD) · [ไทย](th-Smart-Panel-and-HUD)

> Les captures d’écran communes montrent l’interface en anglais.

# Panneau Smart et HUD

Appuyez sur **K** avec un constructible pris en charge sélectionné. Les outils de Smart partagent une seule fenêtre, avec les contrôles qui s'appliquent à votre bâtiment actuel.

![Onglets de tâche partagés et contrôles de placement alignés](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Choisir une tâche

| Onglet | Utilisez-le pour |
|---|---|
| **Mise à l'échelle** | Répéter le bâtiment sélectionné et modifier sa grille, son espacement, ses paliers, son décalage et sa rotation |
| **Extension** | Sélectionner un module d'usine correspondant existant, inspecter les objets associés capturés et le répéter |
| **Marche** | Diriger un itinéraire connecté, ou reprendre un bus existant compatible |
| **Améliorer** | Scanner l'infrastructure existante, choisir un niveau et examiner les coûts de remplacement |
| **Restaurer** | Enregistrer/charger des Préréglages de grille ou des Modules capturés |

Les tâches disponibles suivent le bâtiment sélectionné. Les rails et les Voies de véhicule ouvrent directement Marche et n'offrent pas de Mise à l'échelle ordinaire. La recette du pipeline seul peut ouvrir Améliorer ; pour démarrer ou reprendre une marche de pipeline, équipez d'abord le **support empilable** correspondant.

Passer à Améliorer suspend une marche active. Passer à une tâche qui annulerait un itinéraire non construit demande une confirmation. Lisez l'avertissement avant de continuer ; refuser conserve l'itinéraire.

## Placement et paramètres en direct

La Mise à l'échelle maintient X/Y/Z dans des colonnes alignées. Ces champs restent relatifs au bâtiment même si les Contrôles relatifs au joueur sont activés. Les flèches colorées indiquent les directions réelles.

**Appliquer le placement immédiatement** contrôle la géométrie du placement. Lorsqu'il est désactivé, modifiez la grille et les transformations, puis appuyez sur **Appliquer** pour mettre à jour l'aperçu du monde. Appliquer ne construit rien. Fermer annule les modifications de placement non appliquées. **Réinitialiser** réinitialise les contrôles de placement.

Les préférences de connexion, les recettes de production et les contrôles natifs du bâtiment applicable sont des **paramètres en direct**. Par exemple, modifier le routage du pipeline reconstruit son aperçu immédiatement ; la rotation du support mural modifie le support lui-même. Ils sont étiquetés séparément et n'attendent pas le bouton Appliquer du placement. Vérifiez l'aperçu et le devis des matériaux avant d'utiliser l'Outil de construction FICSIT.

## Aide et position de la fenêtre

Survolez un petit bouton **?** à côté d'un bâtiment ou d'une étiquette de section pour obtenir de l'aide. Cliquez pour garder les détails développés ; cliquez à nouveau pour les replier. Chaque tâche explique son propre flux de travail.

Faites glisser la barre de titre avec le bouton gauche de la souris, ou utilisez le geste de glissement existant avec le bouton droit. Un panneau déplacé manuellement mémorise sa position entre les sauvegardes. Les paramètres du mod offrent une réinitialisation de la position.

## HUD pendant la construction

Le HUD affiche la valeur active, les compteurs de grille colorés et les indications de contrôle pertinentes. **Contrôles : Relatif au bâtiment** ou **Contrôles : Relatif au joueur** indique comment la molette et les touches directionnelles se comportent. L'étiquette décrit les contrôles, et non le thème visuel sélectionné.

Pendant la Marche, le HUD identifie la famille d'itinéraire et le segment actuel. Les indications changent pour les opérations d'itinéraire telles que l'avancement, les virages et la montée. Les contrôles remappés sont reflétés dans les indications.

![HUD partagé et éditeur de caméra avec une seule action Terminer / Verrouiller](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/layout-editor.png)

## Déplacer, redimensionner et personnaliser le HUD

Entrez en **Mode Édition** avec **F8** par défaut, ou choisissez **Modifier la disposition du HUD après Reprise** dans les paramètres du mod. Faites glisser la barre de titre du HUD pour le déplacer et utilisez sa poignée de redimensionnement ou le champ Échelle pour modifier sa taille. Choisissez parmi les six thèmes ; la famille de polices multilingue existante est conservée.

Avec Smart Camera installé, la même session d'édition inclut les fenêtres de caméra. **Terminer / Verrouiller** enregistre les modifications en attente du HUD et de la disposition de la caméra ensemble. **Annuler** ou Échap annule les modifications en attente. Les entrées de construction normales et le HUD de mise à l'échelle habituel reviennent lorsque l'éditeur se ferme.

L'apparence du HUD et les positions des panneaux s'appliquent **à toutes les sauvegardes de votre installation**. Le sélecteur Toutes les sauvegardes / Cette sauvegarde de l'éditeur de caméra s'applique uniquement aux préférences de caméra. **Réinitialiser l'apparence du HUD** restaure les valeurs par défaut du HUD. En dehors du Mode Édition, le HUD est verrouillé et n'intercepte pas les clics de construction.

Voir [Contrôles](fr-Controls), [Marche Smart](fr-Smart-Walking), [Amélioration Smart](fr-Smart-Upgrade), [Restauration Smart](fr-Smart-Restore) et [Smart Camera](fr-Smart-Camera).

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
