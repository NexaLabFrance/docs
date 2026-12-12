---
slug: /fivem-script/nexacomputer
title: NexaComputer
description: Installer, utiliser et administrer le poste NexaComputer sous FiveM.
---
# NexaComputer

NexaComputer fournit un bureau aux personnages RP sur des ordinateurs configurés dans FiveM. Le joueur ouvre un poste dans le monde et utilise les applications auxquelles son personnage peut accéder. L’administration choisit les postes et les modules ; la présence d’une fiche dans le catalogue ne donne pas de droit à elle seule.

:::info[Version couverte]
La **documentation 3.3.1** décrit **Nexa OS 3.3.0 Final Consolidation**, dont l’identifiant d’exécution est `3.3.0-rc.1` et le schéma métier **SQL047**. Le runtime reste en préversion privée. Aucun installateur client public n’est proposé sur ce site.
:::

| Partie | Rôle | Statut |
| --- | --- | --- |
| Nexa OS | Bureau, fichiers, courrier, pages RP, agenda et autres outils natifs | Inclus ; la disponibilité dépend du poste, des droits et des modules |
| Nexa Setup | Assistant local qui prépare la configuration et indique ce qu’il a pu vérifier | Inclus ; le navigateur n’installe pas SQL |
| Nexa Studio | Édition visuelle des applications, des données et des workflows | Inclus ; prévisualiser et publier sur le serveur sont deux opérations distinctes |
| Studio Web | Éditeur autonome local ; build HTTPS statique dans un paquet distinct | L’édition d’hébergement reste un candidat technique privé, sans site public officiel |
| Marketplace et Developer Toolkit | Catalogue local, outillage SDK et applications d’exemple | Inclus ; ni téléchargement automatique de code ni réseau public de distribution |
| Immersion et Intelligence | Objets RP et outils de gestion de dossiers fictifs facultatifs | À activer explicitement ; pas de qualification annoncée dans un serveur FiveM réel |
| ADAGIO Foundation | Socle inactif, pas une application métier de secours achevée | Désactivé par défaut ; aucune fonctionnalité opérationnelle n’est annoncée ici |
| Nexa Phone et Community Distribution | Pas d’intégration opérationnelle ni de service dans cette version | Non disponibles ici |

## Par où commencer ?

- **Tu prépares un serveur de recette ?** Commence par l’installation, puis consulte la migration SQL et la configuration.
- **Tu utilises un ordinateur RP ?** Ouvre le guide du bureau puis la page de l’application qui t’intéresse.
- **Tu crées une application ?** Commence par Studio pour le no-code, ou Developer pour le SDK et sa ligne de commande.
- **Tu maintiens un serveur ?** Lis les procédures de sauvegarde, de diagnostic et de dépannage avant d’intervenir sur une base.

La qualification a utilisé une MariaDB isolée et des bancs de bureau/navigateur. Elle ne remplace pas une recette FiveM réelle. Garde le mode de test désactivé en production et vérifie ta combinaison de framework et d’inventaire en recette.

## Accès aux guides

- **Démarrage** : [Installer NexaComputer](./install/quickstart.md), [Migration SQL automatique](./install/sql-migrations.md), [Nexa Setup](./install/setup.md).
- **Configuration** : [Catalogue local et contenus RP](./catalogue-config.md), [Réglages des modules facultatifs](./modules-reference.md).
- **Nexa OS** : [Bureau Nexa](./apps/desktop.md), [Explorateur](./apps/explorer.md).
- **Immersion RP** : [Nexa Display](./admin/display.md), [Nexa Print](./admin/print.md).
- **Nexa Studio** : [Lancer Studio Web en local](./studio/studio-web-local.md), [Construire une application dans Nexa Studio](./studio/studio-builders.md), [Exporter, importer et publier une application](./studio/studio-publication.md).
- **Nexa Marketplace** : [Nexa Store et catalogue Marketplace](./studio/marketplace.md).
- **Développement** : [Créer une première extension SDK](./developer/developer-first-extension.md), [Référence de l’API Nexa SDK 1](./developer/developer-sdk.md).
- **Administration** : [Vérifier une installation de recette](./staging-validation.md), [Administration et sécurité](./admin/administration-security.md), [Mettre à jour, sauvegarder et restaurer](./admin/backup-update-rollback.md).
- **Dépannage** : [Dépannage](./install/troubleshooting.md), [Questions fréquentes](./install/faq.md).
