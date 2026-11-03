[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# Référence des paramètres

Cette page explique à quoi servent les paramètres de Smart!. Les noms peuvent varier légèrement entre les versions.

Trouvez-les depuis le **Menu principal → Mods → Smart!**. Les modifications apportées ici **persistent entre les sauvegardes et entre les sessions**. (Les raccourcis clavier sont séparés — voir [Contrôles](fr-Controls).)

## Connexion automatique des convoyeurs

Utilisez ces paramètres pour contrôler les aperçus de convoyeurs.

- Activez ou désactivez la Connexion automatique des convoyeurs.
- Incluez la logistique de type répartiteur telle que les Répartiteurs et les Groupeurs.
- Choisissez le niveau principal de convoyeur.
- Choisissez le niveau de convoyeur pour les connexions aux machines.
- Choisissez le style de routage : par défaut, courbe ou droit.
- Choisissez la gestion de la hauteur de connexion aux machines : **Convoyeurs uniquement**, **Convoyeur vertical au distributeur**, ou **Convoyeur vertical au Bâtiment**. Convoyeurs uniquement est la valeur par défaut.
- Activez le comportement de support de convoyeur empilable.

## Connexion automatique des pipelines

Utilisez ces paramètres pour contrôler les aperçus de pipelines.

- Activez ou désactivez la Connexion automatique des pipelines.
- Choisissez le niveau principal de pipeline.
- Choisissez le niveau de pipeline pour les connexions aux machines.
- Choisissez le style de routage : auto, auto 2D, droit, courbe, nouille, ou horizontal-vers-vertical.
- Choisissez le style d'indicateur de pipeline lorsqu'il est disponible.

Les préférences de connexion sont en direct : les changements de niveau, de style et de routage actualisent l'aperçu immédiatement. L'option Appliquer du placement contrôle la géométrie de la grille séparément.

## Connexion automatique des Hypertubes

Un interrupteur séparé pour les aperçus d'Hypertubes, indépendant de la Connexion automatique des pipelines.

- **Connexion automatique des Hypertubes** — activez ou désactivez la connexion automatique des Hypertubes. **Activé par défaut.** (Ajouté dans la 33.1.0.)
- Choisissez le mode de routage des Hypertubes.

## Auto-connexion de l'alimentation

Utilisez ces paramètres pour contrôler les aperçus de câbles électriques.

- Activez ou désactivez la Connexion automatique de l'alimentation.
- Choisissez le mode de connexion.
- Définissez la portée de connexion.
- Réservez les connexions aux poteaux afin que Smart! ne remplisse pas tous les emplacements.
- **Chaîner l'alimentation lors de la mise à l'échelle** — lorsque les Connecteurs d’alimentation améliorés sont débloqués, la mise à l'échelle d'une usine ou d'un générateur le long de l'axe X de Smart câble chaque copie directement à la suivante au lieu de tirer un poteau vers chacune, correspondant à la disposition courante en collecteur sans une passe d'Extension séparée. Le Panneau Smart peut le remplacer pour la construction actuelle, et l'HUD rapporte le choix effectif. Il respecte la capacité disponible de chaque connecteur. **Activé par défaut.** (Ajouté dans la 34.2.0.)

## Connexion automatique des Plans

Un interrupteur distinct pour les jonctions entre les copies mises à l'échelle de vos **propres** plans — indépendant de la connexion automatique des convoyeurs et des tuyaux ci-dessus, afin que les copies de plans puissent rester connectées même lorsque la connexion automatique standard est désactivée.

- **Connexion automatique des jonctions de plans** — active ou désactive la connexion automatique des convoyeurs, tuyaux, Hypertubes, rails, chemins de véhicules dirigés et connexions électriques éligibles entre les copies de plans mises à l'échelle. **Activé par défaut.** (Ajouté dans la 34.2.0.)

Les connexions électriques aux jonctions nécessitent également la **Connexion automatique de l'alimentation**. Chaque câble utilise une prise de poteau électrique correspondante avec une capacité disponible ; les fils internes et les deux faces d'une prise murale sont comptés séparément.

## Limite de sécurité du placement des plans

La **Limite de sécurité du placement des plans** sous Comportement de construction est activée par défaut. Pour un client multijoueur distant, elle bloque une grille de plan estimée à plus de 2 000 bâtiments, en comptant l'original et toutes les copies. Vous pouvez désactiver ce paramètre en direct pour tenter un placement plus grand, avec un risque accru de gel, de déconnexion et d'échec. Les vérifications normales de matériaux, de placement et de charge utile de construction s'appliquent toujours. Construisez en sections plus petites si un placement est refusé. Aucun rechargement du monde n'est requis.

## Espacement par défaut des plans

Dans **Comportement des bâtiments**, **Espacement X/Y/Z par défaut des plans (m)** définit l'écart initial pour chaque axe d'une nouvelle session de construction de plan. La valeur par défaut est de **1 m** et accepte **0-100 m**. Zéro permet un pavage sans joint ; des écarts très courts peuvent ne laisser aucune place pour les jonctions de convoyeurs ou de tuyaux.

Les remplacements d'espacement du panneau s'appliquent à la session de plan actuelle, y compris aux placements répétés. La sélection d'un plan différent ou le rangement de l'outil démarre une nouvelle session avec vos valeurs par défaut. Les queues de convoyeurs verticaux non résolues éligibles peuvent aligner les copies empilées en utilisant un seul espacement Z partagé et des pentes de convoyeurs valides natives. Sans ces queues, l'espacement Z par défaut reste utilisé. Voir [Plans](fr-Blueprints). Les paramètres sont lus en temps réel ; aucun rechargement du monde n'est nécessaire.

## Comportement de la connexion automatique

- **Portée logistique à proximité** — distance à laquelle les répartiteurs, groupeurs, jonctions de tuyaux et trous de sol pour tuyaux atteignent les ports des usines lors de la connexion automatique. Réduisez-la pour empêcher la connexion automatique d'atteindre les groupes d'usines voisins. **25 m par défaut** (le comportement fixe précédent). (Ajouté dans la 34.2.0.)

## Extension

- Active ou désactive l'Extension.
- Active ou désactive la copie de l'alimentation lors de l'Extension, lorsque pris en charge.
- Chaîne d'alimentation de bâtiment à bâtiment le long de la voie (une fois les Connecteurs d’alimentation améliorés débloqués).
- Chaîne d'alimentation sur les sources sans poteau lors du démarrage d'un nouveau collecteur.

## Mise à l'échelle

- Le maintien automatique lors d'un changement de grille verrouille l'hologramme après modification de la grille, afin qu'une grande prévisualisation ne bouge pas accidentellement. **Activé par défaut** (depuis la 32.1.2) — désactivez-le ici si vous préférez que l'hologramme reste libre de se repositionner, et la touche de maintien native libère tout verrouillage individuel.
- **Contrôles relatifs au joueur** — fait suivre au bâtiment la direction dans laquelle vous regardez au lieu des axes de boussole fixes : la molette de la souris agrandit la construction vers l'endroit où vous faites face, et le pavé numérique devient une boussole (loin/proche, droite/gauche, haut/bas). S'applique à la mise à l'échelle, à l'espacement, aux paliers, au décalage et à la rotation. **Désactivé par défaut** — vos contrôles classiques restent inchangés jusqu'à ce que vous l'activiez, et le panneau Smart reste toujours sur les axes X/Y/Z fixes. Voir [Contrôles](fr-Controls) pour le détail complet. (Ajouté dans la 34.1.0.)
- **Appui pour basculer les modes de transformation** — appuyez sur une touche de transformation (Espacement, Paliers, Décalage, Rotation ou Recette sur une usine) pour activer ce mode ; appuyez à nouveau pour le désactiver ; appuyez sur une autre touche pour changer de mode. Conçu pour les manettes, le Steam Deck et les configurations d'accessibilité — les menus radiaux/tactiles Steam Input envoient des appuis rapides et ne peuvent pas maintenir une touche. Ranger l'outil, changer de bâtiment ou ouvrir un panneau libère toujours le mode. **Désactivé par défaut** — le comportement classique de maintien est inchangé jusqu'à ce que vous l'activiez, et le désactiver le restaure instantanément. Voir [Manette & Steam Deck](fr-Controller-and-Steam-Deck) pour les configurations de menus radiaux. (Ajouté dans la 34.2.0.)

## Incréments de défilement

Situé sous **Comportement des bâtiments** dans les paramètres du mod. De combien chaque cran de la molette de la souris modifie une transformation de grille. Ces quatre incréments sont partagés par la mise à l'échelle de la grille, l'Extension, la Restauration et la Marche Smart, donc les ajuster ici change la sensation partout où vous défilez pour construire. (Ajouté dans la 33.5.3.)

- **Incrément d'espacement** (m) — mètres d'espacement ajoutés par cran de défilement (également l'espacement de l'Extension et l'avance d'un segment de Marche).
- **Incrément de paliers** (m) — mètres de palier par cran (également la montée d'un segment de Marche).
- **Incrément de décalage** (m) — mètres de décalage par cran (également le décalage d'un segment de Marche).
- **Incrément de rotation** (deg) — degrés de rotation par cran (également le virage d'un segment de Marche).

Les valeurs par défaut sont 0,5 m et 5°. Les incréments de distance acceptent 0,1–8 m ; la rotation accepte 0,5–90°.

## Panneau Smart

- **Appliquer le placement immédiatement** contrôle la géométrie de la grille/des transformations. Désactivé, Appliquer met à jour la prévisualisation ; la fermeture annule les modifications de placement non appliquées.
- **Appliquer les modifications de segment immédiatement** est le contrôle de géométrie de Marche correspondant.
- Les préférences de connexion, les recettes et les contrôles de bâtiment natifs applicables restent actifs et sont étiquetés séparément.
- Un panneau déplacé manuellement mémorise sa position entre les sauvegardes ; utilisez la réinitialisation de position pour la restaurer.

## Amélioration Smart

- **Préserver les groupes de démantèlement** est activé par défaut. Les remplacements pris en charge conservent leur groupe d'origine ; le désactiver ignore le transfert de Smart sans supprimer l'appartenance native.

## HUD

- Afficher ou masquer le HUD.
- Modifier l'échelle du HUD.
- Modifier la position du HUD.
- Choisir l'un des six thèmes de HUD.
- Entrez dans **Modifier la disposition du HUD après Reprise**, puis déplacez/redimensionnez, prévisualisez, enregistrez ou annulez.
- **Réinitialiser l'apparence du HUD** restaure les valeurs par défaut. L'apparence du HUD et les positions des panneaux s'appliquent à toutes les sauvegardes localement ; la portée de la caméra ne les modifie pas.

## Portées de Smart Camera 2.0

Dans **Mods → Smart! Camera**, les vues apparaissent automatiquement sous le nom du mod et de la caméra qui les fournissent, y compris les vues inactives. La vue intégrée de l'outil de construction dispose d'un contrôle d'activation indépendant. La position par vue est normalisée entre 0 et 1, la résolution est de 64 à 2048 pixels par axe, l'échelle est de 0,1 à 2, le taux de capture est de 5 à 60 images/s et la luminosité est de −3 à +3 EV. Les distances applicables pour les caméras de bâtiment sont de 5 à 50 m. Les paramètres de la caméra s'appliquent immédiatement ; les vues masquées par les menus sont mises à jour lorsque vous reprenez le jeu. **Toutes les sauvegardes** ne modifie que le champ édité dans les profils globaux et les profils sauvegardés existants pour cette caméra, y compris le monde actuel. **Cette sauvegarde** ne modifie que le profil de sauvegarde standard actuel. Les champs non concernés et les autres caméras restent intacts.

**Utiliser les suggestions du mod** dans Toutes les sauvegardes réinitialise cette caméra pour toutes les sauvegardes. **Utiliser les paramètres globaux** dans Cette sauvegarde ne supprime que la surcharge actuelle. La réinitialisation du cadrage/de la distance ne modifie que ces deux champs. Les modifications de disposition sont prévisualisées jusqu'au bouton partagé **Terminer / Verrouiller** ; Annuler ignore les modifications de disposition/HUD en attente. Voir [Smart Camera](fr-Smart-Camera).

## Flèches

- Afficher ou masquer les flèches de direction.
- Activer l'animation d'orbite.
- Afficher ou masquer les étiquettes X/Y/Z.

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
