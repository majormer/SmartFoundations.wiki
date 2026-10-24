[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> Les captures d’écran communes montrent l’interface en anglais.

# Guide du joueur Smart Camera 2.0

> **Brouillon non publié.** Préparé pour la sortie coordonnée de Smart! 35.0.0. Ce candidat n'est pas compatible avec le package Smart! actuel sur SMR. Smart Camera peut fonctionner seul ; la version coordonnée de Smart! est 35.0.0.

Smart Camera vous offre des vues supplémentaires pendant la construction. Il suit un hologramme normal sans Smart!, accepte le cadrage de grille/vue frontale de Smart lorsqu'un Smart! compatible est activé, et permet à d'autres mods de fournir des vues de caméra indépendantes. Il ne modifie pas les autorisations de placement, les coûts en ressources ni les données constructibles de votre monde.

## Commencer à l'utiliser

1. Chargez une partie et sélectionnez un élément constructible ordinaire avec l'outil de construction. La vue intégrée suit cet hologramme ; les convoyeurs verticaux utilisent leur vue de point final.
2. Avec un Smart! compatible installé et activé, Smart fournit sa vue d'aperçu de construction build-preview. Les vues par défaut/Smart équivalentes n'apparaissent pas deux fois.
3. Ouvrez **Mods → Smart! Camera** pour configurer la vue intégrée et les caméras enregistrées. Les noms conviviaux/caméras des autres mods apparaissent automatiquement après leur enregistrement dans le monde chargé ; aucun ID saisi ni profil manuel n'est requis.
4. Désactivez **Vue intégrée de l'outil de construction** si vous souhaitez uniquement les caméras fournies par d'autres mods. Les vues enregistrées ont des contrôles Activé distincts.

### Vue intégrée lorsque l'assistance de Smart! est désactivée

![La vue intégrée de Smart Camera suit un seul hologramme de Grand ventilateur lorsque l'assistance à la construction de Smart! est désactivée.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

La vue intégrée de Smart Camera suit un seul hologramme de Grand ventilateur lorsque l'assistance à la construction de Smart! est désactivée.

Dans cet exemple, Smart! est installé, mais son assistance est désactivée pour la session. L'incrustation est fournie par Smart Camera lui-même, et non par la caméra de grille de Smart!. Sélectionnez à nouveau le bâtiment après avoir désactivé l'assistance.

## Contrôles

| Contrôle par défaut | Action |
|---|---|
| `[` | Faire défiler les angles de la caméra de construction active, y compris Désactivé |
| Maintenir `]` + molette de la souris | Ajuster la distance de la caméra de construction ; faire défiler vers le haut rapproche, vers le bas éloigne |
| `F8` | Entrer en Mode Édition de disposition en direct |
| Glisser la barre de titre d'un viewport | Déplacer ce viewport enregistré |
| Glisser un coin en forme de L | Redimensionner ce viewport enregistré |
| **Terminer / Verrouiller** | Enregistrer les modifications de disposition en attente et revenir à la construction |

Réassignez les trois actions de Caméra dans la section native **Options → Raccourcis clavier → Contrôles Smart! Camera**. Ces contrôles ne nécessitent pas de pavé numérique. En dehors du Mode Édition, le viewport n'intercepte pas les clics de construction ordinaires. Les mods qui fournissent des poses de caméra absolues gèrent leurs propres contrôles de visée ; les touches d'angle/zoom de construction de Camera ne les remplacent pas.

## Angles et convoyeurs verticaux

Les modes de construction sont **Gauche 45, Avant 45, Droite 45, Arrière 45, Vue de dessus, Vue horizontale vers l’avant** et uniquement pour les convoyeurs verticaux **Périscope** ; **Désactivé** masque la vue de construction. Le Périscope regarde vers l'extérieur depuis l'extrémité sélectionnée du convoyeur vertical, ce qui vous aide à vérifier sa direction et son alignement lors du réglage de la hauteur. Il est ignoré lors du défilement d'un aperçu ordinaire non lié à un convoyeur vertical. La distance ajustable de la caméra de construction est de 5 à 50 m.

Une substitution explicite d'angle peut remplacer le cadrage automatique des convoyeurs verticaux. Pour restaurer le comportement automatique sans perdre votre disposition, choisissez **Utiliser le cadrage et la distance du mod** dans le menu d'angle pour toutes les sauvegardes, ou **Utiliser le cadrage et la distance globaux** pour cette sauvegarde. Modifier uniquement la disposition conserve le cadrage et la distance hérités.

## Déplacer et redimensionner les vues

Appuyez sur **F8** lorsqu'une vue est visible. Chaque viewport actif reçoit son titre de mod/caméra et quatre poignées de coin. Glissez-le pour le placer là où il facilite votre construction ; relâchez pour terminer le geste d'aperçu. La position de la caméra dans le monde et le placement natif de l'hologramme sont indépendants du rectangle d'écran de la superposition.

![Barre de titre de la disposition en direct et poignées de redimensionnement](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

L'éditeur utilise la dernière portée sélectionnée **Toutes les sauvegardes / Cette sauvegarde**, initialement Toutes les sauvegardes. Choisissez **Toutes les sauvegardes / Cette sauvegarde** dans l'éditeur, ou choisissez la portée dans les paramètres de Camera avant **Modifier la disposition du viewport après Reprise**. Changer la portée de l'éditeur conserve vos aperçus actuels. Une modification explicite de Toutes les sauvegardes inclut cette sauvegarde et tous les autres profils enregistrés existants pour cette caméra. Déplacer ou redimensionner avec Toutes les sauvegardes sélectionnées met à jour sa position et sa taille dans ces profils. Les autres paramètres, tels que la luminosité ou Activé, conservent leurs propres valeurs. Choisissez Cette sauvegarde pour modifier la disposition uniquement pour ce monde. Appuyez sur **Terminer / Verrouiller** pour enregistrer toutes les modifications en attente, ou **Annuler** / Échap pour les annuler. Lorsque Smart! est installé, les mêmes actions Terminer/Verrouiller et Annuler complètent également son aperçu d'apparence HUD ; les préférences HUD s'appliquent toujours entre les sauvegardes. Appuyer à nouveau sur F8 enregistre et quitte. Les vues inactives restent dans les paramètres, mais nécessitent un sujet actif pour apparaître dans l'éditeur de disposition en direct.

## Paramètres et persistance

Les caméras enregistrées affichent **Activé**, **Actif/Inactif**, X/Y écran, largeur/hauteur, échelle, taux de mise à jour et luminosité. Les vues de construction applicables affichent également l'angle et la distance. Les valeurs s'appliquent en direct et sont enregistrées immédiatement ; aucun rechargement du monde n'est requis.

| Paramètre | Signification et plage |
|---|---|
| Position X / Y | Position d'écran normalisée de 0 à 1 depuis le coin supérieur gauche |
| Largeur / hauteur | Dimensions de la cible de rendu de 64 à 2048 pixels par axe |
| Échelle | Échelle d'affichage de 0,1 à 2 ; la taille d'écran effective est les dimensions × l'échelle |
| Taux de mise à jour | 5 à 60 captures/sec ; 20 est la suggestion par défaut |
| Luminosité | De -3 à +3 EV ; les valeurs positives éclaircissent l'image. Réduisez-la si l'image paraît délavée. |
| Distance de vue de construction | 500 à 5000 cm (5 à 50 m), lorsque le consommateur utilise les angles de construction |

Commencez avec les suggestions du mod qui fournit la caméra, puis ajustez uniquement ce dont vous avez besoin. Des résolutions plus élevées, des taux de mise à jour plus rapides et plus de vues actives peuvent augmenter le coût de rendu.

**Toutes les sauvegardes** applique le champ modifié globalement et aux substitutions enregistrées existantes de cette caméra. Par exemple, désactiver une caméra sous Toutes les sauvegardes la désactive également dans le monde actuel, même si vous avez précédemment enregistré une disposition là-bas. Changer la luminosité n'écrase pas les positions de fenêtre enregistrées, et changer la position ne réactive pas une caméra désactivée. **Cette sauvegarde** modifie uniquement le profil de la sauvegarde native chargée ; les autres sauvegardes et les valeurs globales ne sont pas touchées. Les modifications ultérieures utilisent la portée que vous choisissez explicitement. Les préférences sont locales à votre installation/joueur ; ce ne sont pas des paramètres répliqués pour tout le monde sur le serveur. Un nom de sauvegarde n'est pas la clé d'identité, donc ne renommez pas les fichiers pour gérer les profils de Camera.

**Utiliser les suggestions du mod** sous Toutes les sauvegardes réinitialise le profil complet de cette caméra dans toutes les sauvegardes, y compris ses substitutions enregistrées. **Utiliser les paramètres globaux** sous Cette sauvegarde supprime uniquement la substitution de cette sauvegarde. Les autres caméras ne sont pas modifiées. L'option d'héritage cadrage/distance réinitialise uniquement ces deux contrôles et conserve la disposition. Les profils numériques hérités conservent leurs paramètres explicites jusqu'à ce qu'ils soient ajustés ou réinitialisés.

## Plusieurs mods

Chaque mod peut enregistrer plusieurs caméras avec des identifiants de chaîne stables et nommés. Les noms conviviaux des mods et des caméras sont visibles même lorsque la vue est inactive. Un sujet manquant, une vue désactivée ou un menu natif ouvert peuvent rendre la vue inactive sans supprimer son entrée de paramètres.

La **Caméra d'ascenseur orbital** de référence incluse utilise `SpaceElevatorCamera:player-look`. Son origine reste au-dessus de l'Ascenseur orbital natif ; tourner le joueur fait pivoter la vue sur 360°, et regarder vers le haut/bas modifie l'inclinaison. Le déplacement du joueur ne la translate pas. L'absence d'ascenseur signifie qu'aucune vue de référence n'est rendue. Il s'agit d'un consommateur d'exemple distinct, et non d'un comportement de caméra intégré ou d'une dépendance à Smart!.

![L'éditeur de disposition affiche deux vues indépendantes : l'aperçu de construction de Smart! et Space Elevator Camera. Leurs barres de titre et poignées d'angle identifient les vues en cours de modification.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

L'éditeur de disposition affiche deux vues indépendantes : l'aperçu de construction de Smart! et Space Elevator Camera. Leurs barres de titre et poignées d'angle identifient les vues en cours de modification.

La petite vue de construction garde les deux aperçus de ventilateurs dans le cadre, tandis que la vue indépendante de l'Ascenseur orbital montre une autre partie du monde. Déplacez et redimensionnez chaque fenêtre séparément en mode édition ; **Terminer / Verrouiller** enregistre la disposition choisie.

## Menus, multijoueur et dépannage

Les menus natifs de pause/interaction masquent les images et suspendent les captures. La reprise restaure les vues éligibles. Le Mode Édition est l'exception délibérée afin que vous puissiez ajuster les rectangles en direct.

Le rendu s'effectue sur chaque client local, y compris les clients autonomes et multijoueurs ; un serveur dédié ne rend pas ces vues. Utilisez les packages publiés correspondants requis par le gestionnaire de mods. Les sauvegardes ordinaires restent utilisables sans Camera ou Smart!.

Si aucune vue n'apparaît, vérifiez la liste d'enregistrement du monde chargé, l'état Activé, le commutateur intégré, le sujet actif et l'angle (Désactivé masque une vue de bâtiment). Si l'encadrement du convoyeur vertical diffère des attentes, restaurez l'héritage de l'encadrement/de la distance. Si la caméra d'un consommateur disparaît, ce mod n'a peut-être plus de sujet valide. Les problèmes de démarrage noir spécifiques au matériel et les rapports anciens sur le dernier bâtiment construit restent suivis séparément ; ce guide ne promet pas que tous les problèmes graphiques/réseau signalés sont résolus.

Développeurs : consultez le [guide de l'API consommateur](fr-Smart-Camera-Integration) et le [plugin de référence complet](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera).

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
