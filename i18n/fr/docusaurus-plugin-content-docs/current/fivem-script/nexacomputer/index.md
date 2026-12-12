---
slug: /scripts/nexa-computer
title: NexaComputer
description: Installer, utiliser et administrer le poste NexaComputer sous FiveM.
---
# NexaComputer

NexaComputer ajoute un bureau accessible depuis les ordinateurs de ton serveur FiveM. Chaque personnage retrouve les applications et les données permises par ses droits et par la configuration du serveur. Installe la ressource `nexa-computer` pour fournir le bureau.

:::info[Périmètre]
Ces guides couvrent NexaComputer sous FiveM : installation, postes, applications intégrées et modules facultatifs.
:::

| Composant | Rôle | Disponibilité |
| --- | --- | --- |
| Bureau et applications | Bureau, fichiers, courrier, pages RP, agenda et autres applications intégrées | Inclus. L’affichage dépend du poste, des droits et des modules activés. |
| Nexa Studio | Éditeur hébergé d’applications, de données et de workflows | Ouvre [studio.nexalab.fr](https://studio.nexalab.fr). |
| Studio Web | Éditeur autonome et build HTTPS statique | Ouvre l’éditeur hébergé sur [studio.nexalab.fr](https://studio.nexalab.fr). |
| Marketplace et Developer Toolkit | Catalogue local, outils SDK et exemples d’applications | Inclus. Il n’existe pas de service public de distribution du code. |
| Immersion et Intelligence | Objets RP et outils fictifs de gestion de dossiers facultatifs | Disponibles si l’administrateur les active ; aucune recette sur un serveur FiveM en direct n’est revendiquée. |
| ADAGIO Foundation | Contenu de la fondation et fonctions associées | Désactivée par défaut ; ce n’est pas une application de secours achevée. |
| Nexa Phone et Community Distribution | Intégration téléphonique et diffusion communautaire | Indisponibles. |

## Trouver le bon guide

- **Installer la ressource :** suis le guide de démarrage, puis vérifie la migration SQL et la configuration.
- **Utiliser un poste :** lis le guide du bureau, puis ouvre la page de l’application voulue.
- **Créer une application :** utilise [Nexa Studio](https://studio.nexalab.fr) pour l’édition visuelle, ou les guides Developer pour le SDK et le Toolkit.
- **Maintenir un serveur :** consulte la procédure de sauvegarde et de restauration avant de modifier les fichiers ou la base.

Les vérifications décrites ici ont été faites avec une base MariaDB isolée et des bancs de test desktop/navigateur, pas sur un serveur FiveM en direct. Avant le déploiement, teste ta combinaison de framework et d’inventaire en recette et laisse le mode test désactivé en production.

## Accès aux guides

- **Démarrage** : [Installer NexaComputer](./install/quickstart.md), [Migration SQL automatique](./install/sql-migrations.md).
- **Configuration** : [Catalogue local et contenus RP](./catalogue-config.md), [Réglages des modules facultatifs](./modules-reference.md).
- **Applications** : [Bureau Nexa](./apps/desktop.md), [Explorateur](./apps/explorer.md).
- **Modules addons** : [Nexa Display](./admin/display.md), [Nexa Print](./admin/print.md).
- **Nexa Marketplace** : [Nexa Store et catalogue Marketplace](./studio/marketplace.md).
- **Développement** : [Créer une première extension SDK](./developer/developer-first-extension.md), [Référence de l’API Nexa SDK 1](./developer/developer-sdk.md).
- **Administration** : [Vérifier une installation de recette](./staging-validation.md), [Administration et sécurité](./admin/administration-security.md), [Mettre à jour, sauvegarder et restaurer](./admin/backup-update-rollback.md).
- **Dépannage** : [Dépannage](./install/troubleshooting.md), [Questions fréquentes](./install/faq.md).
