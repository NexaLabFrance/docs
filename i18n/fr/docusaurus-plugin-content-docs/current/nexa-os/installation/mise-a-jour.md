---
title: Mettre à jour Nexa OS
description: Remplace les fichiers de la ressource, conserve les données et applique les migrations manquantes.
sidebar_position: 3
---

1. Note la version en service, le framework et le [schéma SQL](./base-de-donnees.md#verifier-le-schema-et-la-procedure). Prépare une copie de recette avec les mêmes versions de dépendances.
2. Arrête Nexa avec `stop rp_computer` depuis la console serveur. Sauvegarde le dossier `config/`, les fichiers distribués et la [base complète](../support/depannage.md#sauvegarde-et-restauration), routines et déclencheurs compris.
3. Remplace le dossier `rp_computer` par celui de la nouvelle archive. Garde l’ancien dossier hors de `resources`, pour éviter que FiveM le charge.
4. Reporte tes réglages dans les nouveaux fichiers et vérifie les différences avant démarrage. Garde le même framework si tes profils doivent conserver leur identité.
5. Applique uniquement les migrations manquantes dans l’ordre. Depuis 013, importe 014. Si tu as déjà 014 et la procédure attendue, garde ta base telle quelle. En cas d’import interrompu, contrôle les objets effectivement créés avant toute reprise.
6. Lance `ensure rp_computer`. Vérifie l’ouverture du bureau, les courriers, un document partagé, les permissions et les applications publiées avec des profils de test.
7. Si la recette échoue, conserve les journaux et restaure d’abord sur une instance isolée la paire fichiers/base issue de la même sauvegarde.

:::danger
Évite de réimporter toute la série sur une base en service pour corriger une erreur isolée. Teste la restauration de la sauvegarde et identifie la migration qui manque.
:::
