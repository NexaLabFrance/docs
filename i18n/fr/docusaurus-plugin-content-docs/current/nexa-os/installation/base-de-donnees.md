---
title: Base de données et migrations
description: Importe le schéma 014 de Nexa OS et vérifie les droits de la procédure de corbeille.
sidebar_position: 2
---

La base conserve tes profils de personnages, courriers, documents et versions, dossiers, préférences, installations et projets d’applications, permissions, organisations et notifications. Elle permet de retrouver ces données après une reconnexion ou un redémarrage.

## Importer sur une base vierge

Sélectionne la même base que dans `mysql_connection_string`. Avec un compte de migration, exécute les fichiers du dossier `sql/` un par un dans cet ordre. Après chaque import, vérifie que le client SQL a terminé sans erreur.

1. `001_profiles_mail.sql`
1. `002_documents.sql`
1. `003_browser_apps_admin.sql`
1. `004_document_drafts.sql`
1. `005_store.sql`
1. `006_studio.sql`
1. `007_system.sql`
1. `008_productivity.sql`
1. `009_enterprise.sql`
1. `010_studio_collections.sql`
1. `011_platform.sql`
1. `012_workspaces.sql`
1. `013_workspace_details.sql`
1. `014_filesystem_trees.sql`

Avec le client en ligne de commande MariaDB, tu peux importer un fichier depuis la racine de la ressource. L’option `-p` te demande le mot de passe de façon interactive.

```bash
mariadb -u COMPTE_MIGRATION -p NOM_DE_BASE < sql/001_profiles_mail.sql
```

Répète la commande avec chaque fichier dans l’ordre indiqué. Si tu as déjà une installation, suis plutôt le [guide de mise à jour](./mise-a-jour.md).

## Vérifier le schéma et la procédure {/* #verifier-le-schema-et-la-procedure */}

```sql
SELECT MAX(version) FROM rp_computer_schema;
```

Le résultat attendu est **14**. Nexa OS 2.1.1 utilise le schéma **014**, sans migration 015.

```sql
SHOW PROCEDURE STATUS
WHERE Db = DATABASE() AND Name = 'rp_computer_folder_operation';
```

Le fichier `014_filesystem_trees.sql` crée cette procédure utilisée pour mettre à la corbeille, restaurer ou purger une arborescence. Elle vérifie et traite les éléments ensemble dans une transaction. Utilise un client qui comprend la directive `DELIMITER` du fichier, comme le client MariaDB. Un importeur qui découpe chaque instruction au premier point-virgule peut interrompre la création de la procédure.

:::warning[Permissions SQL]
Le compte de migration doit pouvoir créer et modifier les tables et index, créer et remplacer les routines et installer les déclencheurs des migrations. Le compte SQL de Nexa doit pouvoir lire et écrire ses tables et avoir le droit `EXECUTE` sur la procédure. Fais vérifier les droits et le compte définisseur de la routine par la personne qui administre MariaDB, en particulier après une restauration.
:::
