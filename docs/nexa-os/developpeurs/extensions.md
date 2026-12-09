---
title: Nexa Developer, extensions et paquets
description: Choisis la bonne méthode de distribution et référence un module ou une version dans la plateforme Nexa.
sidebar_position: 3
---

Ouvre **Nexa Developer** depuis Démarrer avec l’ACE d’administration. Tu y trouveras des extraits de SDK, la validation des manifestes d’extensions et le test de connexion des fournisseurs Fouine. Un manifeste décrit un module déclaré sur ton serveur. Le contrôle dans l’interface indique aussi si l’application est connue et quelles dépendances manquent.

| Besoin | Méthode |
| --- | --- |
| Publier un formulaire métier sans code | [Studio natif](../studio/premiere-application.md) ou [Studio Web](../studio/studio-web.md). |
| Activer une fiche existante à la demande de l’administrateur | Module déclaratif dans `Config.Modules`. |
| Ajouter une interface et appeler du code serveur | [Ressource SDK](./sdk.md) autorisée et démarrée dans FiveM. |
| Préparer un brouillon depuis une application portable | Importer le `.nexa` ou déposer un paquet depuis la ressource générée, puis valider dans Studio. |

## Déclarer un module

Dans `config/platform.lua`, ajoute une entrée à `Config.Modules`. L’exemple `infos_municipales` livré contrôle la fiche existante `infos_services`. Un module ne peut pointer que vers une application gérée et ne doit pas partager sa cible avec un second module.

| Champ | Type et valeur livrée pour `infos_municipales` | Usage |
| --- | --- | --- |
| `manifestVersion` | Entier `1` | Format du manifeste déclaratif. |
| `name`, `description`, `author` | Textes, Informations municipales, fiche de services, Nexa | Informations affichées dans la liste des modules. |
| `version`, `minNexa` | Versions texte, `1.0.0`, `1.7.0` | Indique la version du module et la version de Nexa requise. |
| `app` | ID `infos_services` | Lie le module à une application déclarative existante. |
| `dependencies` | Liste d’ID, `{}` | Indique les modules qui doivent être actifs avant celui-ci. |
| `permissions`, `events` | Listes vides `{}` | Doivent rester vides pour un module déclaratif. |
| `documentation` | Texte d’aide | Explique à l’administrateur comment utiliser le module. |

Redémarre Nexa puis active le module dans le **Gestionnaire des extensions**. Son état persiste en SQL. Le serveur vérifie la version et les dépendances actives. Configure également la publication, les postes et les règles de l’application cible pour qu’elle apparaisse au bon public.

## Référencer une version

`Config.Releases`, dans le même fichier, est vide à la livraison. Pour le Centre de mises à jour, ajoute des entrées avec `version` au format `1.0.0`, `schema` (entier facultatif) et `notes` (texte facultatif). Voici une entrée pour Nexa OS 2.1.1.

```lua
Config.Releases = {
    nexa_os = { version = '2.1.1', schema = 14, notes = 'Advanced Interface Builder.' }
}
```

Redémarre la ressource pour charger le catalogue. Le Centre de mises à jour compare les versions disponibles et affiche l’historique SQL. Pour remplacer des fichiers ou migrer la base, suis [le guide de mise à jour](../installation/mise-a-jour.md).

## Structure d’un paquet portable

Un fichier `.nexa` exporté par Studio Web contient `format`, `payload` et `sha256`. Le `payload` est une chaîne JSON contenant `manifest` et `app`. L’empreinte porte sur les octets exacts de cette chaîne. Garde le fichier exporté tel quel entre la validation et l’import.

| Champ du manifeste | Valeurs attendues |
| --- | --- |
| `formatVersion`, `minimumNexaOS` | `1` et `2.1.0` pour v1, `2` et `2.1.1` pour v2. |
| `appId` | Identifiant stable commençant par `studio_`. |
| `name`, `version`, `author` | Métadonnées de la définition. Le nom et la version correspondent à `app.name` et `app.release`. |
| `dependencies`, `platforms` | Tableau de dépendances vide, cible unique `nexa-os`. |

En v2, `app.interfaceV2` décrit l’arborescence. Nexa contrôle aussi les champs, les références et les droits de la définition. L’export serveur `stageNexaPackage` accepte jusqu’à 280 Kio pour un fichier déposé. Le contenu `payload` est limité à 149 Kio. L’import et la publication restent soumis à la validation serveur de la définition.
