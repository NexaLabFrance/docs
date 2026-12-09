---
title: Applications et paramètres avancés
description: Déclare une fiche, un annuaire ou un formulaire et consulte les paramètres serveur et leurs valeurs livrées.
sidebar_position: 5
---

## Trouver le fichier à modifier

Tous ces fichiers sont dans `config/`. Redémarre Nexa après une modification locale. Si l’administration a déjà enregistré une valeur en base, [vérifie la priorité des réglages](../administration/gestion.md#priorite-des-reglages).

| Fichier | Ce que tu y règles |
| --- | --- |
| [`stations.lua`](./ordinateurs.md) | Coordonnées, cibles, accès et catalogue des postes. |
| [`server.lua`](./frameworks.md) | Framework, rôles, bureau, courrier, navigateur et limites serveur. |
| `content.lua` | Pages RP, modèles de documents et applications déclaratives. |
| [`platform.lua`](./navigation.md#configurer-fouine) | Modules, versions et fournisseurs Fouine. |
| [`quick-test.lua`](../installation/installation-rapide.mdx#tester-avec-f7-ou-nexa) | Raccourci et commande facultatifs pour la recette. |

## Ajouter une application déclarative

Dans `config/content.lua`, ajoute une entrée à `Config.Applications`, puis redémarre. La table livrée contient l’annuaire `infos_services` et la fiche `infos_pratiques`. Utilise un ID unique, distinct des applications natives. La publication et la présence sur un poste restent soumises aux règles d’accès.

| Modèle | Usage | Données |
| --- | --- | --- |
| `page` | Présenter les horaires d’un commerce. | Texte `body`. |
| `directory` | Réunir des contacts municipaux. | `entries`, liste de tables `{ label = 'Accueil', detail = 'accueil@ville.rp' }`. |
| `form` | Recevoir des demandes simples. | `fields`, liste de champs. `viewers` décrit les règles métier ou ACE pouvant lire les réponses. |

```lua
demande_visite = {
    name = 'Demander une visite',
    icon = 'form',
    model = 'form',
    body = 'Indique le motif de ta demande.',
    fields = {
        { key = 'motif', label = 'Motif de la visite', type = 'string', required = true, maxLength = 200 }
    },
    viewers = { { type = 'job', name = 'mairie', minGrade = 2 } },
    stations = { 'mairie_accueil', 'mairie_equipe' },
    published = true
},
```

| Champs | Type et défaut | Exemple ou contrainte |
| --- | --- | --- |
| `name`, `icon`, `model` | Textes requis | Icônes de la déclaration simple : `compass`, `mail`, `files`, `directory`, `building`, `form`, `bell`. |
| `body` | Texte, vide si absent | Présente l’application en quelques phrases. |
| `entries`, `fields`, `viewers` | Listes, vides si absentes | Un formulaire requiert des champs. Une liste de responsables vide ne donne aucun droit de lire les réponses à des agents. |
| `fields[].key`, `label`, `type` | Textes requis | Clé stable, libellé et type `string`, `number` ou `choice` pour ce modèle. |
| `fields[].required`, `maxLength`, `options` | Booléen, nombre ou liste | Champ requis par défaut. Texte limité à 250 caractères par défaut. Fourni pour `choice`, `options` énumère les choix. |
| `stations`, `published` | Liste et booléen requis | Indique les postes autorisés et active la publication. |
| `access`, `organizationId` | Règle et identifiant facultatifs | Dans une définition gérée, limitent l’accès au public prévu ou à une organisation. |
| `installable` | Booléen facultatif, actif si `true` | Soumet l’ouverture à une installation par personnage. |
| `description`, `release`, `category`, `color` | Textes facultatifs | Complètent la fiche. Exemple de version `1.0.0`, catégorie `services`, couleur `#6d58b5`. |

Pour des pages multiples, des collections et des statuts, utilise [Nexa Studio](../studio/premiere-application.md). Une version gérée enregistrée dans **Administration** a priorité sur la définition Lua du même ID.

## Référence des autres réglages

| Fichier et paramètre | Type | Valeur livrée | Usage |
| --- | --- | --- | --- |
| `server.lua` · `Config.AppAccess` | Table ID → règle | `{}` | Ajoute une règle globale, par exemple pour Courrier. |
| `server.lua` · `Config.StoreOptional` | Table ID → booléen | `{}` | Avec `{ browser = true }`, un poste peut proposer Navigateur comme installation individuelle s’il y est déjà autorisé. Les applications système gardent leur fonctionnement. |
| `server.lua` · `Config.DocumentJobAccess` | Table métier → grade | Absente | `{ mairie = 2 }` limite les partages métier à la mairie et impose son seuil. Sans table, les métiers restent utilisables. |
| `content.lua` · `Config.DocumentTemplates` | Liste de modèles | Un modèle `demande` | Ajoute un `id`, un `title` et des `lines` pour préremplir un nouveau document. |
| `server.lua` · `Config.Retired` | Table de tables ID → booléen | Voir ci-dessous | Masque des intégrations retirées tout en conservant les lignes existantes en base. |
| `server.lua` · `Config.LogLevel` | Texte | `info` | Passe à `debug` pour lire davantage de diagnostics disponibles, ou à `warning` ou `error` pour réduire le volume. |
| `server.lua` · `Config.AllowedAppResources` | Table nom → booléen | `rp_computer_announcements = true` | Autorise les ressources faisant appel au SDK serveur. L’exemple SDK lui-même est absent de cette archive. |
| `server.lua` · `Config.StudioWebPackageResources` | Table nom → booléen | `{}` | Autorise le dépôt de paquets par des ressources nommées précisément. |
| `platform.lua` · `Config.Modules` | Table ID → manifeste | `infos_municipales` | Rend une application déclarative activable par le gestionnaire d’extensions. |
| `platform.lua` · `Config.Releases` | Table ID → entrée | `{}` | Affiche un catalogue de versions renseigné par ton équipe. Aucun fichier n’est téléchargé. |

Voici les intégrations masquées par la valeur livrée de `Config.Retired`.

- `stations` masque `police_accueil`.
- `policies`, `pages` et `services` masquent `police`.
- `apps` masque `bspp`, `police`, `police_nationale`, `douane`, `gendarmerie` et `gendarmerie_nationale`.
- `templates` masque `intervention`.

## Limites {/* #limites */}

Les entrées de `Config.Limits` dans `config/server.lua` sont numériques. Un Kio vaut 1 024 octets. Les longueurs des champs de texte sont contrôlées en caractères et les budgets de requête ou de document concernent la taille des données.

| Champ | Valeur livrée et unité | Rôle |
| --- | --- | --- |
| `requestBytes` | 300 Kio | Budget de données d’une requête RPC. |
| `idleSeconds` | 300 secondes | Expiration pour inactivité serveur. |
| `requestsPerTenSeconds` | 65 requêtes / 10 s | Limite de fréquence de la session côté serveur. |
| `mailPerMinute` | 10 envois / minute | Limite de débit du courrier. |
| `recipients` | 20 destinataires | Total des champs À, Cc et Cci. |
| `attachments` | 5 pièces | Nombre de pièces jointes par courrier. |
| `subject` | 140 caractères | Longueur du sujet. |
| `body` | 12 000 caractères | Longueur du corps du message. |
| `tabs` | 8 onglets | Limite d’onglets du navigateur. |
| `bookmarks` | 100 favoris | Nombre de favoris de navigation conservés. |
| `history` | 200 entrées | Nombre d’entrées d’historique de navigation. |
| `historyDays` | 30 jours | Âge de l’historique de navigation. |
| `documentBytes` | 256 Kio | Taille maximale du contenu structuré d’un document. |
| `windows` | 18 fenêtres | Limite de fenêtres simultanées. |
| `notificationDays` | 90 jours | Conservation des notifications et de l’historique de session. |
| `noteLength` | 12 000 caractères | Longueur maximale du corps d’une note. |
| `searchResults` | 20 résultats | Plafond de la recherche universelle par réponse. |
| `studioBytes` | 150 Kio | Budget de définition d’un projet Studio. |

Ajuste les valeurs en fonction d’un besoin concret. Par exemple, réduis `mailPerMinute` si les envois répétés gênent le jeu, puis compare le résultat sur un serveur de recette. Une hausse de `documentBytes` reste contrainte par le budget de requête et les autres contrôles serveur.
