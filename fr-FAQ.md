[English](FAQ) · [Deutsch](de-FAQ) · [Español](es-FAQ) · [Français](fr-FAQ) · [Italiano](it-FAQ) · [日本語](ja-FAQ) · [한국어](ko-FAQ) · [Polski](pl-FAQ) · [Português (Brasil)](pt-BR-FAQ) · [Русский](ru-FAQ) · [Türkçe](tr-FAQ) · [简体中文](zh-Hans-FAQ) · [繁體中文](zh-Hant-FAQ) · [Български](bg-FAQ) · [Magyar](hu-FAQ) · [Norsk](no-FAQ) · [Українська](uk-FAQ) · [Tiếng Việt](vi-FAQ) · [العربية](ar-FAQ) · [فارسی](fa-FAQ) · [ไทย](th-FAQ)

# Foire aux questions

Cette FAQ est basée sur le comportement actuel de Smart! et les questions courantes sur Discord depuis l'ère de la reconstruction, à partir de la sortie publique du 21 octobre 2025 pour Satisfactory 1.1.

Smart! a été reconstruit par phases. Si vous vous souvenez qu'une fonctionnalité manquait fin 2025, elle est peut-être revenue depuis.

## Smart! est-il revenu à l'ancien Smart ?

Oui. L'ensemble de fonctionnalités original de Smart est de retour, mais il est revenu pièce par pièce pendant la reconstruction. Certaines versions ultérieures ont également ajouté de nouvelles fonctionnalités que l'original Smart n'avait jamais eues.

Ces fonctionnalités n'ont pas été simplement recopiées. À chaque retour de fonctionnalité, elle a été examinée, reconstruite pour la version actuelle de Satisfactory/Unreal, et souvent améliorée. Par exemple, Auto-Connect ne se contente plus de recréer l'ancien comportement des convoyeurs en ligne droite : Smart! génère désormais de vraies splines de convoyeurs, et la famille Auto-Connect s'est étendue pour inclure l'auto-connexion des tuyaux et de l'alimentation.

- 21 octobre 2025 : Smart! est revenu avec la mise à l'échelle de grille, l'espacement, les paliers, le décalage, HUD, les flèches et la prise en charge des raccourcis clavier.
- 18 novembre 2025 : Auto-Connect des convoyeurs est revenu.
- 22-25 novembre 2025 : Auto-Connect des tuyaux et de l'alimentation a suivi.
- 13 décembre 2025 : L'Extension est revenue.
- 21 février 2026 : Smart Améliorer et Smart Démanteler ont été ajoutés en tant que nouvelles fonctionnalités.
- 23 février 2026 : L'Extension mise à l'échelle a été ajoutée en tant que nouvelle fonctionnalité, combinant la mise à l'échelle et l'Extension d'une manière que l'original Smart ne prenait pas en charge.
- 3 mai 2026 : Smart Restauration améliorée a ajouté des préréglages partageables et la restauration de la topologie d'Extension.

Si un ancien commentaire dit « Smart n'a pas encore l'Extension » ou « les tuyaux ne sont pas encore pris en charge », vérifiez la date. C'était vrai pendant une partie de la reconstruction, mais pas pour la version actuelle.

## Manque-t-il quelque chose de l'original Smart ?

Non. En ce qui concerne l'ensemble de fonctionnalités original de Smart, la version actuelle de Smart! a restauré les fonctionnalités majeures dont les joueurs se souviennent : mise à l'échelle, transformations, auto-connexion, Extension, préréglages de type Restauration et prise en charge de la caméra compagnon.

Le multijoueur sur les serveurs dédiés — la dernière grande pièce — est sorti dans la version 32.0.0.

## Smart! est-il un mod de triche ?

Non. Smart! utilise les bâtiments normaux de Satisfactory et les coûts de matériaux normaux.

Le mod est conçu pour supprimer le travail de placement répétitif, pas pour contourner la progression. Il ne devrait construire que des choses que vous pourriez placer manuellement, et les préréglages partagés sont vérifiés par rapport à vos déblocages actuels avant de pouvoir être importés ou appliqués.

## Puis-je retirer Smart! d'une sauvegarde ?

Smart! est conçu pour laisser derrière lui des objets constructibles natifs. Votre usine ne devrait pas dépendre de bâtiments personnalisés spécifiques à Smart pour se charger.

Sauvegardez avant de modifier la configuration de n'importe quel mod. Si vous avez utilisé Smart Camera, retirez ce mod compagnon séparément.

## Smart! fonctionne-t-il en multijoueur ?

