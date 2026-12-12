---
title: "Catalogue local et contenus RP"
---
# Catalogue local et contenus RP

Pour un panneau d’information ou un annuaire fictif, utilise les déclarations intégrées de `config/content.lua` ; une ressource externe ou une application SDK n’est pas nécessaire pour ces cas simples. Ajoute des entrées aux tables existantes plutôt que de les remplacer lors d’une mise à jour.

| Table | Entrées et champs | Exemple ou défaut livré |
| --- | --- | --- |
| `Config.RpPages` | Table indexée par identifiant ; chaque page a `title`, `summary` et une liste de `blocks`. Les pages livrées illustrent texte, titres et liens vers des pages `rp://`. | Deux pages municipales fictives |
| `Config.DocumentTemplates` | Liste de modèles avec `id`, `title` et `lines`. Contenu textuel uniquement dans cet exemple. | Un modèle de demande administrative |
| `Config.Applications` | Table indexée par identifiant d’application. Les entrées simples utilisent `name`, `icon`, `model`, `body`, `published`, `stations`, et `entries` pour les annuaires. | Un annuaire et une page d’information ; tous deux publiés, avec des restrictions de poste de démonstration |

Après avoir configuré un poste fictif activé d’identifiant `archives_accueil`, déclare un panneau simple ainsi :

```lua
Config.Applications.archives_horaires = {
  name = 'Horaires des archives',
  icon = 'building',
  model = 'page',
  body = 'Consultez les horaires fictifs de cette semaine au guichet RP.',
  published = true,
  stations = { 'archives_accueil' }
}
```

Ajoute l’identifiant d’application au poste visé et applique ses règles d’accès. Teste la découverte avec un profil autorisé et un profil non autorisé. Publier un projet ou afficher une fiche catalogue ne remplace jamais l’autorisation du poste.

## Réglages de plateforme

`config/platform.lua` sépare les fonctionnalités facultatives du catalogue local :

| Réglage | Valeur livrée | Rôle |
| --- | --- | --- |
| `Config.Modules` | Un exemple déclaratif d’informations municipales | Associe un module à une application gérée déjà présente. Vérifie la version du manifeste, les champs descriptifs, l’identifiant, la compatibilité et les dépendances avant l’activation. La déclaration ne télécharge ni n’exécute de code externe. |
| `Config.Releases` | Table vide | Catalogue d’affichage facultatif maintenu par l’administration ; il n’installe pas une version annoncée. |
| `Config.Fouine.enabled` | `false` | Activation explicite de la recherche Web externe. La recherche RP est distincte. |
| `Config.Fouine.primary / fallback` | `brave / internal` | Fournisseurs acceptés par le validateur : `internal`, `brave`, `google`. Les fournisseurs externes nécessitent leur configuration côté serveur. |
| `Config.Fouine.externalPerMinute / externalPerDay` | `20 / 200` | Quotas entiers, respectivement bornés à 1–100 et à 1–50 000. |
| `Config.Fouine.resultHosts` | Table vide | Restriction facultative des hôtes des résultats ; jusqu’à 50 entrées. Ne neutralise ni les règles d’accès externe du navigateur ni la politique d’intégration du site. |
| `Config.MarketplaceMedia` | Table vide | Images statiques approuvées par identifiant d’application. N’utilise que des contenus dont la diffusion est autorisée, sans données privées. |
| `Config.MarketplaceHighlights` | Exemple de mise en avant de Nexa Intelligence | Présentation locale, limitée aux applications accessibles. Une mise en avant n’active pas un module et n’accorde aucun droit. |

Les identifiants secrets des fournisseurs restent côté serveur, jamais dans le navigateur, la documentation publique, les exemples ou les captures transmises au support. En recette, distingue un résultat de recherche disponible d’un site qui autorise son intégration.

## À lire aussi

[Nexa Store et catalogue Marketplace](./studio/marketplace.md) · [Configurer un ordinateur](./install/computers.md) · [Fouine et Navigateur](./apps/browser.md)
