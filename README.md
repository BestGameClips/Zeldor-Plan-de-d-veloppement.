# ZELDOR — Plan de développement

![Identité Zeldor](assets/branding/zeldor.svg)

![Minecraft Java](https://img.shields.io/badge/Minecraft_Java-26.3-347B48)
![Statut](https://img.shields.io/badge/Statut-Conception-D5AF60)

> **Un monde. Mille histoires.** — Survie, aventure, artisanat et exploration.

Zeldor est un projet de serveur Minecraft Java 26.3 enrichi par des plugins, des Data Packs et un Resource Pack personnalisé, sans mod client obligatoire. Ce dépôt centralise les idées, les maquettes et la feuille de route. Les fonctionnalités décrites sont des objectifs, pas des fonctionnalités déjà livrées.

## Vision

Préserver la liberté de la survie Vanilla, enrichir les activités et ouvrir rapidement avec un socle stable. Les extensions successives doivent donner des raisons de revenir, sans reset systématique du monde principal.

## Roadmap

| Version | Priorité | Objectif |
|---|---|---|
| 0.1 | P0 | Core, profils, données, permissions, sauvegardes |
| 0.2 | P0 | Resource Pack, interfaces, moteur de menus et notifications |
| 0.3 | P0/P1 | Claims, économie, métiers, ressources et recettes |
| 0.4 | P1 | Alpha privée, premiers donjons et boss |
| 0.9 | P0/P1 | Bêta, équilibrage, sécurité et performances |
| **1.0** | **P0/P1** | **Les Origines — ouverture officielle** |
| 1.1 | P2 | L'Âge des artisans : forge, cuisine, spécialisations |
| 1.2 | P2 | Les Terres oubliées : archéologie, reliques, expéditions |
| 1.3 | P3 | Un monde vivant : corruption, titans, chroniques |
| 1.4 | P3 | Colonies, habitants, commerce et contrats |
| 1.5 | P3 | Machines, ateliers et production |
| 2.0 | P4 | Horizons perdus : nouvelles destinations et constellations |

P0 : bloquant ; P1 : cible d'ouverture ; P2 : amélioration ; P3 : extension ; P4 : expérimentation.

## Contenu cible de la 1.0

- Survie permanente, claims, homes, TPA, warps, économie et hôtel des ventes.
- Six métiers : mineur, bûcheron, fermier, pêcheur, chasseur, explorateur ; progression sur 100 niveaux.
- 40 à 60 objets, 8 cultures, 25 poissons, 10 structures, 10 reliques.
- Deux donjons, trois boss, 30 quêtes, 80 succès et cinq événements.
- Codex, collections, profils, statistiques, classements et tutoriel.
- Monde de ressources renouvelable, instances de donjons et cartes événementielles.

Ces volumes sont indicatifs : la stabilité prime sur la quantité.

## Interfaces et direction artistique

Palette émeraude, or et bois ; style médiéval fantastique. Menus d'inventaire personnalisés, BossBar, ActionBar, TAB, scoreboard contextuel, titres, sons, particules, notifications de succès et dialogues. Prévoir des options individuelles de réduction des animations et des sons.

![Maquette du menu principal](assets/interfaces/menu.svg)

## Domaines de Zeldor — Protection immersive

![Maquette du système de domaines](assets/interfaces/claim.svg)

Le joueur protège son terrain avec une **Balise de domaine**, un objet original de Zeldor. La commande /claim reste disponible comme alternative accessible ; le parcours principal passe par un objet, une prévisualisation et un menu.

| Fonction | Version |
|---|---|
| Sélection de parcelles par blocs/chunks, contours temporaires et confirmation | 1.0 |
| Nom du domaine, membres, rôles, invitations et transfert confirmé | 1.0 |
| Permissions distinctes : construire, ouvrir, utiliser, récolter, accéder aux animaux | 1.0 |
| Protection contre explosions, fluides, pistons, feu et interactions aux frontières | 1.0 |
| Quotas, extensions, suppression confirmée et journal administratif | 1.0 |
| Sous-zones, formes composées et profils de permissions | 1.1 |
| Visiteurs, portail de domaine, vitrines et répertoire public facultatif | 1.2 |
| Fusion de domaines, quartiers et colonies | 1.4 |

Les formes composées doivent rester contiguës, sans chevauchement ni contournement de quotas. Prévoir un index spatial, des contrôles côté serveur et des tests de frontières. Aucun entretien obligatoire susceptible de supprimer automatiquement une construction à l'ouverture.

### Parcours joueur
1. Obtenir une balise via le tutoriel.
2. Sélectionner la parcelle et visualiser ses limites.
3. Vérifier la surface, le coût et les conflits.
4. Confirmer puis inviter ses amis et régler leurs droits.
5. Agrandir progressivement son domaine.

### Inspirations et différenciation
Les présentations publiques d'[Esylda](https://www.planetminecraft.com/server/esylda/) évoquent les maîtrises persistantes, les terrains aux formes personnalisées, les échanges sécurisés et les quêtes suivies dans le HUD. Sa [présentation française](https://serveurly.com/servers/minecraft/esylda) met en avant une protection sans commandes obligatoires. Le [wiki officiel](https://esylda.com/wiki) n'a pas pu être consulté directement : ses détails et textures ne sont donc pas vérifiés. Zeldor reprend uniquement des principes généraux, sans copier leurs textes, logos, textures ni interfaces.

## Autres améliorations proposées

| Système | Version cible |
|---|---|
| Échanges sécurisés objets/monnaie, double validation, annulation et journal | 1.0 |
| Pierre tombale privée, récupération et expiration configurables | 1.0 |
| Suivi de quête contextuel et désactivable | 1.0 |
| Maîtrises persistantes liées aux activités, sans bonus excessifs | 1.1 |
| Difficulté facultative en expédition, récompenses équilibrées | 1.2 |
| Familiers évolutifs et cosmétiques | 2.0 |

## Journal interactif /update

![Maquette du journal interactif](assets/interfaces/update.svg)

Accessible via la commande, le menu principal et l'Archiviste du spawn.

| Page | Contenu |
|---|---|
| Accueil | Version, thème, présentation et illustration |
| Nouveautés | Ajouts, équilibrages et corrections |
| Découverte | Guides, objets, recettes et lieux |
| Événements | Activités disponibles et dates |
| Roadmap | Prochaines étapes publiques |
| Récompenses | Cadeau facultatif, réclamable une seule fois |
| Archives | Historique des versions |

Navigation cliquable, retour à l'accueil, dialogue du PNJ, animation sonore et visuelle, notification de nouveauté non lue. Prévoir les commandes admin de publication et de prévisualisation, ainsi qu'un registre persistant des lectures et récompenses. Les animations doivent rester compatibles avec le client Vanilla ; une GUI d'inventaire peut compléter le livre natif.

## Architecture envisagée

| Module | Responsabilité |
|---|---|
| ZeldorCore | API, profils, stockage, registres, configuration |
| ZeldorInterface | Menus, HUD, sons et notifications |
| ZeldorUpdates | Journal, archives, PNJ et annonces |
| ZeldorSurvival | Protection, téléportations et économie |
| ZeldorProfessions | Métiers, compétences, recettes |
| ZeldorAdventure | Donjons, boss, quêtes, reliques |
| ZeldorWorld | Événements et régions |
| ZeldorSociety | Colonies et échanges |
| ZeldorIndustry | Machines et production |

Modules logiques, pas nécessairement des JAR séparés. Paper et MariaDB sont envisagés ; compatibilité 26.3 et versions des dépendances à vérifier avant implémentation.

- Plugins : logique, persistance, permissions et orchestration.
- Data Packs : structures, génération, recettes et loot tables.
- Resource Pack : modèles, textures, sons, polices et icônes.
- Identifiants stables, migrations versionnées, feature flags et environnement de test séparé.

## Checklist avant ouverture

- [ ] Valider plateforme et versions des packs.
- [ ] Mettre en place Core, base de données et sauvegardes restaurables.
- [ ] Tester sécurité, claims, permissions et prévention des duplications.
- [ ] Valider Resource Pack et interfaces sur client Vanilla.
- [ ] Tester métiers, économie, donjons et récompenses.
- [ ] Effectuer tests de charge et mesurer TPS/MSPT.
- [ ] Organiser alpha puis bêta, corriger les anomalies bloquantes.
- [ ] Préparer Discord, tutoriel, journal /update et procédure de rollback.

## Après l'ouverture

Petits ajouts réguliers, événements hebdomadaires et saisonniers, extensions lorsque prêtes. Préparer les moteurs avant de multiplier le contenu. Les nouvelles ressources doivent pouvoir être introduites via de nouveaux chunks ou des mondes renouvelables, sans effacer les constructions.

## Documentation et maquettes

Le dossier [assets](assets/) contient des maquettes SVG originales affichées directement dans ce README. La planche PNG photoréaliste précédemment générée reste à importer. Les maquettes sont des références artistiques, non des captures en jeu. Les interfaces seront adaptées aux possibilités réelles du client.

Les nouvelles idées peuvent être discutées dans les [Issues](https://github.com/BestGameClips/Zeldor-Plan-de-d-veloppement./issues), avec une priorité, une version cible, des dépendances et des critères de validation.
