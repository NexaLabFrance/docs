---
title: Administrer Nexa OS
sidebar_label: Administration
description: Attribue les rôles ACE, gère les postes et applications et retrouve les réglages prioritaires.
sidebar_position: 1
---

## Attribuer les rôles {/* #attribuer-les-roles */}

| Rôle | Réglage dans `config/server.lua` | Accès |
| --- | --- | --- |
| Administrateur Nexa | `Config.AdminAce`, texte, `rpcomputer.admin` | **Administration**, outils Developer et Extensions, gestion des organisations et des projets Studio. |
| Créateur Studio | `Config.StudioAce`, texte optionnel, commenté à la livraison | Crée et publie ses propres projets Studio. Décommente `Config.StudioAce = 'rpcomputer.studio'` si tu veux déléguer ce rôle. |
| Utilisateur | Aucun droit ACE Nexa par défaut | Utilise les postes, applications et données autorisés à son personnage. |

Ajoute tes attributions dans `server.cfg`. Adapte les groupes à ta configuration. Les identifiants ci-dessous sont des marqueurs fictifs.

```bash
add_ace group.admin rpcomputer.admin allow
add_ace group.nexa_studio rpcomputer.studio allow
# Ajoute le compte concerné au groupe créateur.
add_principal identifier.license:IDENTIFIANT_FICTIF group.nexa_studio
```

Recharge les attributions et redémarre Nexa si tu as modifié son fichier Lua. Ouvre une session sur un poste autorisé puis choisis **Administration** dans **Démarrer**. Teste les droits avec un administrateur et avec un créateur Studio. Confirme que le créateur accède à son projet et que le panneau d’administration lui est refusé.

## Gérer l’installation au quotidien

| Outil | Ce que tu peux y faire |
| --- | --- |
| **Administration → Postes** | Ouvrir ou fermer un poste déclaré, modifier sa règle d’accès, ses applications, les droits par application et son profil de navigation. Déclare ses coordonnées, son modèle et son bucket dans [le fichier des postes](../configuration/ordinateurs.md). |
| **Administration → Navigation** | Modifier la politique globale ou un profil, et reprendre des valeurs globales par héritage. Configure les origines intégrables dans le fichier serveur. |
| **Administration → Boîtes de service** | Modifier le libellé, l’activation ou les règles d’une boîte déclarée. Son adresse en base est immuable. |
| **Administration → Applications** | Gérer les fiches déclaratives et leur publication. Pour les projets Studio, utilise l’éditeur Studio et ses versions. Pour les apps SDK, gère la ressource et les droits du poste. |
| **Journal d’administration** | Examiner l’auteur, l’action, la cible, la version et la date des opérations journalisées. Pour une organisation, consulte aussi son journal dans Enterprise. |
| **Gestionnaire des extensions** | Activer ou désactiver les modules déclarés dans `Config.Modules`. Les ressources SDK se déploient côté FiveM. |
| **Centre de mises à jour** | Voir le schéma, l’historique SQL et les versions du catalogue de l’administrateur quand elles sont renseignées. Applique les mises à jour côté serveur. |
| **Centre de sécurité** | Examiner l’activité du personnage, notamment les connexions récentes, les métiers et les capacités des applications SDK accessibles. |
| **Nexa Developer** | Examiner le SDK, valider un manifeste déclaratif, configurer et tester les fournisseurs de Fouine. |

## Priorité des réglages {/* #priorite-des-reglages */}

| Donnée | Effet du réglage en base |
| --- | --- |
| Postes | Surcharge les champs modifiables du poste Lua. Les règles d’applications du poste peuvent être fusionnées par identifiant. |
| Politiques de navigation | Surcharge les champs autorisés du global ou du profil. L’héritage d’un champ d’un profil reprend la règle globale. |
| Boîtes de service | Utilise la configuration enregistrée du service déclaré. |
| Applications | Utilise la définition enregistrée pour l’ID concerné. Les projets Studio suivent leur propre parcours de publication. |
| Fouine | Utilise les options enregistrées par Nexa Developer. Les clés restent dans les convars serveur. |
| Bureau | Les préférences du personnage prennent le dessus sur les valeurs initiales du bureau. |
| Extensions | Conserve l’état d’activation des modules déclaratifs. |

Les modifications d’administration sont enregistrées avec une version. Si tu obtiens un conflit, recharge la fiche puis reporte ton changement sur la version actuelle. Pour expliquer une différence après redémarrage, compare d’abord la configuration effective et les valeurs des fichiers.

:::warning
Une permission d’ouverture de poste, une installation Store et un partage documentaire répondent à trois contrôles distincts. Vérifie chacun avec un profil autorisé et un profil sans accès. Restreins les ACE d’administration aux comptes qui en ont besoin.
:::
