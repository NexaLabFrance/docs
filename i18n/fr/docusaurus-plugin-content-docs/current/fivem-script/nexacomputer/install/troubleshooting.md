---
title: "Dépannage"
---
# Dépannage

Commence en recette avec un compte fictif. Une erreur de droit attendue n’est pas un bug ; ne désactive pas une protection pour la faire disparaître.

| Symptôme | Vérification et correction sûre |
| --- | --- |
| Ressource indisponible / dépendance absente | Vérifier OneSync, oxmysql et ox_target ; démarrer le framework choisi avant Nexa. |
| Base inaccessible | Vérifier localement la connexion oxmysql, le nom de la base et les droits. Ne transmettre aucune chaîne de connexion. |
| Droits SQL ou métadonnées refusés | Faire vérifier la visibilité des métadonnées et les droits de maintenance sur le schéma visé. Des droits insuffisants ne signifient pas que la base est vide. |
| Migration interrompue ou incohérente | Arrêter les instances qui partagent la base, conserver des diagnostics expurgés puis partir d’une sauvegarde appariée en recette. Ne pas effacer le registre, avancer un marqueur ou rejouer le DDL à l’aveugle. |
| Framework ou personnage non reconnu | Vérifier l’adaptateur, la ressource et le chargement effectif du personnage. Ne pas changer de framework pour passer outre une erreur d’identité. |
| Ordinateur inaccessible | Vérifier identifiant, activation, bucket, portée, métier/ACE et exclusivité ; essayer avec un personnage fictif autorisé. |
| Application absente ou autorisation refusée | Vérifier règles globales et de poste, installation locale, droits d’organisation/ressource et session réelle. Un profil refusé doit rester refusé. |
| Bureau ou NUI ne s’ouvre pas | Confirmer l’état prêt et l’usage du ZIP FiveM compilé. Chercher une erreur d’asset NUI ; Dev Sources n’est pas le paquet à installer. |
| Studio Web ne démarre pas / projet introuvable | Vérifier Node et la console du lanceur ; conserver exactement origine/port et profil. Restaurer un .nexa plutôt que d’effacer IndexedDB. |
| Import ou extension SDK invalide | Vérifier le format .nexa attendu et les erreurs de validation. Une extension SDK exécutable n’est pas un projet .nexa : valider ressource et compatibilité séparément. |
| USB indisponible ou possession incertaine | Vérifier poste, possession réelle, fournisseur et objet ; arrêter les transferts jusqu’au rapprochement par diagnostic autorisé. |
| Impression non retirée ou résultat incertain | Vérifier l’imprimante autorisée et le reçu déjà émis avant toute nouvelle impression. |
| Écran vide ou contrôle refusé | Vérifier activation, association, permissions de contrôle et d’audience, bucket et portée. Ne pas recréer des écrans pour passer outre une limite. |

## Quand solliciter le support

Si la cause reste indéterminée après le contrôle en recette, utilise le canal de support NexaLab fourni avec ton paquet autorisé. Indique versions, heure, étape, code d’erreur et résultat attendu/obtenu. Masque identifiants de joueurs, contenus privés et secrets ; n’envoie ni dump brut ni configuration complète.
