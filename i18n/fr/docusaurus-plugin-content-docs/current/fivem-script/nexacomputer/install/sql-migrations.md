---
title: "Migration SQL automatique"
---
# Migration SQL automatique

## Choisir un mode

```lua
-- config/server.lua
Config.Migrations.mode = 'automatic'
```

- **automatic** est le mode livré par défaut. Crée la base cible MariaDB et configure oxmysql avant de démarrer. Sur un schéma sain reconnu, le runtime contrôle les empreintes des fichiers locaux et le catalogue livré, puis applique dans l’ordre les étapes manquantes. La cible métier est **SQL047**.
- **manual** contrôle la compatibilité sans appliquer de migration. Utilise-le si l’administration SQL a déjà préparé un schéma compatible avec les fichiers de version approuvés et un client MariaDB comprenant `DELIMITER`. Ne rejoue pas l’ensemble de SQL sur une base partiellement migrée.
- Une base déjà compatible ne subit pas d’écriture inutile. Un schéma plus récent ou inconnu est refusé ; la qualification n’authentifie pas chaque donnée et ne garantit pas qu’une routine retouchée manuellement soit inchangée.

## Avant la maintenance

Arrête toutes les instances Nexa qui partagent la base. Sauvegarde ensemble la ressource, la configuration et MariaDB avec ses routines et déclencheurs. Inclue l’état pertinent de l’inventaire externe si l’installation en dépend. Vérifie la sauvegarde en environnement isolé.

Utilise un compte limité au schéma visé. Il doit pouvoir lire les métadonnées nécessaires au contrôle ; le mode automatique demande en plus les droits d’écrire et de créer les objets requis par la version. Des droits insuffisants ne sont pas interprétés comme une base vide. La ressource ne télécharge aucun SQL et ne modifie ni comptes ni privilèges.

## Au démarrage ou en cas d’incident

Le runtime contrôle les fichiers et les objets attendus avant d’accepter la cible. Un journal InnoDB enregistre la progression et coordonne les nouvelles instances participant au même protocole. Il ne bloque pas un ancien runtime ni un autre outil disposant d’un accès SQL. Ce journal est une donnée technique, pas un SQL048.

MariaDB peut valider implicitement du DDL. Il n’existe **pas de rollback automatique général**. Si un démarrage reste bloqué après une interruption, arrête les instances, conserve les diagnostics expurgés et restaure le lot apparié code/configuration/base en recette avant de relancer. N’efface jamais un verrou de migration et n’avance pas un marqueur à la main pour passer outre un refus.

Le diagnostic en lecture seule est distinct de Nexa Setup. Le navigateur Setup ne se connecte pas à MariaDB. Confirme le résultat final dans la console ; compilation, navigateur et MariaDB isolée ne constituent pas une recette FiveM réelle.

## À lire aussi

[Dépannage](./troubleshooting.md) · [Mettre à jour, sauvegarder et restaurer](../admin/backup-update-rollback.md) · [Nexa Setup](./setup.md)
