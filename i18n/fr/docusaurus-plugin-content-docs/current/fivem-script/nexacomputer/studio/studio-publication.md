---
title: Exporter, importer et publier une application
---

**Un export transfère la définition, pas les enregistrements serveur.** Garde une copie de la définition et une sauvegarde appariée des données et de la configuration avant toute mise à niveau.

## Préparer le transfert

1. Dans Studio Web, valide ton projet, vérifie les droits et teste les écrans et actions sur des données fictives.
2. Exporte le fichier **`.nexa`**. Studio choisit l’enveloppe requise : par exemple, les requêtes relationnelles nommées et leurs liaisons nécessitent **v9** ; un projet qui n’en a pas besoin n’est pas automatiquement promu au format v9.
3. Vérifie le SHA-256 du fichier et réimporte-le dans un projet de test ou un profil de navigateur distinct. Une empreinte détecte une différence d’octets ; elle n’authentifie pas l’auteur et n’accorde aucune permission. Une version trop ancienne doit refuser un format qu’elle ne comprend pas.

## Installer sur une instance de recette autorisée

1. Dans **Studio natif**, ouvre **Importer**, sélectionne le package et demande sa validation avec le compte administratif prévu. Relis les permissions, stations et dépendances.
2. Confirme l’import **en brouillon**, puis ouvre et publie explicitement le brouillon pour les postes autorisés. Importer ne publie pas et n’approuve pas une automatisation.
3. Dans **Nexa Store**, installe l’application depuis une session autorisée. Ouvre-la, crée un enregistrement fictif et vérifie avec un autre personnage que la restriction d’accès fonctionne.

Autre chemin : **Exporter le ZIP FiveM** génère une ressource contenant le même `.nexa`, un manifeste et un adaptateur prédéfini. L’administrateur extrait la ressource d’application sans la renommer et inscrit **son nom précis** dans `Config.StudioWebPackageResources` sur la recette. Il démarre `rp_computer` avant la ressource puis retrouve le package en attente dans Studio natif et suit le même cycle de validation, brouillon, publication et installation. Ne lance pas un exécutable fourni par un tiers.

Pour une mise à jour, conserve l’identifiant stable, augmente la version et ne retire ni ne change les champs, collections ou états déjà publiés sans vérifier la compatibilité. Vérifie la persistance des anciennes données sur une instance isolée avant le déploiement. Une restauration consiste à remettre le code, la configuration et les données de sauvegarde cohérents, pas à publier une ancienne version par-dessus.
