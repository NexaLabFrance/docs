---
title: "Mettre à jour, sauvegarder et restaurer"
---
# Mettre à jour, sauvegarder et restaurer

1. Lis les notes de la version autorisée précise et vérifie son SHA-256. Arrête les instances Nexa qui partagent la base avant la maintenance.
2. Conserve le code et la configuration appariés ainsi qu’une sauvegarde MariaDB des données, routines et déclencheurs. Si les supports et papiers ont un état dans un fournisseur d’inventaire externe, coordonne sa sauvegarde. Garde la sauvegarde hors des chemins publics.
3. Restaure l’ensemble une fois en recette avant de lui faire confiance. Vérifie l’adaptateur et les correspondances de personnages, le schéma métier, l’accès aux postes, les documents et la réconciliation des modules concernés.
4. Préserve tes réglages personnalisés en mise à jour. Installe la ressource vérifiée puis démarre ses dépendances et Nexa. Suis la qualification SQL047 dans la console ; garde le mode automatique sauf préparation volontaire en mode manuel.
5. Vérifie la navigation, les sessions, un accès admis et un refusé, les applications et les modules concernés. Vérifie qu’un nouveau redémarrage ne rejoue pas une migration.
6. En cas de doute, conserve l’état interrompu pour un diagnostic autorisé et restaure **ensemble** le code, la configuration, SQL et l’état d’inventaire correspondant. N’utilise pas un schéma plus récent avec une ancienne ressource sans preuve de compatibilité. Ne retouche pas le marqueur et ne libère pas un verrou bloqué à la main.

Le DDL ne s’annule pas automatiquement. Une restauration peut perdre des écritures postérieures à l’instantané : ne les réconcilie qu’avec un plan validé. Une restauration SQL seule peut laisser des références incohérentes vers l’inventaire externe.
