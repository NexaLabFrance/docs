---
title: "Créer une première extension SDK"
---

Créez un convertisseur de mètres en kilomètres et vérifiez le stockage personnel séparément. Le résultat de la conversion ne contient aucune donnée du personnage. Travaillez dans un dossier de développement, avec le chemin du Toolkit autonome ; depuis les sources, remplacez `cli.mjs` par `tools/nexa-sdk/cli.mjs`.

## 1. Générer et compiler

```sh
node cli.mjs create --name "Convertisseur RP" --id rp_distance --resource rp_distance --author "Votre équipe" --template html --capabilities storage.self
node cli.mjs build ./rp_distance
node cli.mjs validate ./rp_distance
node --test ./rp_distance/project.test.mjs
```

Le modèle HTML donne une page compilable et une action d'exemple. L'option `--capabilities storage.self` ajoute aussi le champ et les boutons de stockage à l'interface générée. Le projet est un dossier de ressource ; ce n’est pas un export `.nexa`.

## 2. Ajouter la conversion

Dans `rp_distance/server.lua`, à l'intérieur de la fonction d'enregistrement et **après** la réussite de `RegisterApp`, ajoutez :

```lua
local result = exports['rp_computer']:RegisterAppAction('rp_distance', 'kilometers', {
    meters = { type = 'number', required = true }
}, function(_, input)
    if input.meters < 0 or input.meters > 1000000 then
        return { accepted = false }
    end
    return { accepted = true, value = input.meters / 1000 }
end)
if not result.ok then
    print('[rp_distance] Action indisponible : ' .. tostring(result.code))
end
```

Ajoutez ce bouton avant l'élément `output` de `rp_distance/web/src/index.html` :

```html
<button id="convert-distance" type="button">Convertir 2 500 m</button>
```

Ajoutez le gestionnaire à la fin de `rp_distance/web/src/app.js`, dans le même module que le pont `sdk` déjà généré. Conservez l’initialisation de l’origine et du thème.

```js
document.getElementById('convert-distance').addEventListener('click', async () => {
  const output = document.getElementById('status')
  try {
    await sdk.ready
    const reply = await sdk.call('kilometers', { meters: 2500 })
    output.value = reply.accepted ? reply.value + ' km' : 'Distance hors plage.'
  } catch {
    output.value = 'Conversion indisponible.'
  }
})
```

## 3. Essayer localement

Ajoutez au bloc `actions` de `nexa.preview.json` cette entrée, en conservant les autres :

```json
"kilometers": { "response": { "accepted": true, "value": 2.5 } }
```

Recompilez avec `node cli.mjs build ./rp_distance`, validez, puis lancez `node cli.mjs preview ./rp_distance`. Le bouton doit afficher **2.5 km**. Ce résultat valide le câblage de l'interface et la réponse fictive, **pas** le calcul Lua. Arrêtez l'aperçu et générez le ZIP avec `node cli.mjs package ./rp_distance`.

## 4. Autoriser et vérifier sur un serveur de recette

1. Inspectez le ZIP et comparez son SHA-256. Extrayez la ressource `rp_distance` sur un serveur de recette seulement, puis ajoutez `Config.AllowedAppResources['rp_distance'] = true` à la configuration serveur de NexaComputer. L'extrait `config.example.lua` ne s'exécute pas de lui-même.
2. Démarrez cette ressource après `rp_computer`. Dans Extensions, l’administrateur contrôle le manifeste, active l’application et accorde `storage.self`. Activez ensuite l’application selon les règles Store et poste de votre installation.
3. Vérifiez le résultat **2.5 km** et l’enregistrement puis la relecture d’une valeur fictive dans l’interface générée. Avec un autre personnage, vérifiez que cette valeur n’est pas visible.
4. Révoquez `storage.self`. Une instance ouverte peut être invalidée. Rouvrez l’application si nécessaire et vérifiez que l’accès au stockage est refusé. Ne laissez pas le navigateur réessayer automatiquement une écriture dont le résultat est inconnu.

L’aperçu local ne remplace jamais cette recette. Ne communiquez ni identifiants réels ni contenu du stockage dans un rapport de bug.
