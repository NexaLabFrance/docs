---
title: "Frameworks et identité"
---
# Frameworks et identité

Choisis un adaptateur dans `config/server.lua`. La valeur livrée est `esx`.

| `Config.Framework` | Ressource de framework requise | Identité et rôles |
| --- | --- | --- |
| `esx` | `es_extended` | Identifiant xPlayer complet, préfixe multicharacter compris le cas échéant ; métier et grade du framework. |
| `qbcore` | `qb-core` | `citizenid`, métier actif et grade fournis par QBCore. |
| `qbox` | `qbx_core` | Utilise l’export natif Qbox même si un pont QBCore existe. Métiers actif et secondaires exposés par Qbox ; un métier secondaire ne compte pas comme « en service ». |
| `standalone` | Aucune | Identifiant FiveM `license` ; pas de règle métier dépendante d’un framework. Utilise un accès public ou un ACE dédié selon le poste. |

Tous exigent OneSync, oxmysql et ox_target pour le socle. Les modules facultatifs d’inventaire nécessitent séparément un fournisseur et des objets ; le choix du framework ne sélectionne ni ne qualifie un inventaire.

Le couple framework et identifiant de personnage relie le personnage à son profil Nexa. Changer d’adaptateur peut changer cette correspondance. Ne recopie pas les identifiants entre organisations et ne suppose pas de fusion automatique. Prends une sauvegarde appariée et valide une correspondance autorisée en recette. Un ACE d’administration, un métier, un partage documentaire et un rôle d’organisation sont des autorités distinctes.

Les adaptateurs existent dans les sources ; les contrôles de contrat et les compilations isolées ne garantissent pas la compatibilité avec toutes les configurations FiveM. En recette, vérifie le changement de personnage, la déconnexion, la baisse de grade, un poste autorisé et un poste refusé.
