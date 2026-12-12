---
title: "Gestionnaire des extensions"
---

Le Gestionnaire des extensions affiche et gère le cycle de vie des extensions SDK présentes sur le serveur.

## Accès et prérequis

Une autorisation ACE d’administration est requise. Les extensions sont des ressources ajoutées par une équipe de confiance, pas du code téléchargé depuis le Store.

## Premiers pas

1. Ouvrez le Gestionnaire des extensions après l’ajout d’une ressource de confiance.
2. Vérifiez sa version, sa compatibilité et ses capacités demandées.
3. N’approuvez que les capacités utiles et testez l’ouverture et le refus avec un profil distinct.

## Exemple RP

Vérifiez qu’une extension de démonstration a uniquement la capacité nécessaire à son stockage, et qu’elle ne peut plus l’utiliser après révocation.

## Limites et dépannage

Révoquer un accès n’annule pas une action déjà validée. Si une extension est refusée, examinez d’abord sa déclaration et sa compatibilité ; ne donnez pas de permissions générales pour la faire fonctionner.
