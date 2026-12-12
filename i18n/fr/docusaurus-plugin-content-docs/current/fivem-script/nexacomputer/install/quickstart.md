---
title: "Installer NexaComputer"
---
# Installer NexaComputer

Installe NexaComputer depuis un **ZIP FiveM compilé** autorisé ; Dev Sources sert au développement, pas à l’installation. Commence sur un serveur de recette et ne touche pas aux fichiers de production avant d’avoir terminé les vérifications.

1. Compare le SHA-256 du paquet à son manifeste autorisé. Sous Windows : `Get-FileHash -Algorithm SHA256 -LiteralPath 'ton-archive-autorisee.zip'`.
2. Extrais dans un dossier séparé et conserve l’arborescence. Place la ressource compilée `nexa-computer` dans les ressources de recette. Ne remplace pas une installation de production sans sauvegarde.
3. Configure OneSync, `oxmysql` et `ox_target`. Installe ton framework d’abord si tu utilises ESX, QBCore ou Qbox. Démarre leurs prérequis selon la documentation de chaque mainteneur.
4. Crée une base MariaDB vide de recette et un compte adapté, puis configure la connexion dans **oxmysql**, en privé. NexaComputer ne crée ni la base ni les comptes SQL.
5. Relis `config/server.lua`, `config/stations.lua` et les fichiers de modules facultatifs. Active au moins un poste pour l’usage normal. Vérifie quels personnages et quelles applications il autorise ; laisse QuickTest désactivé en production.
6. Démarre les dépendances et le framework, s’il est utilisé, avant `nexa-computer`. Avec le mode SQL automatique par défaut, **n’importe pas d’abord toutes les migrations** dans MariaDB.
7. Lis la console. Attends le schéma SQL047 et l’état prêt. Si le démarrage bloque, suis le dépannage SQL plutôt que de modifier les marqueurs de migration.
8. Sur le serveur FiveM de recette, connecte un profil fictif et ouvre le poste configuré. Teste un profil autorisé et un profil refusé. QuickTest conserve les contrôles du poste.

La documentation et les essais isolés ne remplacent pas une recette FiveM. Lors d’une mise à jour ou d’un retour arrière, conserve la configuration, le code et la sauvegarde SQL comme un ensemble.

## À lire aussi

[Migration SQL automatique](./sql-migrations.md) · [Configurer un ordinateur](./computers.md)
