---
title: "Créer une première extension SDK"
---

Dans ce guide, tu vas créer un convertisseur de mètres en kilomètres, puis vérifier séparément le stockage personnel. Le résultat du calcul ne contient aucune donnée du personnage. Travaille dans un dossier de développement. Avec le Toolkit autonome, utilise son chemin vers `cli.mjs` ; depuis les sources, passe par `tools/nexa-sdk/cli.mjs`.

## 1. Générer et compiler

```sh
node cli.mjs create --name "Convertisseur RP" --id rp_distance --resource rp_distance --author "Ton équipe" --template html --capabilities storage.self
node cli.mjs build ./rp_distance
node cli.mjs validate ./rp_distance
node --test ./rp_distance/project.test.mjs
```

Le modèle HTML donne une page compilable et une action d'exemple. L'option `--capabilities storage.self` ajoute aussi le champ et les boutons de stockage à l'interface générée. Le projet est un dossier de ressource ; ce n’est pas un export `.nexa`.

## 2. Ajouter la conversion

Dans `rp_distance/server.lua`, à l'intérieur de la fonction d'enregistrement et **après** la réussite de `RegisterApp`, ajoutez :

```lua
local result = exports['nexa-computer']:RegisterAppAction('rp_distance', 'kilometers', {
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

Ajoute ce bouton avant l’élément `output` de `rp_distance/web/src/index.html` :

```html
<button id="convert-distance" type="button">Convertir 2 500 m</button>
```

Ajoute le gestionnaire à la fin de `rp_distance/web/src/app.js`, dans le même module que le pont `sdk` déjà généré. Garde l’initialisation de l’origine et du thème.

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

Ajoute cette entrée au bloc `actions` de `nexa.preview.json` et conserve les entrées existantes :

```json
"kilometers": { "response": { "accepted": true, "value": 2.5 } }
```

Recompile le projet avec `node cli.mjs build ./rp_distance`, puis vérifie-le et lance `node cli.mjs preview ./rp_distance`. Le bouton doit afficher **2.5 km**. Tu auras ainsi vérifié le lien entre l’interface et la réponse fictive, pas le calcul Lua. Ferme l’aperçu et crée le ZIP avec `node cli.mjs package ./rp_distance`.

## 4. Autoriser et vérifier sur un serveur de recette

1. Inspectez le ZIP et comparez son SHA-256. Extrayez la ressource `rp_distance` sur un serveur de recette seulement, puis ajoutez `Config.AllowedAppResources['rp_distance'] = true` à la configuration serveur de NexaComputer. L'extrait `config.example.lua` ne s'exécute pas de lui-même.
2. Démarre cette ressource après `nexa-computer`. Dans Extensions, l’administrateur vérifie le manifeste, active l’application et lui accorde `storage.self`. L’application doit aussi être activée pour le Store et le poste concernés.
3. Vérifie que le résultat affiché est **2.5 km**, puis enregistre et relis une valeur fictive. Connecte-toi avec un autre personnage pour confirmer que cette valeur n’apparaît pas dans son stockage.
4. Révoque `storage.self`. L’instance ouverte peut être invalidée ; rouvre l’application au besoin et vérifie que le stockage est refusé. Si le résultat d’une écriture est incertain, ne laisse pas le navigateur la renvoyer automatiquement.

L’aperçu local ne remplace jamais cette recette. Ne communiquez ni identifiants réels ni contenu du stockage dans un rapport de bug.