Oui. Smart! fonctionne en multijoueur sur les serveurs dédiés (Windows et Linux). Chaque fonctionnalité — mise à l'échelle, Auto-Connect, Extension, Smart Marche, Smart Améliorer, Smart Restauration et Smart Démanteler — fonctionne lorsque vous jouez en tant que client, avec des coûts de construction normaux, et tout ce que Smart! place est un bâtiment standard répliqué que les autres joueurs peuvent voir, utiliser et démanteler.

Installez la même version de Smart! sur le serveur et sur chaque client ; le Mod Manager les maintient synchronisés. Le multijoueur est plus récent que le solo, donc si quelque chose se comporte différemment dans une session par rapport au solo, veuillez le signaler. Voir [Compatibilité et multijoueur](fr-Compatibility-and-Multiplayer).

## Smart! fonctionnera-t-il avec Satisfactory 1.2 ?

Smart! 35.0.0 cible Satisfactory 1.2.4 / CL 502094 ou plus récent avec SML 3.12.x. Les anciennes versions du jeu ne sont pas prises en charge ; mettez à jour le jeu et les mods ensemble.

## Pourquoi Smart! ne se charge-t-il pas sur mon serveur dédié après la mise à jour vers 1.2 ?

Depuis Satisfactory 1.2, chaque mod sauf SML doit se trouver dans `FactoryGame/Mods/GameFeatures/` au lieu de la structure plate `FactoryGame/Mods/` utilisée par la 1.1. Le Satisfactory Mod Manager déplace automatiquement vos mods existants vers le nouveau dossier lorsqu'il les met à jour pour la 1.2, mais si vous déployez sur votre serveur dédié manuellement (en copiant les fichiers vous-même au lieu de laisser le Mod Manager gérer le serveur), ce déplacement ne se fait pas tout seul. Le serveur continue de chercher dans l'ancien emplacement, le mod ne se charge pas, et tout mod compagnon qui en dépend (comme Smart Camera) échoue également.

Correctif : déplacez `Mods/SmartFoundations` dans `Mods/GameFeatures/SmartFoundations` sur le serveur vous-même (créez le dossier `GameFeatures` s'il est manquant), ou laissez le Mod Manager gérer le déploiement du serveur afin que cela se fasse automatiquement à chaque mise à jour.

## Pourquoi mes commandes ne font-elles rien ?

Vérifiez d'abord les bases :

- Vous tenez l'Outil de construction FICSIT.
- Vous avez un hologramme d'objet constructible actif.
- La commande est toujours assignée dans Options > Raccourcis clavier > "Smart! Mod Controls".
- Vous ne tapez pas dans une zone de recherche ou une autre interface.
- L'objet constructible sélectionné est pris en charge par la fonctionnalité Smart que vous essayez d'utiliser.

Smart! affiche également des indications de raccourcis clavier pour l'Outil de construction FICSIT pour de nombreuses actions, et ces indications suivent vos raccourcis actuels.

## Pourquoi la molette de la souris fait-elle tourner au lieu de mettre à l'échelle ?

C'est normal. Smart! laisse la molette de la souris à la rotation native sauf si un mode ou un modificateur Smart est actif.

Modificateurs par défaut de la molette de la souris :

- Maintenez `X` pour ajuster X.
- Maintenez `Z` pour ajuster Y.
- Maintenez `X + Z` pour ajuster Z.
- Maintenez `;` pour l'Espacement.
- Maintenez `I` pour les Paliers.
- Maintenez `Y` pour le Décalage.
- Maintenez `,` pour la Rotation.

Vous pouvez également utiliser le Panneau Smart avec `K` si vous préférez des contrôles visibles.

## Pourquoi `K` ouvre-t-il le Panneau d'amélioration au lieu du Panneau Smart ?

Smart! utilise `K` pour les contrôles de type panneau, mais le panneau dépend de ce que vous tenez.

K ouvre une fenêtre partagée dont les tâches suivent l'objet constructible sélectionné. Un pipeline, un convoyeur ou un fil électrique peut par défaut aller vers Améliorer. Un convoyeur vertical prend également en charge la Mise à l'échelle. Les rails et les Trajectoires de véhicule vont par défaut vers Marche. Utilisez les onglets disponibles ; les tâches indisponibles expliquent ce qui est nécessaire.

Les poteaux électriques et les prises murales ouvrent intentionnellement le Panneau Smart pour que vous puissiez les mettre à l'échelle. Pour améliorer les poteaux électriques ou les prises murales, ouvrez l'Amélioration Smart depuis un fil électrique/ligne électrique ou utilisez les modes de scan du panneau.

## Puis-je maintenir ou décaler une grille Smart ?

Oui. Smart! fonctionne avec la fonction Maintenir et le décalage natifs de Satisfactory. Maintenez l'hologramme parent (par défaut `H`) et décalez-le avec les touches fléchées, et toute la grille Smart se déplace avec le parent — les copies suivent. La lévitation native pendant la sélection fonctionne de la même manière. (Le décalage et la lévitation sont des fonctionnalités natives de l'Outil de construction FICSIT, pas des fonctionnalités Smart! ; Smart! fait simplement suivre la grille au parent sélectionné.)

