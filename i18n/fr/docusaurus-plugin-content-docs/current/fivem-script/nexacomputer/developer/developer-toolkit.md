---
title: "Nexa Developer Toolkit"
---

Le Toolkit crée, vérifie et emballe des **extensions SDK 1**. Une extension contient du code serveur Lua installé par un administrateur. Elle est distincte d'un projet Studio et ne s'installe pas depuis un fichier `.nexa`.

## Préparer l'outil

Il te faut **Node.js 22 ou une version ultérieure**. Si ton paquet contient le dossier « Nexa Developer Toolkit », ouvre-le dans un terminal et lance `node cli.mjs --help`. Depuis le dépôt de développement, le point d’entrée est `tools/nexa-sdk/cli.mjs`. Pour compiler un projet TypeScript ou React, installe les dépendances verrouillées avec `npm ci --prefix deps` dans le Toolkit autonome ou avec `npm ci --prefix web` depuis la racine des sources. Les projets HTML et data n’utilisent pas Vite.

| Modèle | Entrée de travail | Ce qui est fourni |
| --- | --- | --- |
| `html` | `web/src/app.js` | Interface légère : action de test et thème du bureau. |
| `data` | `web/src/app.js` | Interface avec stockage personnel ; notification si demandée. Exige `storage.self`. |
| `typescript` | `web/src/app.ts` | Action typée, contrôle TypeScript strict puis compilation Vite. |
| `react` | `web/src/app.tsx` | Composant React de départ, TypeScript strict et Vite. |

## Commandes

| Commande | Effet |
| --- | --- |
| `create --name … --id … --resource … --author …` | Crée un nouveau projet. Le nom de ressource sert aussi de nom de dossier. Options : `--template` (`html`, `typescript`, `data` ou `react`), `--description`, `--version`, `--capabilities` (séparées par virgules), `--into` (parent existant, non redirigé et distinct de la racine). |
| `build <projet>` | Produit les actifs exécutables sous `web/dist/` et synchronise la déclaration des fichiers utilisés. |
| `validate <projet>` | Vérifie manifeste, chemins, actifs et compatibilité avec la version cible locale. N'exécute pas Lua et n'accorde aucun droit serveur. |
| `preview <projet> [--port 0]` | Ouvre un aperçu de l'interface compilée sur `127.0.0.1`. Stockage, droits, notifications et actions sont simulés. Le port 0 sélectionne un port libre. |
| `package <projet> [--out dossier-existant]` | Produit un ZIP de ressource et son empreinte SHA-256. Un projet ou paquet déjà présent n'est pas écrasé par sa commande de création. |

Le paquet repose sur une liste de fichiers prise en charge par le Toolkit. La détection intégrée de signatures sensibles ne remplace pas une revue du contenu. Inspectez l'archive et le code avant installation. La simulation ne lance pas Lua, n'accède pas à MariaDB et ne valide pas les permissions d'une installation FiveM.
