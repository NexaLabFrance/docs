---
title: Architecture et protocole
description: Comprends les échanges entre FiveM, la NUI et la base et situe les interfaces d’intégration.
sidebar_position: 1
---

Commence par [une application déclarative](../configuration/applications.md) si tu veux simplement une page ou un formulaire. Utilise le [SDK serveur](./sdk.md) pour afficher ta propre interface ou relier une action à une autre ressource sans modifier le cœur de Nexa.

| Dossier | Responsabilité |
| --- | --- |
| `client/` | Cibles `ox_target`, focus et échanges Lua avec l’interface et le serveur. |
| `server/` | Sessions, adaptateurs RP, autorisations, logique métier et données SQL. |
| `config/` | Postes, permissions, contenus et fonctionnalités activées par ton serveur. |
| `shared/` | Constantes communes dans `protocol.lua` : préfixe `rp_computer:`, version RPC 1 et schéma 14. |
| `sql/` | Création et migrations du schéma, dont la procédure de corbeille. |
| `web/dist/` | Interface compilée intégrée à FiveM. Le source et les scripts de compilation du projet Web sont absents de l’archive. |
| `docs/` | Guides techniques de la ressource, historiques et recette FiveM. `docs/studio-web/` documente aussi le paquet séparé. |
| `examples/` | Exemples de permissions, d’en-têtes d’intégration Web et de page Google Programmable Search. |

## Du clic à la base

Le joueur sélectionne un poste. Le client Lua demande l’ouverture au serveur, qui vérifie le poste, la position, le bucket, l’identité et les droits, puis charge le profil. Le client affiche alors la **NUI**, l’interface Web affichée dans le jeu.

```text
Joueur → cible ox_target → client Lua → serveur Lua → base SQL
NUI ↔ client Lua ↔ serveur Lua ↔ base SQL
```

Une **RPC** est une demande structurée à laquelle le serveur renvoie un résultat. Le callback interne `rpc` de la NUI transmet une enveloppe veillant à la version et à la session. Le serveur valide les champs et les droits à chaque demande. Les réponses tardives d’une ancienne session sont écartées.

```json
{
  "v": 1,
  "requestId": "exemple-1",
  "sessionId": "identifiant-de-session",
  "method": "browser.navigate",
  "payload": { "address": "rp://mairie" }
}
```

Le contrat renvoie `requestId` avec `ok` et `data`, ou un `code` et éventuellement `details`. Les listes paginées renvoient `items` et éventuellement `nextCursor`. Les noms ci-dessous servent à lire le code et à diagnostiquer la NUI.

| Élément interne | Rôle |
| --- | --- |
| `rp_computer:open` et `rp_computer:openResult` | Demande d’ouverture du poste et réponse corrélée. |
| `rp_computer:rpc` et `rp_computer:result` | Transport client/serveur des opérations de session. |
| `rp_computer:release` et `rp_computer:closed` | Libération et fermeture d’une session. |
| `preferences.save`, `browser.navigate`, `documents.save` | Exemples de méthodes du bureau. `documents.save` exige aussi la version du document utilisée pour l’édition. |
| `apps.open`, `apps.invoke`, `apps.close` | Gestion interne de l’instance d’une application SDK. |
| `studio.webPreview`, `studio.webConfirm` | Validation administrateur d’un paquet portable et confirmation en brouillon. |

:::note[Point d’intégration]
Le transport NUI et les événements de session appartiennent au bureau. Pour une ressource tierce, passe par les exports serveur et le pont SDK documentés, ou par le dépôt de paquets Studio.
:::
