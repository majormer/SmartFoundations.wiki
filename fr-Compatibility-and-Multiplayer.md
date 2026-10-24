[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# Compatibilité et Multijoueur

Smart! est conçu pour être compatible avec les sauvegardes. Il place des bâtiments Satisfactory normaux et facture des coûts en matériaux normaux.

## Version de jeu prise en charge

Smart! 35.0.0 cible **Satisfactory 1.2.4 / CL 502094 ou plus récent** et **SML 3.12.x**. Mettez à jour le jeu et le chargeur de mods avant l'installation. Les anciennes versions du jeu ne sont pas prises en charge.

Smart Camera 2.0 et Smart! 35.0 doivent être mis à jour en tant que paire compatible lorsque les deux sont installés. Camera fonctionne également seul ; les outils de construction de Smart ne nécessitent pas Camera. Les préférences de Camera et l'apparence de HUD appartiennent à chaque joueur local, pas à tout le monde sur le serveur.

## Sécurité de la sauvegarde

Si vous retirez Smart!, les bâtiments qu'il a placés devraient rester des bâtiments Satisfactory normaux. Vous perdez les outils de confort de Smart!, mais l'usine devrait toujours être chargeable.

## Autres Mods

Smart! fonctionne mieux avec :

- Éléments constructibles natifs.
- Éléments constructibles moddés qui se comportent comme des éléments constructibles Satisfactory normaux.
- Comportement de placement et d'hologramme standard.

Certains éléments constructibles moddés ou inhabituels peuvent ne pas se mettre à l'échelle correctement tant que Smart! n'a pas de prise en charge explicite pour eux.

## Multijoueur

Smart! fonctionne en multijoueur sur les serveurs dédiés. Chaque fonctionnalité Smart! — Mise à l'échelle de grille, Connexion automatique (convoyeurs, tuyaux et alimentation), Smart Plans, Extension, Smart Améliorer, Smart Restaurer et Smart Démanteler — fonctionne lorsque vous jouez en tant que client, avec les coûts de construction normaux. Tout ce que Smart! place est un bâtiment de jeu standard, entièrement répliqué : les autres joueurs le voient, peuvent l'utiliser et le démonter, comme si vous l'aviez construit à la main.

- **Serveurs dédiés :** Windows et Linux sont pris en charge.
- **Limite de taille des Smart Plans :** le placement d'une seule grille de plan sur un serveur est plafonné (environ quelques milliers de bâtiments, ou quelques centaines de convoyeurs/tuyaux de connexion, selon la limite atteinte en premier). Si vous dépassez cette limite, Smart! refuse le placement — le HUD vous indique de construire en sections plus petites, et la grille reste active pour que vous puissiez le faire. La limite de charge utile de construction sûre s'applique également en solo et en sessions d'hébergement local. Désactivez [Smart Assistance](fr-Smart-Assistance) et sélectionnez à nouveau la recette pour placer normalement un grand plan vanilla.
- **Les grandes grilles se construisent progressivement :** la validation d'une construction mise à l'échelle très grande la construit en arrière-plan en quelques instants, afin que le serveur reste réactif et que personne ne soit déconnecté pendant la construction.
- **Pour les administrateurs de serveur :** installez la même version Smart! sur le serveur et sur chaque client. Le Gestionnaire de Mods maintient ces versions synchronisées lors des mises à jour.
- **Smart Camera** (le mod compagnon) fonctionne également en multijoueur.

Le multijoueur est plus récent que le mode solo, donc si quelque chose se comporte différemment dans une session multijoueur par rapport au mode solo, c'est un bug — veuillez le signaler sur GitHub ou Discord, et mentionnez ce que vous construisiez et si vous étiez l'hôte ou un client.

Le basculement de l'assistance de session de chaque joueur n'affecte que ses propres outils de construction. L'Extension/Restauration à distance maintient la prévisualisation et les paramètres de l'hôte du serveur local séparés de l'opération du client.

## Rapports connus toujours en cours d'investigation

- Crashes intermittents liés à la pluie/démontage ([#514](https://github.com/majormer/SmartFoundations/issues/514)) ; la protection est améliorée, mais la cause sous-jacente n'est pas résolue.
Les profils d'espacement de bâtiments tiers ne sont généralement pas maintenus. Un espacement manuel compatible est une solution de contournement, pas une promesse de support pour l'ensemble complet des bâtiments d'un autre mod.

Lors de la signalisation de ces problèmes, incluez les versions du jeu/Smart!/SML, si vous êtes hôte ou client, la disposition et les paramètres, les autres mods installés, et une sauvegarde ou un plan qui reproduit le comportement si disponible.

## Modeleur de plan

Les placements natifs pris en charge conservent la propriété du Modeleur afin d'être capturés lorsque le Plan est enregistré. Smart ne supprime pas les restrictions natives du Modeleur : un bâtiment invalide là-bas en vanilla ne devient pas valide via Smart. Consultez [Bâtiments pris en charge](fr-Supported-Buildings) pour les workflows applicables.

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
