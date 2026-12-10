---
title: Créer une application de gestion des demandes administratives
sidebar_label: Nexa Studio
description: Crée un formulaire citoyen dans Nexa Studio, configure son circuit et publie-le dans le Store.
sidebar_position: 1
---

Nexa Studio, l’éditeur intégré au bureau, assemble des pages et des formulaires à partir de composants prêts à l’emploi. Dans ce tutoriel, le citoyen dépose une demande, puis un agent habilité la consulte, la traite et modifie son statut.

## Préparer le projet

1. Sur un serveur de recette, ouvre **Démarrer → Nexa Studio** avec un personnage autorisé par [l’administrateur](../administration/gestion.md#attribuer-les-roles).
2. Clique sur **Nouveau projet** et choisis **Demandes citoyennes** comme point de départ. Tu peux aussi partir d’un projet vide.
3. Dans les réglages de l’application, saisis **Demandes administratives**, choisis une icône et une catégorie, puis indique la version `1.0.0`. L’identifiant stable du projet commence par `studio_`. Garde-le pour les prochaines versions.
4. Sur la première page, ajoute un titre et un texte expliquant comment déposer une demande. Ajoute une autre page pour donner les horaires du guichet ou renvoyer vers `rp://mairie`. Sélectionne un composant pour modifier son contenu et déplace-le pour changer sa position.
5. Ajoute ou adapte le formulaire principal et ses champs. Utilise des identifiants stables, par exemple `objet` (texte obligatoire), `motif` (texte long) et `categorie` (choix entre **État civil** et **Autre**). Si tu veux séparer un second type de dossier, crée une collection, donne-lui des champs propres et associe-la au formulaire concerné.

Une **collection** regroupe les réponses qui partagent les mêmes champs. La collection principale s’appelle `main`. Pour le premier essai, garde toutes les demandes dans cette collection et ajoute d’autres groupes seulement si leurs champs diffèrent.

## Configurer les droits et le circuit

Dans **Permissions**, sélectionne `mairie_accueil` et le poste de ton équipe. Laisse la visibilité publique pour l’application citoyenne. Pour le traitement, ajoute une règle de métier `mairie` avec grade minimum `2`. Adapte ces valeurs au framework. En Standalone, remplace cette règle par une ACE réservée à tes agents.

Dans **Circuit**, ajoute les statuts dans l’ordre suivant. Le premier est attribué au dépôt. Ajoute ensuite les transitions, c’est-à-dire les passages autorisés d’un statut à un autre.

| ID stable | Statut | Transition à configurer |
| --- | --- | --- |
| `recue` | Reçue | Vers **En cours** pour les agents autorisés. |
| `en_cours` | En cours | Vers **Traitée** pour les agents autorisés. |
| `traitee` | Traitée | Aucune pour ce premier parcours. |

Tu peux demander une règle de métier, de grade ou d’ACE supplémentaire sur une transition. Garde la notification de changement de statut si tu veux prévenir le déposant. Une règle de traitement permet aussi de modifier ou de supprimer des dossiers. Attribue-la aux personnes qui en ont la responsabilité.

## Tester, publier et installer

1. Enregistre le brouillon. Dans **Aperçu**, navigue dans les pages et saisis une demande fictive pour vérifier les champs et la lisibilité.
2. Choisis **Publier**, puis ouvre une session avec le personnage citoyen sur un poste sélectionné. Dans [Nexa Store](../utilisateur/enterprise-store.md#installer-une-application), installe et ouvre l’application.
3. Dépose la demande **Attestation de domicile** et retrouve-la dans tes demandes. Vérifie que le citoyen ne peut pas traiter la demande d’un autre profil.
4. Avec le profil agent, installe l’application, ouvre les dossiers à traiter et fais passer la demande de **Reçue** à **En cours**, puis à **Traitée**. Reviens avec le citoyen et contrôle le statut et la notification.
5. Ferme et rouvre Nexa, puis recommence après un redémarrage de la ressource pour vérifier la persistance. Vérifie avec un troisième profil sans autorisation de traitement que les autres dossiers restent hors de portée.

## Faire évoluer l’application

**Dépublier** la retire du catalogue tout en conservant ses données. **Versions** permet de consulter une révision historique et de la republier si elle respecte toujours les règles du projet. Conserve les identifiants de statuts et collections utilisés par des dossiers. Un export natif `nexa-studio-v1` transporte la définition plate et peut servir de point de départ à un autre projet.

:::info
Les applications déclaratives utilisent les composants, actions et autorisations prévus par Nexa. Tu ne peux pas y exécuter librement du Lua, du JavaScript ou du SQL. Pour une intégration avec une autre ressource FiveM, utilise le [SDK](../developpeurs/sdk.md).
:::
