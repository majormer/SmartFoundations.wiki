[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# Dépannage

Pour les questions courantes plus générales issues de Discord et de l'historique des versions, consultez la [FAQ](fr-FAQ).

## Les contrôles de Smart! ne font rien

Vérifiez :

- Vous tenez l'Outil de construction FICSIT.
- Vous avez un hologramme d'objet constructible actif.
- Les contrôles de Smart! sont toujours assignés dans Options > Raccourcis clavier > "Contrôles du mod Smart!".
- Vous ne tapez pas dans une zone de recherche ou une autre interface.
- Le mod Smart! est activé.

Touche du panneau par défaut : `K`.

## La molette de la souris tourne au lieu de mettre à l'échelle

C'est normal si aucun mode Smart n'est actif. Smart! laisse la molette de la souris à la rotation native sauf si vous maintenez un modificateur ou une touche de mode Smart.

Pour mettre à l'échelle avec la molette de la souris :

- Maintenez `X` pour X.
- Maintenez `Z` pour Y.
- Maintenez `X + Z` pour Z.

Pour ajuster les transformations avec la molette de la souris :

- Maintenez `;` pour l'Espacement.
- Maintenez `I` pour les Paliers.
- Maintenez `Y` pour le Décalage.
- Maintenez `,` pour la Rotation.

## La connexion automatique a ignoré quelque chose

La connexion automatique ignore les connexions lorsqu'elle ne peut pas les effectuer en toute sécurité.

Lorsque cela se produit, le HUD de Smart! affiche un bref résumé pendant que vous visez — par exemple, *"2 connexion(s) de convoyeur(s) ignorée(s) : trop raide"* — afin que vous puissiez voir que quelque chose ne s'est pas connecté et pourquoi. Certains chemins de connexion automatique omettent la connexion invalide ; les flux de travail nécessitant un itinéraire complet validé peuvent bloquer l'ensemble de la pose. Lisez le message d'aperçu actuel et les coûts.

Les convoyeurs et les pipelines se connectent partout où le jeu vous permettrait d'en placer un à la main, donc "trop raide" ou "forme invalide" n'apparaît désormais que lorsque le convoyeur ou le pipeline ne peut réellement pas être tracé — et pas seulement parce que les connecteurs sont à un angle bizarre. Si une connexion est ignorée, cela signifie généralement qu'un convoyeur ou un pipeline manuel ne pourrait pas être construit non plus.

Raisons courantes :

- La connexion automatique est désactivée.
- Le réglage du niveau n'est pas correct.
- Le connecteur est **trop loin**.
- Le convoyeur est **trop raide** pour être construit (le jeu lui-même rejetterait le convoyeur).
- La forme du convoyeur est **invalide** (la courbe tracée ne peut pas être construite).
- La direction du connecteur est incompatible.
- Une **voie** entre les répartiteurs n'a pas pu être complétée.
- Le poteau électrique n'a pas d'emplacements de connexion libres.

Si une connexion est ignorée car trop raide ou trop loin, déplacer la grille un peu plus loin du bâtiment, ou réduire le décalage de hauteur entre les niveaux, la ramène généralement à portée. Essayez de placer une petite disposition de test pour voir quelle partie perturbe l'aperçu.

## L'extension ne démarre pas

Vérifiez :

- L'extension est activée.
- Vous visez un bâtiment source existant.
- Vous tenez un objet constructible correspondant.
- Il y a de la place dans la direction que Smart! essaie d'étendre.
- Vous n'avez pas appuyé deux fois sur `Num 0` pour désactiver la connexion automatique et l'extension de Smart pour la session.

## L'amélioration de Smart semble bloquée ou risquée

Pour les grandes améliorations de convoyeurs et de convoyeurs verticaux, attendez un moment après la fin de l'amélioration. Les réseaux de convoyeurs peuvent prendre du temps à se stabiliser.

Si les diagnostics semblent toujours mauvais après une très grande amélioration, sauvegardez et rechargez avant d'essayer d'autres actions de réparation.

## La marche est indisponible tout en tenant un pipeline ou un convoyeur

Fermez le Panneau, équipez-vous du **support empilable** correspondant, visez une extrémité ouverte existante, puis rouvrez **K → Marche**. Vérifiez le résumé de reprise. Ne placez pas d'abord un nouveau support de départ. Les accessoires muraux/de sol et les extrémités ambiguës ou occupées ne peuvent pas démarrer un bus repris. Voir [Smart Marche](fr-Smart-Walking).

## Le réglage Activé de la caméra ou sa disposition semble inchangé

Les menus natifs masquent les images de la caméra. Reprenez après avoir modifié l'option Activé. Dans Camera 2.0, une modification explicite de **Toutes les sauvegardes** inclut les remplacements enregistrés pour le monde actuel ; choisissez **Cette sauvegarde** pour une exception locale. Les paramètres du menu sont enregistrés immédiatement, tandis que les modifications de disposition/HUD par glisser-déposer nécessitent de cliquer sur **Terminer / Verrouiller**. L'action Annuler partagée ignore les modifications de disposition en attente. Aucun rechargement du monde n'est requis pour ces paramètres.

## Signaler des problèmes

Lorsque vous signalez un problème, incluez :

- Ce que vous essayiez de construire.
- Le nom de l'objet constructible.
- La taille de la grille.
- Quelle fonctionnalité Smart était active.
- Si Auto-Connect ou Extension était impliqué.
- Solo ou multijoueur.
- Hôte ou client, si multijoueur.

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
