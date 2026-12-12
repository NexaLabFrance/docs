---
title: Journal des versions
---
# Journal des versions

## Documentation 3.3.1

Cette version documentaire décrit Nexa OS **3.3.0 Final Consolidation**. Elle ne met à jour ni le runtime, ni le schéma, ni le format des paquets, ni le SDK.

## Runtime 3.3.0 : Final Consolidation

- Installation et mise à jour automatiques sur une base MariaDB compatible. Le démarrage attend la vérification du schéma et reste bloqué après une migration interrompue tant que l’incident n’est pas résolu sans risque.
- Schéma métier **SQL047**, paquets Studio **.nexa v9** et **SDK 1**. Le journal de migration est une donnée technique, pas une nouvelle version du schéma métier.
- Build Studio Web statique distinct pour un hébergement HTTPS. C’est un candidat privé ; l’édition locale avec son lanceur reste livrée dans les paquets autorisés.
- Mise à jour des documents de préparation et qualification hors FiveM. Aucun installateur public, lancement commercial ou téléchargement automatique de code tiers n’est annoncé.

## Jalons antérieurs

| Série du runtime | Évolutions introduites au cours de la série |
| --- | --- |
| 3.2 | Performances, fiabilité, assistant d’installation et de configuration, présentation FR/EN. |
| 3.1 | Aperçu d’ADAGIO Foundation désactivé par défaut ; l’application métier complète n’a pas été livrée. |
| 3.0 | SDK 1, Developer Toolkit, gestion des extensions et présentation locale Marketplace. Un point de reprise historique ne vaut pas publication publique. |
| 2.4 | Dossiers RP fictifs, analyse des relations et télécommunications saisies manuellement. |
| 2.3 | USB virtuel, impression, signatures RP et modes d’affichage physique facultatifs. |
| 2.2 | Connect, Cloud, Reader, téléchargements et productivité inter-applications. |
| 2.1 et avant | Fondations du bureau, applications natives, éditeurs Studio, transactions encadrées et planification. |

Avant une mise à jour, vérifie la version de ta ressource, les modules disponibles et les notes du paquet. Un jalon ancien ne garantit pas la compatibilité de toutes les combinaisons de framework et d’inventaire.
