---
title: "Vérifier une installation de recette"
---
# Vérifier une installation de recette

Un démarrage SQL047 réussi confirme que le runtime peut ouvrir le schéma attendu. Il ne valide pas toute l’installation FiveM, le framework ou le fournisseur d’inventaire. Utilise un serveur de recette isolé avant d’activer des modules en production.

| Scénario | Contrôle | Attendu |
| --- | --- | --- |
| Premier démarrage | Démarre les dépendances avant la ressource et lis la console. | Vérifie l’état prêt et le schéma annoncé. Ne teste pas les postes tant que le schéma est bloqué. |
| Redémarrage sans changement | Arrête et redémarre la ressource sur la même base de recette. | Les migrations achevées ne sont pas rejouées. Les données fictives enregistrées sont toujours présentes. |
| Permissions d’un poste | Utilise un poste fictif activé avec deux profils : un autorisé et un volontairement exclu. | Le premier peut ouvrir dans la portée configurée. Le second ne peut pas. |
| Session normale | Ouvre, verrouille ou déconnecte la session ; ferme l’interface avec ses commandes, puis vérifie la reprise des contrôles du jeu. | Les actions de session et la fermeture restent distinctes. Fais cet essai manuellement, sur un serveur FiveM de recette autorisé. |
| Document virtuel | Enregistre un document fictif et rouvre-le après avoir quitté le bureau. | Les lecteurs autorisés retrouvent la version enregistrée. Un raccourci ou un poste partagé ne donne pas accès à la cible. |
| Modules facultatifs | Active un seul module à la fois, vérifie un accès admis et un refusé, puis redémarre. | Les règles tiennent après reconnexion. Un fournisseur testé n’est pas automatiquement autorisé en production. |
| Mise à jour ou retour arrière | Restaure un ensemble apparié ressource, configuration et bases en recette ; coordonne l’inventaire externe s’il est utilisé. | Droits, propriété et état sont cohérents après restauration. Restaurer uniquement SQL n’est pas une procédure générale de retour arrière. |

Note la version Nexa, la version oxmysql, le framework, le fournisseur facultatif, les modules activés et les résultats attendus et observés. Utilise des noms et contenus fictifs. Pour le support, transmets l’étape et le code d’erreur expurgés, jamais une clé, une configuration brute, un dump SQL ou une donnée réelle de joueur.
