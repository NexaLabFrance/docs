---
title: Frameworks, accès et bureau
description: Relie tes personnages à Nexa et règle les autorisations ou les préférences initiales du bureau.
sidebar_position: 2
---

## Choisir le framework

Dans `config/server.lua`, sélectionne une seule valeur, puis redémarre la ressource. Le serveur cherche le personnage chargé dans le framework choisi.

| Mode | Exemple Lua | Ressource et identité |
| --- | --- | --- |
| ESX Legacy, valeur livrée | `Config.Framework = 'esx'` | `es_extended`. Nexa utilise l’identifiant ESX complet, préfixe de personnage compris. |
| QBCore | `Config.Framework = 'qbcore'` | `qb-core`. Nexa utilise le `citizenid` du personnage. |
| Qbox | `Config.Framework = 'qbox'` | `qbx_core`. Nexa utilise le `citizenid` et tient aussi compte des métiers secondaires disponibles dans les données du joueur. |
| Standalone | `Config.Framework = 'standalone'` | Nexa utilise l’identifiant FiveM de type `license` et le nom du joueur. Les règles de métier et de grade n’y donnent aucun accès. Utilise des règles publiques ou ACE. |

Le profil SQL est rattaché à la paire framework et identifiant. Un changement de framework ou d’identifiant peut ouvrir un nouveau profil et laisser l’ancien en base. Prépare toute migration d’identité sur une copie de la base.

## Règles d’accès {/* #regles-dacces */}

Une règle est une table Lua. Place-la dans `access` pour un poste ou sous l’ID d’une application dans `Config.AppAccess` ou `station.appAccess`.

```lua
access = { type = 'public' }
access = { type = 'job', name = 'mairie', minGrade = 2 }
access = { type = 'ace', object = 'rpcomputer.admin' }
```

| Champ | Type et défaut | Effet |
| --- | --- | --- |
| `type` | Texte requis | `public` pour tout personnage admis sur le poste, `job` pour un métier, `ace` pour un droit FiveM. |
| `name` | Texte requis pour `job` | Nom technique du métier tel que le framework le renvoie. |
| `minGrade` | Entier facultatif, `0` | Grade minimum inclus. |
| `onDuty` | Booléen facultatif, sans exigence si absent | `true` exige un métier déclaré en service par le framework. Teste le comportement avec tes données. Un métier secondaire Qbox lu depuis la liste des grades n’est pas marqué en service. |
| `object` | Texte requis pour `ace` | Nom exact du droit FiveM, par exemple `rpcomputer.admin`. |

Pour autoriser Courrier à la mairie sur tous les postes, écris dans `config/server.lua` :

```lua
Config.AppAccess = {
    mail = { type = 'job', name = 'mairie' }
}
```

Tu peux ensuite ajouter sur un poste `appAccess = { mail = { type = 'job', name = 'mairie', minGrade = 2 } }`. Le serveur exige les deux règles. Un joueur peut donc ouvrir un poste public sans voir Courrier. Les applications gérées peuvent aussi exiger une organisation ou une règle de visibilité. L’installation dans le Store conserve tous ces contrôles. Les entrées système `admin` et `desktop_settings` ont un traitement propre dans le catalogue.

## Personnaliser Config.Desktop

Dans `config/server.lua`, modifie les entrées de `Config.Desktop`, puis redémarre Nexa. Les valeurs de `defaults` servent de base. Une préférence enregistrée par un personnage prend le dessus sur le champ correspondant.

| Champ | Type | Valeur livrée | Exemple d’utilisation |
| --- | --- | --- | --- |
| `name` | Texte | `Nexa` | Affiche le nom de ta ville sur le bureau. |
| `defaults.theme` | Texte | `light` | Choisis `dark` pour un rendu sombre initial. |
| `defaults.accent` | Texte hexadécimal | `#6d58b5` | Accorde les sélections et accents aux couleurs du serveur. |
| `defaults.scale` | Entier, % | `100` | Agrandis légèrement l’interface si la lecture est difficile. |
| `defaults.wallpaper` | ID de fond | `paper` | Utilise un fond connu de l’interface, par exemple le fond livré `paper`. |
| `defaults.opaque` | Booléen | `false` | Active un rendu opaque avec `true`. |
| `defaults.pins` | Liste d’ID | `browser`, `mail`, `documents`, `desktop_settings` | Place les outils utiles en accès rapide. Épingler une app ne l’autorise pas. |
| `lockScreen.enabled` | Booléen | `true` | Affiche l’écran de connexion initial et autorise la déconnexion vers cet écran. |
| `lockScreen.automaticTyping` | Booléen | `true` | Active l’effet de saisie automatique pendant la transition. |
| `lockScreen.showTime`, `showDate` | Booléens | `true`, `true` | Affichent l’heure et la date. |
| `lockScreen.welcome` | Texte | `Bienvenue, {prenom}` | Personnalise l’accueil. `{prenom}` insère le prénom affiché. |
| `lockScreen.idleSeconds` | Nombre, secondes | `0` | À zéro, le verrouillage automatique est désactivé. Essaie `120` pour verrouiller après deux minutes sans interaction. |
| `lockScreen.durations` | Table, millisecondes | `wake=350`, `identify=400`, `typing=650`, `verify=300`, `unlock=500`, `reveal=400` | Ajuste la durée du réveil, de l’identification, de la saisie, de la vérification, du déverrouillage et de l’apparition du bureau. |

Le verrouillage d’interface est distinct de l’expiration de session serveur définie dans [`Config.Limits`](./applications.md#limites). Teste les deux délais si tu les modifies.
