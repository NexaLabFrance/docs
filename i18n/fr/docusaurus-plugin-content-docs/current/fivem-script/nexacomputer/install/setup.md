---
title: "Nexa Setup"
---
# Nexa Setup

Utilise Node.js 22.12 ou plus récent dans la série 22, ou Node.js 24. Depuis le répertoire où tu as extrait l’archive autorisée :

```powershell
node "Nexa Setup/setup.mjs" --root ./rp_computer
```

Ouvre l’adresse de boucle locale affichée. Avec `--resources` suivi d’un dossier, l’assistant peut repérer les ressources reconnues et leurs manifestes. Il ne démarre pas FiveM et ne certifie pas une dépendance.

| Étape | Manipulation | Attendu |
| --- | --- | --- |
| Bienvenue | Choisis la langue et précise s’il s’agit d’une installation ou d’une mise à jour. | Le plan suit ce périmètre. |
| Framework | Sélectionne le framework réellement utilisé. Pour une mise à jour, compare l’existant. | L’identité est configurée explicitement ; aucune conversion automatique. |
| Dépendances | Vérifie les ressources exigées et les fournisseurs facultatifs selon les modules. | Les absences ou points non vérifiés restent visibles. Un fichier repéré ne prouve pas qu’un fournisseur fonctionne. |
| Base de données | Garde automatique si le plan est neuf, choisis manuel si la base est préparée délibérément, ou conserve le réglage serveur en mise à jour. Importe éventuellement un résumé SQL expurgé. | Le rapport décrit un état observé, pas un diagnostic en direct par Setup. |
| Modules | Relis les fonctionnalités incluses et facultatives. | Une case seule ne met pas en service d’objet physique. |
| Ordinateurs | Prépare un poste fictif et vérifie les collisions d’identifiants. | Proposition d’un poste voulu, sans remplacement des positions existantes. |
| Permissions | Relis rôles et restrictions. Laisse QuickTest sans accès universel. | Aucune attribution automatique d’ACE ou de rôle. |
| Vérification | Relis, exporte, puis fusionne les changements approuvés dans les bons fichiers. | Proposition textuelle, pas un installateur exécutable. |

Pour une mise à jour, charge les fichiers de configuration utiles à la comparaison, puis conserve une sauvegarde appariée. Le Lua est lu comme du texte ; les expressions dynamiques ou ambiguës demandent une relecture manuelle. Setup n’exécute pas Lua, n’écrit pas les fichiers et ne connecte pas le navigateur à MariaDB. Suis la migration réelle dans la console serveur. Ferme l’assistant local avec Ctrl+C.
