---
title: "Héberger Studio Web en privé"
---
# Héberger Studio Web en privé

**L’archive Studio Web Hosting est un candidat technique privé.** Ne la mets pas en ligne publiquement et ne la redistribue pas sans droits confirmés. Un hébergement même privé nécessite une autorisation adaptée : vérifie les droits et l’accès fermé avant tout envoi de fichiers. Aucun site n’est déployé par le ZIP.

- Vérifie le SHA-256 et extrais le ZIP Hosting. Pour ce ZIP seulement, `index.html` et le dossier `assets/` sont à la racine du dossier statique. Ne les confonds pas avec `web/studio-web.html` et le lanceur du ZIP FiveM.
- Sur un hébergement HTTPS autorisé et protégé, conserve les liens relatifs, des types MIME corrects pour JavaScript/CSS, et les notices jointes. Aucun build, secret ou API de Studio n’est nécessaire côté hébergeur. Vérifie que le domaine principal, le domaine de prévisualisation et les URL directes ne sont pas publics avant toute utilisation.
- Exemple conditionnel : la [documentation Cloudflare Pages Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/) décrit l’envoi de fichiers statiques précompilés. Le tableau de bord accepte un ZIP ou un dossier ; Wrangler exige un dossier. Un projet Direct Upload ne peut pas basculer ensuite vers l’intégration Git. Cloudflare recommande désormais Workers Static Assets pour les nouveaux sites statiques pilotés en CLI. Ces options ne garantissent pas à elles seules un accès privé.
- Après accord, teste avec un projet fictif : recharge la page, retrouve le projet, exporte le `.nexa` et réimporte-le dans un profil de navigateur vierge.

Studio hébergé conserve les projets dans IndexedDB du navigateur. Il ne propose ni synchronisation, ni sauvegarde sur l’hébergeur, ni connexion à FiveM ou à MariaDB. Un export ne devient pas automatiquement une installation serveur ni une autorisation d’accès.

**SHA-256 : Nexa Studio Web 3.3.0 - Hosting.zip**

```text
2c94aeaf9f3c3bcce41ff0908b20995eb0578be50c23ebe4f540130c07c1d027
```
