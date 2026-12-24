---
title: "Questions fréquentes"
---
# Questions fréquentes

**Dois-je importer SQL manuellement ?** Pas avec le mode automatique livré sur une base saine reconnue. Seul le mode manuel facultatif suppose de préparer séparément un schéma compatible.

**Dois-je créer une base ?** Oui. Prépare MariaDB et configure oxmysql avant de démarrer la ressource. Nexa crée ou met à jour le schéma attendu, pas les comptes ni la base nommée.

**Comment mettre à jour ou restaurer ?** Vérifie l’empreinte de la version autorisée, arrête les instances partageant la base, conserve ta configuration personnalisée et utilise une sauvegarde appariée de la ressource, SQL et l’inventaire pertinent. Le DDL MariaDB n’est pas automatiquement annulable.

**Quels frameworks sont disponibles ?** Les adaptateurs ESX, QBCore, Qbox et standalone existent. Qualifie tes combinaisons et les identités en recette ; les modules peuvent ajouter des dépendances.

**Comment ajouter un poste ou une application ?** Active un poste explicitement vérifié et configure ses applications. Utilise Studio pour une définition visuelle ou une ressource SDK approuvée pour du code exécutable. Publication, activation, droits et accès au poste sont distincts.

**Puis-je héberger Studio Web ?** Le ZIP Hosting est statique HTTPS et reste réservé à un usage privé tant que la redistribution n’est pas autorisée. Sans FiveM, MariaDB ou backend. Garde l’édition locale si tu n’as pas d’hébergement privé autorisé.

**Où sont stockés les projets ?** Dans IndexedDB, par profil et origine exacte. Exporte tes sauvegardes `.nexa` avant un effacement navigateur ou un changement de domaine. Le fichier ne sauvegarde pas la base métier.

**Quelles sont les limites actuelles ?** Ni qualification en production, ni distribution Marketplace publique, ni application ADAGIO métier achevée. Une application documentée n’est pas forcément active pour tous les personnages.

**Comment contacter le support ?** Utilise le canal fourni avec ton paquet NexaLab autorisé. Indique la version et les erreurs expurgées. Ne transmets ni secrets ni données de joueurs.
