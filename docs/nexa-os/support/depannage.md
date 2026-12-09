---
title: FAQ, dépannage et sauvegarde
description: Diagnostique les pannes courantes, sécurise tes données et vérifie l’installation en jeu.
sidebar_position: 1
---

## Résoudre un problème

| Symptôme | Vérification |
| --- | --- |
| Le poste n’apparaît pas | Vérifie le chargement de Nexa et d’`ox_target`, le bucket, les coordonnées et le champ `enabled`. Pour un objet, vérifie le modèle et la console. |
| Interaction visible, mais ouverture refusée | Charge ton personnage, place-toi dans `openDistance`, vérifie l’accès du poste et l’éventuelle réservation exclusive. |
| F7 ou /nexa sans effet | Le mode est désactivé à la livraison. Sur une instance de recette, vérifie `Config.QuickTest`, le poste, le bucket, l’ACE et la touche dans FiveM. |
| Nexa signale un framework absent | Vérifie `Config.Framework` et l’ordre des `ensure`. Pour Qbox, sélectionne l’adaptateur `qbox`. |
| Schéma SQL ou procédure indisponible | Compare la base choisie par `oxmysql` avec celle importée. Vérifie que le schéma vaut 14, que la procédure existe et que le compte de Nexa la voit et peut l’exécuter. |
| L’interface ne se charge pas | Vérifie le nom `rp_computer`, l’emplacement de `fxmanifest.lua` et la présence de `web/dist/index.html` et de ses fichiers. |
| Une modification Lua ne prend pas effet | Redémarre la ressource et vérifie les [réglages persistants](../administration/gestion.md#priorite-des-reglages). |
| Une application manque dans le Store | Contrôle l’ID, la publication ou l’enregistrement SDK, le poste, une éventuelle extension inactive, l’organisation et les droits du personnage. |
| Une pièce jointe est indisponible | Vérifie les droits du destinataire sur le document et sa présence hors de la corbeille. |
| Un site est refusé ou vide | Vérifie le profil, les listes d’hôtes, HTTPS, l’origine intégrable et les en-têtes du site. Consulte [Navigateur et Fouine](../configuration/navigation.md). |
| Un paquet Studio est refusé | Vérifie le rôle admin, le format, la version, les postes autorisés et l’intégrité du fichier. Pour un dépôt, la ressource autorisée doit être démarrée. |
| Tu retrouves un bureau neuf après un changement de framework | Vérifie l’identité associée au profil avant de toucher aux données. Le couple framework et identifiant règle l’association. |

**Faut-il lancer NPM pour installer Nexa ?** L’interface compilée est dans `web/dist/`. Démarre la ressource avec FXServer en suivant [l’installation rapide](../installation/installation-rapide.mdx).

**Le paquet Studio transfère-t-il les dossiers des joueurs ?** Le paquet contient la définition. Pour transférer les dossiers, les profils et les historiques, prépare une sauvegarde et une restauration de base.

## Sauvegarde et restauration {/* #sauvegarde-et-restauration */}

1. Note la version Nexa, le framework et le schéma. Arrête Nexa et toute ressource qui écrit dans les mêmes tables.
2. Garde l’archive distribuée et le dossier `config/` avec la sauvegarde SQL. Choisis un emplacement privé hors de `resources`.
3. Exporte la base avec un compte habilité. Inclue données, procédures, déclencheurs et événements.

```bash
mariadb-dump --single-transaction --routines --triggers --events -u COMPTE_SAUVEGARDE -p NOM_DE_BASE > nexa-sauvegarde.sql
```

4. Restaure d’abord dans une base de recette à part avec le client MariaDB. Vérifie [le schéma 014 et la procédure](../installation/base-de-donnees.md#verifier-le-schema-et-la-procedure). Rétablis les permissions SQL nécessaires.
5. Avec une instance de test, ouvre un profil, lis un courrier avec pièce jointe, vérifie une version Studio et un dossier partagé. Conserve le couple fichiers et base correspondant avant toute remise en service.

:::danger
Une sauvegarde contient des données de joueurs et des paramètres de déploiement. Protège son accès et garde-la hors des paquets publics.
:::

## Recette en jeu {/* #recette-en-jeu */}

Sur une copie autorisée avec des données fictives, consigne la version des composants et le résultat de chaque parcours. La checklist complète est livrée dans `docs/RECETTE-MANUELLE-FIVEM-2.1.1.md` de la ressource.

1. Ouvre un poste physique au bon emplacement. Essaie un poste interdit, le mauvais bucket et un poste exclusif déjà occupé avec deux joueurs.
2. Crée un document et un dossier, partage-les, puis retire l’autorisation. Contrôle les deux profils et essaie la corbeille puis la restauration.
3. Envoie un courrier de test et vérifie qu’une pièce jointe est lisible uniquement par le destinataire autorisé.
4. Si tu utilises Studio Web, vérifie séparément l’import direct et le dépôt, le brouillon, la publication, l’installation et la persistance. Vérifie la lisibilité à différentes tailles.
5. Recommence après déconnexion, reconnexion et redémarrage. Vérifie aussi les droits métier après un changement de grade. Si tu actives le test rapide, compare ses accès au poste physique.
6. Note les échecs et les combinaisons non exécutées. Les vérifications de documentation et les aperçus hors jeu ne valident pas ces parcours FiveM.
