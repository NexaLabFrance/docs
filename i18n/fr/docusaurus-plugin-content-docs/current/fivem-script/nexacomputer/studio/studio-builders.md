---
title: Construire une application dans Nexa Studio
---

Studio sépare la présentation, les données, les actions et les autorisations. Commence par un projet fictif, puis vérifie chaque couche avant d’importer une définition sur un serveur.

| Éditeur | Ce que tu configures |
|---|---|
| **Interface** | Pages et arborescence, conteneurs, texte, boutons, formulaires, tableaux et graphiques. Sélectionne un bloc pour régler son style et sa source dans l’inspecteur. Un tableau de texte n’est pas un tableau connecté aux données. |
| **Données** | Tables et champs typés, contraintes, relations, vues et requêtes déclaratives. Choisis la vue à laquelle relier un composant ; un projet historique peut conserver son modèle classique. |
| **Workflows** | Circuit classique ou graphe visuel : déclencheur, variables, conditions, actions et branches d’erreur. Le graphe ne reçoit pas de code libre ni de SQL arbitraire. |
| **Permissions** | Rôles, règles d’accès à l’application, pages, composants et opérations autorisées sur les données. Le serveur vérifie aussi le poste, le personnage, l’installation et la portée des données. |

## Séparer présentation et données

Dans **Données**, crée une table et au moins une vue. Dans **Interface**, ajoute un formulaire et un tableau lié à la vue. Choisis la table et les champs dans l’inspecteur. Teste avec des données fictives. Si tu réutilises la même carte sur plusieurs pages, utilise un composant synchronisé. Une modification de sa définition partagée peut se propager aux instances : prévisualise chaque instance et ses surcharges avant de publier.

Dans **Données → Requêtes relationnelles**, choisis une table de départ, des champs directs ou liés, des filtres, tris et mesures. Les résultats d’un lien multiple sont traités comme plusieurs valeurs ou comme un comptage, pas comme un champ simple. Pour imposer deux conditions sur la *même* ligne liée, utilise un filtre existentiel corrélé. Relie le résultat à un tableau ou à un graphique dans **Interface**. Les requêtes sont bornées et peuvent être refusées si elles sont trop larges. Un modèle exigeant une requête avancée ne peut pas supposer qu’elle sera disponible dans un workflow autonome ; utilise une vue classique compatible pour ce dernier.

## Tester les actions et les refus

Dans **Workflows → Graphe**, associe le déclencheur à un bouton ou à un formulaire explicitement configuré. Relie les ports de suite et d’erreur, puis règle les champs de chaque action. Pour des écritures qui doivent réussir ou échouer ensemble, utilise un bloc transactionnel compatible plutôt que plusieurs écritures indépendantes. Les effets après validation nécessitent une route et des autorisations serveur approuvées ; ne fais pas reposer la sécurité sur un bouton masqué.

Vérifie le chemin nominal, les erreurs, les profils non autorisés et un cas sans donnée. Le **Débogage** et l’**Aperçu** utilisent des données fictives locales et ne testent ni les droits réels du serveur ni ses écritures. Après publication sur une instance de recette autorisée, vérifie les permissions par rôle, organisation, ligne et champ. Un refus explicite applicable l’emporte sur une autorisation ; voir une page ne donne pas accès à toutes ses données.
