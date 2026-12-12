---
title: "Référence de configuration serveur"
---
# Référence de configuration serveur

Cette page répertorie les valeurs de `config/server.lua` et leur rôle. Avant une mise à jour, garde une copie de tes réglages et reporte-les dans la nouvelle configuration. Les droits d’accès aux postes sont détaillés dans le [guide des ordinateurs](./computers.md) ; le [catalogue](../catalogue-config.md) et les [modules facultatifs](../modules-reference.md) ont leurs propres références.

| Clé | Type | Défaut | Usage |
| --- | --- | --- | --- |
| `Framework` | string | `esx` | Choisir esx, qbcore, qbox ou standalone avant de créer des profils. |
| `LogLevel` | string | `info` | Valeurs : error, warning, info, debug. Lire les étapes sans exposer de secrets dans les journaux. |
| `Migrations.mode` | string | `automatic` | automatic applique les étapes manquantes approuvées ; manual vérifie sans appliquer. |
| `AdminAce / StudioAce` | string / optional string | `rpcomputer.admin / unset` | Administration et publication Studio facultative sont distinctes. Ne donne pas l’ACE administrateur à tout un métier. |
| `AppAccess / StoreOptional` | table | `{} / {}` | Droits d’application globaux et installation facultative. Le poste peut ajouter des restrictions. |
| `DocumentJobAccess` | optional table | `unset` | Grade minimal par métier pour les partages documentaires métier ; pas un rôle de poste ou d’organisation. |
| `Retired` | table | `historical deny lists` | Les intégrations retirées conservent leurs données historiques. Ne transforme pas cette liste en procédure de rétablissement des droits. |
| `MailDomain` | string | `ville.rp` | Domaine d’adresses locales fictives ; ni SMTP ni courrier Internet. |
| `MailImages` | table | `one packaged image` | Les images de courrier admises sont livrées localement, pas des URL externes arbitraires. |
| `ServiceMailboxes` | table | `{}` | Aucune boîte de service active en installation neuve. Relire les droits locaux de lecture, d’envoi et de gestion ; préserver l’existant en mise à jour. |
| `AllowedAppResources` | table | `nexa-computer_announcements only` | Liste d’autorisation des ressources SDK ; ni activation, ni migration de propriété, ni droit d’action. |
| `SDK.LegacyOwners` | table | `announcements → nexa-computer_announcements` | Correspondance de propriété explicite de l’historique ; ne récupère pas des données en réutilisant l’identifiant d’autrui. |
| `StudioWebPackageResources` | table | `{}` | Ressources autorisées à déposer un paquet Studio Web. Ni approbation SDK ni publication automatique. |
| `AutonomousWorkflows / AutonomousBusinessWorkflows` | boolean | `false / false` | Planification et workflows d’organisation activés séparément. Nécessitent définitions publiées et approbations locales. |
| `WorkflowOutbox / WorkflowSessionOutbox` | boolean | `false / false` | Accès aux effets transactionnels autonome et de session séparés. N’activer qu’avec droits et routes locales qualifiés. |
| `Clipboard.historyEntries` | integer | `20` | Presse-papiers de session borné à 1–20 ; ni presse-papiers de l’ordinateur réel ni synchronisation persistante. |

## Bureau et verrouillage

Valeurs par défaut du profil et de la présentation ; elles ne donnent pas accès à un poste. `idleSeconds` à 0 ne fixe pas de délai de verrouillage automatique pour l’animation.

| Clé | Type | Défaut |
| --- | --- | --- |
| `Desktop.name` | string | `Nexa` |
| `Desktop.defaults.theme / accent / wallpaper` | string | `light / #6d58b5 / paper` |
| `Desktop.defaults.scale / opaque` | number / boolean | `100 / false` |
| `Desktop.defaults.pins` | list | `browser, mail, documents, desktop_settings` |
| `Desktop.lockScreen.enabled / automaticTyping / showTime / showDate` | boolean | `true / true / true / true` |
| `Desktop.lockScreen.welcome` | string | `Bienvenue, {prenom}` |
| `Desktop.lockScreen.idleSeconds` | integer | `0` |
| `Desktop.lockScreen.durations` | map, ms | `wake 350 · identify 400 · typing 650 · verify 300 · unlock 500 · reveal 400` |

## Limites globales (`Config.Limits`)

Ce sont des quotas de ressources, pas des permissions. Les valeurs sont des nombres ; les unités en octets, secondes, minutes et jours sont indiquées par la clé ou par le tableau. La validation de chaque opération reste appliquée.

| Clé | Valeur livrée |
| --- | --- |
| `requestBytes` | `300 KiB` |
| `idleSeconds` | `300` |
| `requestsPerTenSeconds` | `65` |
| `mailPerMinute` | `10` |
| `recipients` | `20` |
| `attachments` | `5` |
| `subject` | `140` |
| `body` | `12000` |
| `tabs` | `8` |
| `bookmarks` | `100` |
| `history` | `200` |
| `historyDays` | `30` |
| `documentBytes` | `256 KiB` |
| `windows` | `18` |
| `notificationDays` | `90` |
| `noteLength` | `12000` |
| `searchResults` | `20` |
| `studioBytes` | `150 KiB` |

## Navigation externe

`Config.Browser.ExternalEnabled` vaut `false`. Lorsque le serveur autorise explicitement la navigation externe, le `Mode` livré est `allowlist`, complété par `EmbeddableOrigins`, `AllowHosts`, `DenyHosts` et des `Profiles` spécifiques au poste. Les listes livrées sont des exemples et pas des sites réellement hébergés. Une page externe peut interdire l’intégration ; n’essaie pas de contourner ses en-têtes ou ses contrôles.
