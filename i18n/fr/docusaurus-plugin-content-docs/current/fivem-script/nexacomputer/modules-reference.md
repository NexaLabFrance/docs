---
title: Réglages des modules facultatifs
---
# Réglages des modules facultatifs

Les valeurs ci-dessous sont les réglages livrés avec NexaComputer. Les chemins sont relatifs à `config/`. Sauf indication contraire, chaque clé est sous `Config.`. `screens.<id>` désigne une entrée de `Config.Display.screens`. Les chemins Telecom et Analysis sont relatifs à `Config.Intelligence`. Conserve tes identifiants et paramètres personnalisés lors d’une mise à jour.

## Connect, Cloud, Reader, Downloads

Fichier : `connect.lua`, `cloud.lua`, `reader.lua`, `downloads.lua`.

| Clé | Type | Défaut livré | Utilisation |
| --- | --- | --- | --- |
| `{Connect,Cloud,Reader,Downloads}.enabled` | boolean | `true` | Active le service virtuel indiqué. Les contrôles du poste et des droits restent applicables. |
| `{Connect,Cloud,Reader,Downloads}.optionalInstall` | boolean | `false` | Si vrai, installation par profil via le Store local. |
| `Connect.maxMessageCharacters` | integer | `2000` | Longueur maximale d’un message, bornée à 1–2 000. |
| `Connect.messagesPerTenSeconds` | integer | `8` | Budget d’envoi par profil sur dix secondes, borné à 1–8. |

## USB, Print, Sign

Fichier : `immersion.lua`.

| Clé | Type | Défaut livré | Utilisation |
| --- | --- | --- | --- |
| `Immersion.enabled` | boolean | `false` | Interrupteur USB/immersion. Indépendant du framework. |
| `Immersion.stations` | table | `{}` | Liste exacte des postes physiques ; vide, elle n’en autorise aucun. |
| `Immersion.diagnostics.enabled` | boolean | `false` | Diagnostic facultatif borné en mémoire pour l’administration serveur. |
| `Immersion.diagnostics.capacity` | integer | `128` | Capacité du journal de diagnostic, pas une limite d’inventaire. |
| `Immersion.diagnostics.retentionSeconds` | integer | `600` | Durée de conservation d’un événement de diagnostic, en secondes. |
| `Immersion.inventory.provider` | string | `none` | Garder none si aucun fournisseur compatible n’est qualifié. Aucun fournisseur n’est détecté automatiquement. |
| `Immersion.inventory.usbItem / paperItem` | string | `nexa_usb / nexa_paper` | Identifiants d’objets ; déclarer les objets correspondants avant de mettre en service un fournisseur. |
| `Print.enabled / inventory / paperItem` | mixed | `false / ox_inventory / nexa_paper` | Interrupteur indépendant d’impression, fournisseur et objet papier. |
| `Print.printers` | table | `{}` | Table des imprimantes ; aucune n’est configurée par défaut. Vérifier emplacement, postes et accès avant activation. |
| `Sign.enabled / allowDirectEditors` | boolean | `false / false` | Signature RP indépendante ; le second réglage n’admet que les éditeurs autorisés directement et rattachés à une identité RP persistante. |

## Display

Fichier : `display.lua`.

| Clé | Type | Défaut livré | Utilisation |
| --- | --- | --- | --- |
| `Display.enabled / interactive / extended` | boolean | `false / false / false` | Affichage de base, mode interactif et bureau étendu. Ce dernier dépend du mode interactif et d’une audience restreinte. |
| `Display.screens` | table | `example entries / exemples` | Table des écrans. Les exemples n’activent pas le module. |
| `screens.<id>.label / enabled` | mixed | `per screen / par écran` | Nom affiché et activation individuelle. |
| `screens.<id>.coords / yaw / width / height` | mixed | `per screen / par écran` | Centre du plan d’affichage, rotation et dimensions physiques. Relever les coordonnées de ton environnement. |
| `screens.<id>.pixelWidth / pixelHeight / model` | mixed | `per screen / par écran` | Résolution du rendu et modèle visuel. |
| `screens.<id>.bucket / renderDistance / interactionDistance` | number | `per screen / par écran` | Bucket et portées d’affichage et de contrôle. Ils ne remplacent pas les autorisations serveur. |
| `screens.<id>.stations / initialStation / initialOn` | mixed | `per screen / par écran` | Postes associables et état initial du poste et de l’alimentation. |
| `screens.<id>.control / audience` | table | `per screen / par écran` | Contrôle et autorisation de voir sont distincts. Restreindre l’audience des modes avancés. |

## Intelligence

Fichier : `intelligence.lua`.

| Clé | Type | Défaut livré | Utilisation |
| --- | --- | --- | --- |
| `Intelligence.enabled / Analysis.enabled / Telecom.enabled` | boolean | `false / false / false` | Socle, analyse et télécommunications manuelles ont des activations distinctes. RP fictif uniquement. |
| `Intelligence.organizations / Telecom.organizations` | table | `{} / {}` | Organisations et postes/rôles admis explicitement. L’appartenance réelle reste requise. |
| `Telecom.adapter / scenarioEnabled / requireWarrant` | mixed | `manual / false / true` | La saisie manuelle est l’adaptateur livré. Ne pas connecter de communications réelles ni affaiblir le circuit d’autorisation. |
| `Intelligence.limits` | table | `400 / 96 / 82000 / 16 / 12` | Dans l’ordre : casesPerOrganization, entriesPerCase, contentBytesPerCase, assignmentsPerCase, documentsPerCase. |
| `Telecom.limits` | table | `32 / 32 / 120 / 40 / 365` | Dans l’ordre : numbersPerCase, warrantsPerCase, communicationsPerCase, transcriptsPerCase, retentionDays. |
| `Intelligence.archive.auditDays` | integer | `unset / absent` | Conservation du journal facultative (30 à 3 650 jours) ; l’absence le conserve. |

## ADAGIO Foundation

Fichier : `adagio.lua`.

| Clé | Type | Défaut livré | Utilisation |
| --- | --- | --- | --- |
| `Adagio.enabled` | boolean | `false` | Désactivé par défaut. Laisser ce réglage : aucun parcours opérationnel de secours n’est qualifié ici. |

:::warning[Recette avant activation]
Les exemples livrés ne prouvent pas la compatibilité dans FiveM. Active un seul module à la fois sur un poste fictif en recette, vérifie les accès autorisés et refusés, puis redémarre la ressource et contrôle la persistance. Les limites de configuration ne donnent aucune autorisation.
:::

## À lire aussi

[Nexa USB](./admin/usb.md) · [Nexa Print](./admin/print.md) · [Nexa Sign](./admin/sign.md) · [Nexa Display](./admin/display.md)
