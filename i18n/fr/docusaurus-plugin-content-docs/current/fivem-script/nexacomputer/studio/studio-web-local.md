---
title: "Lancer Studio Web en local"
---
# Lancer Studio Web en local

## Sur ton PC Windows

1. Extrais le dossier **Nexa Studio Web** en entier depuis le ZIP FiveM, en dehors de `resources`, avec son sous-dossier `web`.
2. Installe Node.js **22.12 ou ultérieur dans la branche 22**, ou **24**. Une autre branche ne satisfait pas le contrôle du lanceur.
3. Double-clique sur `Lancer-Nexa-Studio-Web.bat`. Si le navigateur ne s’ouvre pas, utilise `http://127.0.0.1:4173/studio-web.html`. Le serveur local n’écoute que sur ton PC et n’a besoin ni de FiveM, ni de MariaDB, ni d’un compte.
4. Si le port est occupé, ferme uniquement ton ancien lanceur Studio ou, depuis le dossier extrait, lance `node studio-serve.mjs 4174 web`. Ferme le lanceur quand tu n’en as plus besoin.

Les projets sont enregistrés dans **IndexedDB**, dans le profil du navigateur et pour cette origine (protocole, hôte, port). Passer de `127.0.0.1` à `localhost`, changer de port ou utiliser un autre profil peut afficher un espace vide sans avoir supprimé tes projets. Reviens à l’origine précédente et exporte tes projets avant de changer d’adresse, de vider les données du navigateur ou de déplacer ton travail.
