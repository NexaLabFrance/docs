---
title: "Configurer un ordinateur"
---
# Configurer un ordinateur

Ajoute une entrée au nom distinct dans `Config.Stations` de `config/stations.lua`. Les exemples livrés sont désactivés. Conserve les identifiants en mise à jour et crée les postes de validation pour des profils fictifs en recette.

| Champ | Rôle |
| --- | --- |
| Clé de la table | Identifiant stable ; choisis-en un différent par poste. |
| `label`, `enabled` | Nom affiché et activation. Laisse le poste désactivé tant qu’il n’est pas contrôlé. |
| `coords`, `heading` | Position en `vector3` FiveM et orientation en degrés. Relève les coordonnées sur ton environnement de recette. |
| `target` | Les exemples montrent une `zone` avec rayon et une cible `local` avec modèle et décalage vertical. |
| `bucket` | Bucket de routage ; il doit correspondre à l’instance du joueur. |
| `openDistance`, `useDistance` | Portée d’ouverture et portée pendant l’usage. La seconde ne peut pas être inférieure à la première ; le serveur la borne à 30. |
| `exclusive` | `true` réserve l’usage à une session ; `false` permet le partage du poste physique sans partager les fichiers privés. |
| `apps`, `appAccess`, `browserProfile` | Liste d’applications, règles additionnelles par application et politique du navigateur. Les règles globales restent applicables. |
| `access` | Règle du poste physique : `public`, `ace` avec `object`, ou `job` avec `name`, `minGrade` et `onDuty` facultatifs. Les organisations et documents ont des droits distincts. |

| Usage | Exemple de choix |
| --- | --- |
| Guichet de mairie | Zone publique, faible portée et liste d’applications restreinte. |
| Poste d’une entreprise RP | Utilise un ACE dédié ou un métier/grade pris en charge par le framework réel, puis limite les applications. |
| Ordinateur privé | ACE réservé aux personnes voulues ; choisis éventuellement `exclusive = true`. |
| Poste partagé | Utilise `exclusive = false`, puis vérifie que chaque profil ne voit que ses données autorisées. |

Teste séparément le bucket, la portée, les droits et les applications. Si personne n’accède au poste, vérifie d’abord l’activation, ox_target et le bucket. Un raccourci QuickTest n’accorde aucun droit manquant sur le poste.
