---
title: "Installer NexaComputer"
---
# Installer NexaComputer

La distribution est une préversion privée. Utilise un **ZIP FiveM compilé** autorisé, pas Dev Sources. Aucun installateur public n’est lié ici. Commence sur un serveur de recette.

1. Compare le SHA-256 du paquet à son manifeste autorisé. Sous Windows : `Get-FileHash -Algorithm SHA256 -LiteralPath 'ton-archive-autorisee.zip'`.
2. Extrais dans un dossier séparé et conserve l’arborescence. Place la ressource compilée `rp_computer` dans les ressources de recette. Ne remplace pas une installation de production sans sauvegarde.
3. Configure OneSync, `oxmysql` et `ox_target`. Installe ton framework d’abord si tu utilises ESX, QBCore ou Qbox. Démarre leurs prérequis selon la documentation de chaque mainteneur.
4. Crée une base MariaDB vide de recette et un compte adapté, puis configure la connexion dans **oxmysql**, en privé. NexaComputer ne crée ni la base ni les comptes SQL.
5. Lance **Nexa Setup** depuis l’archive extraite et choisis le framework, les modules souhaités, des postes fictifs et les rôles. Relis et fusionne manuellement la proposition dans les bons fichiers ; l’assistant n’écrase pas tes réglages.
6. Relis `config/server.lua`, `config/stations.lua` et les fichiers de modules facultatifs. Active explicitement au moins un poste pour l’usage normal. Vérifie les personnages et applications autorisés. N’active pas QuickTest en production.
7. Démarre les dépendances et le framework, s’il est utilisé, avant `rp_computer`. Avec le mode SQL automatique par défaut, **n’importe pas d’abord toutes les migrations** dans MariaDB.
8. Lis la console. Attends le schéma SQL047 et l’état prêt. En cas de blocage, suis le dépannage SQL plutôt que d’éditer des marqueurs de migration.
9. Sur le FiveM de recette, connecte un profil fictif et ouvre le poste configuré. Teste un profil autorisé et un profil refusé. QuickTest conserve les contrôles du poste.

La documentation et les essais isolés ne remplacent pas une recette FiveM. Lors d’une mise à jour ou d’un retour arrière, conserve la configuration, le code et la sauvegarde SQL comme un ensemble.

## À lire aussi

[Nexa Setup](./setup.md) · [Migration SQL automatique](./sql-migrations.md) · [Configurer un ordinateur](./computers.md)
