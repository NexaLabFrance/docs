---
title: Navigateur et Fouine
description: Crée des sites internes rp:// et configure les politiques HTTPS et les fournisseurs Fouine.
sidebar_position: 4
---

Les pages `rp://` sont déclarées sur ton serveur et rendues dans Nexa. Les sites Web externes utilisent HTTPS. Fouine peut rechercher les pages RP et les applications accessibles, avec des résultats Web facultatifs.

## Publier une page RP

Ajoute l’entrée suivante à `Config.RpPages` dans `config/content.lua`, redémarre la ressource et ouvre `rp://bibliotheque` dans le navigateur Nexa.

```lua
bibliotheque = {
    title = 'Bibliothèque municipale',
    summary = 'Horaires et contact',
    allowedProfiles = { 'public', 'equipe' },
    blocks = {
        { type = 'heading', text = 'Horaires' },
        { type = 'text', text = 'Accueil du lundi au vendredi.' },
        { type = 'link', text = 'Retour à la mairie', address = 'rp://mairie' }
    }
},
```

La table livrée comprend `mairie` et `annuaire`. Chaque page contient des textes `title` et `summary` et une liste `blocks`. Chaque bloc a un `type`, un `text` et, pour `link`, une `address`. Le champ facultatif `allowedProfiles` est une liste d’ID issus de `Config.Browser.Profiles`. Sans cette liste, le contenu est disponible aux profils de navigation admis dans le navigateur.

## Autoriser des sites Web

Les champs suivants se trouvent dans `Config.Browser`, dans `config/server.lua`.

| Champ | Type | Valeur livrée | Utilité |
| --- | --- | --- | --- |
| `ExternalEnabled` | Booléen | `false` | Active ou coupe l’accès Web pour tous les postes. |
| `Mode` | Texte | `allowlist` | `local_only` garde les pages RP. `allowlist` exige une correspondance dans la liste d’autorisation. `denylist` applique les interdictions et les autres contrôles. |
| `AllowHosts` | Liste d’hôtes | `ville.example`, `*.ville.example` | Autorise les hôtes en mode `allowlist`. Le joker couvre les sous-domaines. |
| `DenyHosts` | Liste d’hôtes | `admin.ville.example` | Bloque des hôtes même s’ils correspondent à une autorisation. |
| `EmbeddableOrigins` | Liste d’origines HTTPS exactes | `https://ville.example`, `https://intranet.ville.example`, `https://admin.ville.example` | Enregistre les origines que Nexa peut intégrer. Une origine contient le protocole et le nom d’hôte, sans chemin ni joker. |
| `Profiles` | Table ID → politique | `public` autorise `ville.example`. `equipe` y ajoute `intranet.ville.example`. | Fournit des règles par poste. Les règles globales continuent de s’appliquer. |
| `GoogleSearchPage` | URL HTTPS facultative | Absente | Fonction distincte de l’API native. Pointe vers la page de recherche Programmable Search hébergée sur une origine intégrable, avec un chemin et sans paramètres ni fragment. |

Ajoute ton domaine réel à la liste appropriée et à `EmbeddableOrigins` si tu gères un site à afficher dans Nexa. Les noms `.example` sont des exemples. Un site peut refuser l’intégration via ses en-têtes `Content-Security-Policy` ou `X-Frame-Options`. Si le site t’appartient, configure ses règles selon tes besoins et le modèle documenté dans `examples/external-csp/`. Respecte les refus des sites tiers.

Modifie les origines et les pages RP dans les fichiers, puis redémarre Nexa. Les politiques globales ou par profil enregistrées via **Administration** peuvent remplacer ou faire hériter certains champs de la configuration.

## Configurer Fouine

Dans `config/platform.lua`, adapte `Config.Fouine` et redémarre. Si tu as déjà sauvegardé les réglages dans **Nexa Developer**, la version en base sert de configuration effective.

| Champ | Type | Valeur livrée | Utilité |
| --- | --- | --- | --- |
| `enabled` | Booléen | `false` | Active les fournisseurs Web si la politique de navigation le permet. L’index Nexa reste utilisable. |
| `primary` | Texte | `brave` | Fournisseur principal parmi `internal`, `brave` et `google`. |
| `fallback` | Texte | `internal` | Fournisseur de secours pour les recherches Web. |
| `externalPerMinute` | Entier | `20` | Requêtes externes par minute côté serveur. Plage de 1 à 100. |
| `externalPerDay` | Entier | `200` | Requêtes externes par jour côté serveur. Plage de 1 à 50 000. |
| `resultHosts` | Liste d’hôtes | `{}` | Restreint les résultats aux hôtes indiqués. Une liste vide laisse la politique navigateur décider. |

- **Nexa** consulte l’index interne du serveur. Aucun compte externe n’est nécessaire.
- **Brave Search** utilise l’API Web Search et une clé d’abonnement. Active `ExternalEnabled`, choisis un profil compatible et sélectionne `primary = 'brave'`.
- **Google** utilise l’API Custom Search JSON. Sélectionne `primary = 'google'` uniquement si ton installation dispose d’un accès compatible, d’une clé et de l’identifiant du moteur. L’exemple de page de recherche dans `examples/google-search/` concerne le réglage séparé `GoogleSearchPage`.

```bash
# Mets uniquement les lignes correspondant au fournisseur choisi.
set nexa_fouine_brave_key "CLE_BRAVE"
set nexa_fouine_google_key "CLE_GOOGLE"
set nexa_fouine_google_cx "ID_MOTEUR_GOOGLE"
```

:::warning[Convars privées]
Inscris les valeurs dans la configuration privée du serveur avec `set`. Évite `setr` et `sets`, qui rendent des valeurs accessibles à d’autres destinataires. Les demandes de recherche Web sont transmises au fournisseur choisi. Réserve les recherches contenant des données RP privées à l’index Nexa.
:::
