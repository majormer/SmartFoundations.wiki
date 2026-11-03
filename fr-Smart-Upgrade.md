[English](Smart-Upgrade) · [Deutsch](de-Smart-Upgrade) · [Español](es-Smart-Upgrade) · [Français](fr-Smart-Upgrade) · [Italiano](it-Smart-Upgrade) · [日本語](ja-Smart-Upgrade) · [한국어](ko-Smart-Upgrade) · [Polski](pl-Smart-Upgrade) · [Português (Brasil)](pt-BR-Smart-Upgrade) · [Русский](ru-Smart-Upgrade) · [Türkçe](tr-Smart-Upgrade) · [简体中文](zh-Hans-Smart-Upgrade) · [繁體中文](zh-Hant-Smart-Upgrade) · [Български](bg-Smart-Upgrade) · [Magyar](hu-Smart-Upgrade) · [Norsk](no-Smart-Upgrade) · [Українська](uk-Smart-Upgrade) · [Tiếng Việt](vi-Smart-Upgrade) · [العربية](ar-Smart-Upgrade) · [فارسی](fa-Smart-Upgrade) · [ไทย](th-Smart-Upgrade)

> Les captures d’écran communes montrent l’interface en anglais.

# Amélioration Smart

L'Amélioration Smart aide à remplacer les infrastructures plus anciennes après avoir débloqué de meilleurs niveaux.

Utilisez-le lorsque vous souhaitez améliorer de nombreux convoyeurs, convoyeurs verticaux, pipelines ou poteaux électriques sans les remplacer un par un manuellement.

## Ce qui peut être amélioré

| Type | Pris en charge |
|------|-----------|
| Convoyeurs | Oui, Mk1-Mk6 |
| Convoyeurs verticaux | Oui, Mk1-Mk6 |
| Pipelines | Oui, Mk1-Mk2 |
| Poteaux électriques | Oui, Mk1-Mk3 |
| Prises murales | Oui, Mk1-Mk3 |
| Foreuses | Amélioration uniquement ; conservez le nœud de ressource natif |
| Pylônes électriques | Contexte de scan/traversée uniquement |

## Flux de base

1. Ouvrez **K → Améliorer** avec un bâtiment pris en charge sélectionné. Les convoyeurs, pipelines et lignes électriques/fils peuvent ouvrir cette tâche directement.
2. Choisissez un mode de scan.
3. Scannez les objets à proximité ou un réseau connecté.
4. Choisissez la famille et le niveau cible — et, lors d'un scan de réseau, éventuellement un seul niveau source pour n'améliorer que ce niveau.
5. Vérifiez le coût en matériaux.
6. Exécutez l'amélioration.

Les poteaux électriques et les prises murales ouvrent toujours le Panneau Smart normal lorsqu'ils sont sélectionnés afin de pouvoir être mis à l'échelle. Pour les améliorer, ouvrez l'Amélioration Smart depuis une ligne électrique/fil ou utilisez les modes de scan.

## Modes de scan

L'Amélioration Smart peut scanner :

- Un rayon autour de vous.
- La carte entière en utilisant le rayon `0`.
- Un réseau connecté à partir d'un élément constructible ancre.

La traversée de réseau est utile lorsque vous souhaitez améliorer une ligne de convoyeurs, une ligne de pipelines ou un réseau électrique sans toucher aux objets non liés à proximité. Pour **Réseau**, appuyez sur **Sélectionner la cible**, puis cliquez sur l'élément constructible souhaité dans le monde en dehors du Panneau. Le Panneau lui-même ne transmet pas les clics. Un clic sur la cible termine la sélection ; Échap l'annule. Un clic invalide conserve la cible précédente. La sélection d'une nouvelle cible efface le scan et le devis précédents, donc rescannez avant d'améliorer. Le niveau sélectionné ne choisit pas le réseau cible. La traversée suit les pipelines à travers les jonctions en croix et en T et s'actualise après une amélioration.

## Ciblage de niveau à niveau

Un scan de réseau liste les niveaux trouvés dans le tronçon connecté et vous permet de choisir lesquels améliorer :

- Cliquez sur un niveau spécifique — par exemple **Mk.2** — pour améliorer **uniquement** ce niveau vers votre cible. Passez vos convoyeurs Mk.2 en Mk.3 et laissez les Mk.4 intacts.
- Choisissez **Tous les niveaux** pour amener chaque niveau de convoyeur, convoyeur vertical ou pipeline différent au niveau cible sélectionné. Cela peut améliorer certains niveaux et en dégrader d'autres dans le même tronçon.

Cela correspond au contrôle de niveau déjà disponible dans le scan par rayon.

## Dégradation de la logistique

Choisissez un niveau cible inférieur débloqué pour dégrader les convoyeurs, les convoyeurs verticaux ou les pipelines. Une ligne de niveau source spécifique ne modifie que ce niveau ; **Tous les niveaux** modifie chaque niveau logistique différent dans le réseau sélectionné.

Les poteaux électriques et les prises murales restent en amélioration uniquement, y compris dans une sélection Tous les niveaux. Les dégradations utilisent la même comptabilité de coût de remplacement et de remboursement ci-dessous.

## Coûts et remboursements

L'Amélioration Smart calcule le coût du nouvel objet et soustrait le remboursement de l'ancien objet. Elle utilise votre inventaire et le stockage central selon vos préférences habituelles.

S'il y a un débordement dû aux remboursements, Smart! peut faire apparaître une caisse de démantèlement près de vous.

## Conserver les groupes de démantèlement

**Préserver les groupes de démantèlement** est activé par défaut. Les remplacements pris en charge conservent leur groupe Smart d'origine, y compris les groupes ne contenant qu'un seul bâtiment. La propriété native du Modeleur de plan est conservée à l'intérieur d'un Modeleur de plan. Désactiver cette option ignore le transfert d'appartenance au groupe Smart ; cela ne supprime pas l'appartenance déjà préservée par le remplacement natif.

Les Foreuses et les familles d'alimentation/capacité ne peuvent qu'être améliorées. Les rétrogradations logistiques restent disponibles pour les convoyeurs, les convoyeurs verticaux et les pipelines. Un remplacement rejeté ou des ressources insuffisantes laissent l'original en place.

## Avertissement sur les convoyeurs

Smart! coordonne le remplacement des convoyeurs et des convoyeurs verticaux avec la propriété native des convoyeurs et le transfert d'objets. La cargaison existante appartient à l'opération de remplacement ; elle ne doit pas être dupliquée ni jetée. Une pré-vérification échouée laisse l'original intact. Une fois la construction commencée, une opération incomplète ou annulée n'est pas une promesse de retour arrière complet. Si Smart! signale une opération inachevée, inspectez le résultat et conservez le journal du jeu avant de réessayer. Une sauvegarde/rechargement n'est pas une réparation garantie.

## Exemples en jeu

![Un résultat Rayon sélectionné montre le palier cible et les coûts et remboursements de matériaux avant Améliorer.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-materials.png)

Un résultat Rayon sélectionné montre le palier cible et les coûts et remboursements de matériaux avant Améliorer.

![L'Amélioration Réseau a un convoyeur existant sélectionné et des résultats de scan remplis. Le scan ne consomme pas de matériaux.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-network.png)

L'Amélioration Réseau a un convoyeur existant sélectionné et des résultats de scan remplis. Le scan ne consomme pas de matériaux.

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
