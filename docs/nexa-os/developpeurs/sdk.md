---
title: Créer une application avec le SDK
description: Enregistre une ressource FiveM, expose une action validée et connecte son interface au bureau.
sidebar_position: 2
---

Le SDK est le contrat entre une ressource FiveM autorisée et Nexa OS. Une application SDK fournit sa propre interface Web et des actions serveur. Pour des pages et formulaires sans code, utilise [Nexa Studio](../studio/premiere-application.md).

:::note[Exemple à créer]
La ressource `rp_computer_announcements` mentionnée dans le README et son fichier `sdk.js` sont absents de l’archive. Le tutoriel ci-dessous propose une ressource minimale à créer, à vérifier sur ton serveur FiveM de recette.
:::

## 1. Déclarer la ressource

Crée un dossier frère `nexa_municipal` dans les ressources et ajoute les fichiers ci-dessous. Ajoute aussi une petite image `icon.png` de ton choix dans ce dossier.

**`fxmanifest.lua`**

```lua
fx_version 'cerulean'
game 'gta5'
version '1.0.0'

dependency 'rp_computer'
server_script 'server.lua'
files { 'index.html', 'app.js', 'icon.png' }
```

Dans la table existante `Config.AllowedAppResources` de `config/server.lua`, ajoute `nexa_municipal = true`. Dans `config/stations.lua`, ajoute `bulletin` à la liste `apps` du poste de recette.

**`server.lua`**

```lua
local registration = exports.rp_computer:RegisterApp({
    id = 'bulletin',
    labels = { fr = 'Bulletin municipal', en = 'Municipal bulletin' },
    version = '1.0.0',
    apiVersion = 1,
    entry = 'index.html',
    icon = 'icon.png',
    capabilities = {}
})

if not registration.ok then
    print(('Enregistrement du bulletin refusé (%s)'):format(registration.code))
    return
end

local action = exports.rp_computer:RegisterAppAction('bulletin', 'read', {}, function(context, input)
    -- Nexa a validé le poste et le personnage de cette instance.
    -- Vérifie aussi les droits métier de toute ressource que tu appelles ici.
    return { title = 'Permanence de la mairie le vendredi' }
end)

if not action.ok then
    exports.rp_computer:UnregisterApp('bulletin')
    print(('Action du bulletin refusée (%s)'):format(action.code))
end
```

## 2. Connecter l’interface

Le bureau intègre l’application dans un cadre. Adresse les messages à l’origine du bureau et vérifie l’origine et la fenêtre des réponses.

**`index.html`**

```html
<!doctype html>
<html lang="fr">
  <meta charset="utf-8">
  <title>Bulletin municipal</title>
  <main>
    <h1>Bulletin municipal</h1>
    <p id="bulletin" role="status">Chargement…</p>
  </main>
  <script src="app.js" defer></script>
</html>
```

**`app.js`**

```javascript
const desktopOrigin = 'https://cfx-nui-rp_computer';
const output = document.querySelector('#bulletin');
const requestId = 'lire-bulletin';
let instanceId;

window.addEventListener('message', ({origin, source, data}) => {
  if (origin !== desktopOrigin || source !== window.parent || !data) return;

  if (data.type === 'desktop:init' && data.apiVersion === 1 && !instanceId) {
    instanceId = data.instanceId;
    window.parent.postMessage({
      type: 'app:request',
      instanceId,
      requestId,
      action: 'read',
      input: {},
    }, desktopOrigin);
  }

  if (data.type === 'desktop:response' &&
      data.instanceId === instanceId && data.requestId === requestId) {
    output.textContent = data.ok ? data.data.title : 'Bulletin indisponible.';
  }
});

window.parent.postMessage({type: 'app:ready'}, desktopOrigin);
```

## 3. Ouvrir et vérifier

Dans `server.cfg`, mets `ensure nexa_municipal` après `ensure rp_computer`. Redémarre Nexa après avoir modifié sa configuration, puis démarre ou redémarre la ressource d’application pour enregistrer son catalogue. Ouvre le poste et lance **Bulletin municipal** depuis **Démarrer**. Vérifie que le titre renvoyé apparaît, que le module est absent sur un poste non autorisé et que l’arrêt de la ressource rend l’application indisponible.

## Exports serveur

| Export | Utilisation |
| --- | --- |
| `RegisterApp(spec)` | Enregistre l’ID, les libellés `fr` et `en`, la version, `apiVersion = 1`, les chemins HTML et icône et les capacités demandées. |
| `RegisterAppAction(appId, action, inputSchema, handler)` | Enregistre une action pour une app de la ressource appelante. Le gestionnaire reçoit `{profileId, stationId}` et l’entrée validée. |
| `UnregisterApp(appId)` | Retire l’entrée de la ressource propriétaire. Un arrêt de cette ressource révoque aussi son enregistrement. |
| `stageNexaPackage(raw)` | Dépose en attente le contenu exact d’`application.nexa` d’une ressource de paquet autorisée. Voir [le flux Studio Web](../studio/studio-web.md#importer-puis-publier). |

Les exports renvoient `ok` et `data`, ou un `code` d’erreur. Les clés d’applications, d’actions et de champs comportent 3 à 32 caractères, commencent par une lettre minuscule et acceptent ensuite lettres minuscules, chiffres et tirets bas. Les chemins sont relatifs à la ressource et les fichiers doivent être présents.

Définis le schéma par clé d’entrée. Par exemple, `{ secteur = { type = 'choice', options = {'accueil', 'archives'} } }` limite le choix à deux valeurs. Les autres types SDK sont `string`, `number`, `boolean` et `date`. Un champ est obligatoire par défaut. Utilise `required = false` pour le rendre facultatif et `maxLength` pour borner une chaîne. Le résultat d’une action doit tenir dans 32 Kio de JSON. Vérifie les droits métier de toute opération externe dans le gestionnaire côté serveur, avant d’enregistrer un changement.

| Capacité | Actions du pont | Portée |
| --- | --- | --- |
| `storage.self` | `storage.get` avec `{key}` et `storage.set` avec `{key, value}` | Stockage du personnage pour cette app, jusqu’à 64 clés avec 4 Kio de JSON par valeur. |
| `notifications.self` | `notifications.send` avec `{title}` | Notification destinée au personnage de l’instance. |

Le pont envoie le thème actuel dans `desktop:init`, puis des messages `desktop:theme` à l’instance si le thème change. Vérifie l’origine et l’instance avant d’appliquer ces valeurs à tes styles.
