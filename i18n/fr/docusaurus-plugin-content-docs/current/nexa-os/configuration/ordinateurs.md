---
title: Créer des ordinateurs
description: Place des postes physiques, choisis leurs cibles et personnalise les applications et accès de chaque poste.
sidebar_position: 1
---

Dans `config/stations.lua`, ajoute une entrée à `Config.Stations` par poste. Donne à chaque entrée un identifiant unique de 3 à 32 caractères. Commence par une lettre minuscule et utilise ensuite des lettres minuscules, des chiffres ou des tirets bas. Garde cet identifiant stable. Une application, un raccourci de test ou un réglage d’administration peut y faire référence.

## Un poste public à l’accueil

```lua
-- Entrée à ajouter dans Config.Stations.
mairie_accueil = {
    label = 'Accueil de la mairie',
    enabled = true,
    coords = vector3(215.76, -810.12, 30.73),
    heading = 90.0,
    target = { type = 'zone', radius = 0.8 },
    bucket = 0,
    openDistance = 2.0,
    useDistance = 3.0,
    exclusive = false,
    access = { type = 'public' },
    apps = { 'browser', 'mail', 'documents', 'directory' },
    browserProfile = 'public'
},
```

| Champ dans `config/stations.lua` | Type | Exemple livré pour `mairie_accueil` | Comment l’utiliser |
| --- | --- | --- | --- |
| Clé du poste | Texte | `mairie_accueil` | Référence le poste, par exemple dans une publication Studio. |
| `label` | Texte | Accueil de la mairie | Nom affiché en jeu, jusqu’à 150 caractères. |
| `enabled` | Booléen | `true` | Passe à `false` pour fermer un poste temporairement. |
| `coords` | `vector3` | `215.76, -810.12, 30.73` | Position X, Y, Z. Le dernier nombre correspond à la hauteur. |
| `heading` | Nombre | `90.0` | Orientation en degrés des objets créés. Essaie un quart de tour de 90 degrés. |
| `target.type` | Texte | `zone` | Choisis `zone`, `local` ou `network`. |
| `target.radius` | Nombre, mètres | `0.8` | Rayon de la zone. Il doit être supérieur à 0 et inférieur ou égal à 10. |
| `target.model` | Texte | Absent pour la zone | Nom GTA du modèle pour un objet. L’autre poste livré utilise `prop_laptop_01a`. |
| `target.offsetZ` | Nombre, mètres | Absent, décalage 0 | Déplace verticalement l’objet. Le portable livré utilise `-0.75`. |
| `bucket` | Entier de 0 à 65535 | `0` | Instance OneSync à laquelle le joueur doit appartenir. |
| `openDistance` | Nombre, mètres | `2.0` | Distance maximale d’ouverture. Elle doit être strictement positive. |
| `useDistance` | Nombre, mètres | `3.0` | Distance maximale pendant l’utilisation. Elle doit être au moins égale à `openDistance` et au plus égale à 30. |
| `exclusive` | Booléen | `false` | Passe à `true` pour réserver ce poste à une session à la fois. |
| `access` | Règle | `{ type = 'public' }` | Contrôle l’ouverture du poste. Voir [règles d’accès](./frameworks.md#regles-dacces). |
| `apps` | Liste d’identifiants | `browser`, `mail`, `documents`, `directory` | Catalogue local des applications de base et SDK. |
| `appAccess` | Table ID → règle | Absent | Ajoute une condition sur une application du poste. |
| `managedApps` | Table ID → booléen | Absent | Force l’autorisation ou le retrait d’une application déclarative sur ce poste, sous réserve de sa publication et des autres droits. |
| `browserProfile` | Texte | `public` | Choisit un profil défini dans [`Config.Browser.Profiles`](./navigation.md). |

## Choisir une cible et la placer

| Type | À utiliser quand… | Réglage |
| --- | --- | --- |
| `zone` | Le décor contient déjà un ordinateur ou tu veux cibler un guichet. Aucun objet n’est créé. | `target = { type = 'zone', radius = 0.8 }` |
| `local` | Tu veux un objet d’affichage créé côté client, par exemple un portable sur une table. | `target = { type = 'local', model = 'prop_laptop_01a', offsetZ = -0.75 }` |
| `network` | Tu veux un objet réseau créé et placé côté serveur dans le bucket du poste. | `target = { type = 'network', model = 'prop_laptop_01a', offsetZ = -0.75 }` |

1. En jeu, place-toi à l’emplacement choisi et relève X, Y, Z avec l’outil de coordonnées de ton serveur. Si tu as déjà une ressource client de développement, `GetEntityCoords(PlayerPedId())` donne la position et `GetEntityHeading(PlayerPedId())` l’orientation. Nexa ne fournit pas de commande de relevé.
2. Reporte la position dans `coords`, puis choisis un modèle GTA présent sur ton serveur pour un objet. Ajuste `heading` pour orienter l’écran vers le joueur et `offsetZ` par petits pas pour aligner l’objet sur son support.
3. Redémarre Nexa et teste l’ouverture et l’éloignement. Une marge entre les deux distances évite d’interrompre la session au premier pas. Pour un objet réseau, la vérification serveur utilise la position de l’objet créé.
4. Si le poste est dans un intérieur instancié, demande à la ressource qui gère l’instance le numéro du bucket et reporte-le dans `bucket`. Deux joueurs au même endroit peuvent se trouver dans des buckets différents. Teste avec un joueur dans chaque instance.

## Adapter le poste à un scénario RP

Copie l’entrée complète, change son identifiant, son libellé et ses coordonnées, puis ajuste les champs suivants. Les métiers ci-dessous sont fictifs.

| Scénario | Champs à modifier |
| --- | --- |
| Accueil public | Garde `access = { type = 'public' }` et ajoute uniquement les applications utiles au guichet. |
| Personnel municipal | `access = { type = 'job', name = 'mairie' }` et `browserProfile = 'equipe'`. |
| Direction | `access = { type = 'job', name = 'mairie', minGrade = 3 }` et `exclusive = true`. Tous les grades au moins égaux à 3 passent la règle. |
| Portable sur un bureau | Utilise la cible `local` du tableau. Règle la hauteur et l’orientation en jeu. |
| Borne d’information | `apps = { 'browser', 'directory' }` et, pour une fiche publiée, `managedApps = { infos_pratiques = true }`. Les applications système suivent leurs propres règles. |

:::note[Réglages enregistrés]
L’archive livre `mairie_equipe` comme poste **public**, malgré son nom. Pour le réserver au personnel, change sa règle et vérifie aussi la règle effective dans **Administration**. Les modifications de poste enregistrées en base peuvent prendre le dessus sur les champs correspondants du fichier.
:::