Smart! a également un paramètre **Auto-Maintien** qui verrouille automatiquement l'hologramme après que vous avez modifié la grille, afin qu'une grande prévisualisation ne dérive pas. Vous pouvez libérer ce verrouillage avec la touche Maintenir native.

## Quel est le problème du décalage infini ?

**Corrigé dans la v33.2.0.** Les anciennes versions de Smart! avaient un conflit avec Infinite Nudge : maintenir un modificateur Smart! (X/Z) pour mettre à l'échelle une grille pouvait aussi faire tourner l'hologramme en même temps, car le verrouillage temporaire propre à Smart! sur le bâtiment était lu par Infinite Nudge comme "prêt à tourner avec la molette". Depuis la v33.2.0, Smart! ne revendique la molette de défilement que pour les moments où il gère réellement le bâtiment (un modificateur maintenu, ou Auto-Maintien maintenant une grille mise à l'échelle verrouillée) — un bâtiment que vous verrouillez vous-même fonctionne toujours avec Infinite Nudge exactement comme avant.

Si vous êtes sur la v33.2.0 ou ultérieure et voyez toujours un comportement étrange de la molette/rotation avec Infinite Nudge ou un autre mod de l'Outil de construction FICSIT installé, veuillez le signaler — ce serait un nouveau conflit, pas celui décrit ci-dessus.

## Pourquoi la Connexion automatique a-t-elle ignoré les convoyeurs, les pipelines ou l'alimentation ?

La Connexion automatique ne construit que les connexions qu'elle juge valides.

Raisons courantes pour lesquelles elle ignore une connexion :

- La Connexion automatique est désactivée globalement ou pour ce type de connexion.
- La désactivation de session a été déclenchée avec le comportement de double-appui sur `Num 0`.
- Le niveau sélectionné est verrouillé, indisponible, ou n'est pas celui que vous attendiez.
- Le connecteur est trop éloigné.
- L'angle est invalide pour le placement natif de convoyeur, de pipeline ou de fil électrique.
- Un poteau électrique n'a plus d'emplacements de connexion libres.
- L'objet constructible a une disposition de connecteurs que Smart! ne comprend pas encore en toute sécurité.

Essayez une petite disposition de test avec les mêmes pièces. Si la petite disposition fonctionne, le problème est généralement lié à la distance, à l'angle, à la direction du connecteur ou à la capacité du poteau.

## Pourquoi l'Extension ne démarre-t-elle pas ?

L'Extension a besoin d'une source valide et d'un objet constructible sélectionné correspondant.

Vérifiez :

- L'Extension est activée.
- Vous avez sélectionné le même type de bâtiment que celui visé.
- La source est un bâtiment de production ou une cible d'Extension prise en charge.
- La disposition de la source a de la place dans la direction d'extension.
- Les convoyeurs, pipelines ou pièces d'alimentation connectés forment une disposition que Smart! peut cloner en toute sécurité.
- Vous n'avez pas temporairement désactivé la Connexion automatique et l'Extension avec un double-appui sur `Num 0`.

Certaines pièces ont été prises en charge plus tard que l'Extension elle-même. Par exemple, les poteaux électriques, les trous de sol, les trous de mur, les valves et les pompes ont été améliorés après la première version de l'Extension.

## Puis-je mettre à l'échelle l'Extension ?

Oui. L'Extension mise à l'échelle a été introduite le 23 février 2026.

Activez Extension sur une source valide, puis utilisez la mise à l'échelle X/Y pour ajouter des copies et des rangées. La mise à l'échelle Z ajoute des couches verticales, et l'espacement Z définit l'intervalle entre les étages. Chaque couche répète le module horizontal ; Smart! ne connecte pas automatiquement les convoyeurs ou les tuyaux entre les étages.

## Smart! peut-il construire des trajets de convoyeurs ou de tuyaux qui tournent aux coins ou montent les pentes ?

Oui. Smart Marche pose un trajet connecté de convoyeur ou de tuyau qui tourne aux coins, monte les pentes et se dirige vers une destination, au lieu d'une grille droite et uniforme.

Maintenez un pylône de convoyeur empilable (pour les convoyeurs) ou un support de pipeline empilable (pour les tuyaux), appuyez sur `K` pour ouvrir le panneau Smart, puis choisissez l'onglet **Marche**. Dirigez le segment principal vers l'avant pièce par pièce à l'aide des contrôles de mise à l'échelle existants, puis utilisez l'outil de construction FICSIT pour construire tout le trajet d'un coup, au coût normal.

Cela fonctionne en solo et en tant que client sur un serveur dédié. Voir [Smart Marche](fr-Smart-Walking).

## Pourquoi les Foreuses ou certains éléments de construction spéciaux ne sont-ils pas pris en charge ?

Smart! se concentre sur les éléments qui peuvent être multipliés en toute sécurité sans changer les règles du jeu.

Les extracteurs de ressources tels que les Foreuses sont limités car leur placement dépend de nœuds de ressources fixes dans le monde.

Les Pompes à eau prennent en charge la mise à l'échelle horizontale, l'Extension et la Restauration, avec une validation de la profondeur de l'eau et du terrain pour chaque élément enfant. La mise à l'échelle verticale reste désactivée. Les Foreuses peuvent être améliorées sur leurs nœuds de ressources natifs en utilisant Smart Améliorer. Certains autres éléments de construction spéciaux sont limités lorsque leur placement dépend de points d'accrochage, de l'état du monde ou de comportements de base qui ne sont pas sûrs à cloner comme les bâtiments d'usine normaux.

## Smart Améliorer est-il sûr ?

Smart Améliorer est conçu pour les améliorations par lots, mais les grands réseaux de convoyeurs sont complexes.

Pour les convoyeurs et les convoyeurs verticaux, les versions actuelles reconstruisent les trajets de convoyeurs connectés plus soigneusement que les premières versions de Smart Améliorer. Néanmoins, faites une sauvegarde avant les très grandes améliorations et laissez au jeu un moment après la fin de l'amélioration.

Le panneau de triage était un outil temporaire dans une version antérieure pour réparer les sauvegardes corrompues. Il n'est plus disponible. Les anciennes versions de Smart! qui l'incluaient sont incompatibles avec Satisfactory 1.2.

Si vous rencontrez un plantage ou un problème de convoyeur bloqué, indiquez le mode d'amélioration utilisé, la taille approximative du réseau, la version de Smart! et si le problème persiste après une sauvegarde/rechargement.

## Qu'est-ce que Smart Démanteler ?

Smart Démanteler regroupe les bâtiments placés ensemble par Smart! afin que vous puissiez démonter le groupe d'un coup, comme vous le feriez pour un Plan placé.

Utilisez le mode Démanteler de Plan du jeu pour sélectionner et supprimer le groupe.

## Smart Camera fait-il partie de Smart! ?

Smart Camera est un mod compagnon.

Il offre une caméra de construction en incrustation pour une construction de précision. Smart Camera 2.0.0 ou supérieur prend en charge les vues de l'outil de construction FICSIT autonomes, plusieurs vues de caméra et l'édition de mise en page en direct. Lors de l'utilisation des deux mods ensemble, utilisez Smart! 35.0.0 ou supérieur et Smart Camera 2.0.0 ou supérieur.

Commandes par défaut de Smart Camera :

- `[` change le mode de caméra.
- Maintenez `]` et utilisez la molette de la souris pour zoomer.
- `F8` ouvre l'édition partagée de la mise en page HUD/caméra ; Terminer / Verrouiller enregistre les modifications en attente.

Les modifications de caméra avec « Toutes les sauvegardes » incluent les substitutions enregistrées existantes pour cette caméra ; « Cette sauvegarde » n'affecte que le monde actuel. L'apparence de HUD est toujours globale à votre installation locale. Voir [Smart Camera](fr-Smart-Camera).

## Que dois-je inclure dans un rapport de bug ?

Incluez suffisamment de détails pour que quelqu'un d'autre puisse recréer la configuration :

- Version de Smart!.
- Version de SML et du jeu.
- Solo, hôte, client ou serveur dédié.
- L'élément de construction exact que vous teniez.
- La fonctionnalité concernée : Mise à l'échelle, Connexion automatique, Extension, Smart Améliorer, Restaurer, ou Smart Camera.
- Taille de la grille et espacement si pertinent.
- Captures d'écran ou courte vidéo.
- Rapport de plantage ou journal s'il y en a un.
- Si Décalage infini, Zoop infini ou un autre mod d'outil de construction est installé.

Pour les problèmes d'Extension ou de Connexion automatique, incluez une capture d'écran de la disposition de la source avant la pose.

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
