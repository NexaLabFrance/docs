---
title: "Cinq exercices no-code"
---
# Cinq exercices no-code

Utilise des données fictives dans Studio Web. Les noms ci-dessous désignent ses éditeurs. Une prévisualisation locale n’est ni une session serveur ni un commit en base.

1. **Notes personnelles.** Dans Interface, ajoute une page Notes et un composant texte pour le titre. Dans Données, crée une table Notes avec des champs texte Titre et Contenu. Ajoute deux lignes d’exemple. Lie une liste ou un tableau à Notes et vérifie titres et valeurs fictives dans l’aperçu. Exporte puis réimporte dans un profil de navigateur distinct pour exercer la sauvegarde.
2. **Registre des véhicules.** Crée Véhicules avec une immatriculation et un état. Crée Services séparément et ajoute une relation de Véhicules vers Services pour ne pas recopier le nom. Dans le constructeur de requêtes, sélectionne l’immatriculation, l’état et le libellé du service lié. Enregistre la requête et lie-la au tableau. Filtre les véhicules au garage, trie par immatriculation et vérifie deux véhicules d’états différents.
3. **Suivi des tâches.** Crée Tâches avec une date d’échéance et un état. Enregistre une vue triée par échéance et lie-la à une liste. Ajoute un formulaire pour les champs permis et travaille d’abord avec les exemples de l’aperçu. N’utilise une action au clic ou une transaction de formulaire que si l’éditeur la propose et que le serveur l’autorise séparément. Un refus attendu sur une révision périmée n’est pas un défaut d’interface.
4. **Organisation et permissions.** Crée un projet organisationnel limité et distingue lecteurs et éditeurs dans Permissions. Lie une table d’organisation à une vue autorisée puis compare les rôles dans l’aperçu. Après import du brouillon en recette, refais le test avec de vrais profils RP et un profil volontairement exclu. Masquer un bouton ne protège pas les données ; vérifie les règles serveur de lecture et d’écriture.
5. **Workflow approuvé.** Commence par un workflow d’exercice manuel : pour une entrée autorisée, évalue une condition et branche vers un résultat fictif ; sépare la branche d’échec. Exécute les deux chemins pas à pas. Pour un plan serveur, utilise un déclencheur et des blocs pris en charge. Valide le paquet et fais relire plan, route, permissions et échéances par l’administration habilitée avant activation. Un export contient les définitions, pas les approbations de service.

N’entre aucune donnée réelle dans les jeux d’essai, ne considère pas les notifications simulées comme des courriers envoyés et ne valide pas un tutoriel sur la production.
