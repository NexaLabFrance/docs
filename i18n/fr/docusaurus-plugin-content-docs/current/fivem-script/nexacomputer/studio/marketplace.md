---
title: Nexa Store et catalogue Marketplace
---

Nexa Store affiche les applications accessibles à ton personnage. Tu peux consulter les fiches, installer ou désinstaller les applications autorisées et les retrouver dans ta bibliothèque. Certaines fiches comportent des notes de version.

**Installer** active une application pour ton personnage. Cela ne télécharge aucun code, ne démarre aucune ressource et ne donne pas de droits supplémentaires. Désinstaller une application ne supprime pas automatiquement son stockage.

| Type | Comment l’application arrive dans le catalogue |
|---|---|
| Application intégrée | L’administrateur la rend disponible dans la configuration Nexa. |
| Application Studio | Un administrateur importe et valide le package, puis publie le brouillon. |
| Extension SDK | L’administrateur déploie la ressource localement et l’approuve dans le Gestionnaire des extensions, avec les capacités explicitement autorisées. |

## Gérer les fiches

Depuis une session normale ayant l’ACE d’administration, ouvre **Gestionnaire des extensions → Administration du catalogue**. Vérifie l’identifiant et le propriétaire de l’application, puis configure ses métadonnées (résumé, catégorie, éditeur déclaré, ordre, visibilité et notes). L’éditeur indiqué n’est pas une identité vérifiée. Une organisation facultative limite la visibilité et l’activation aux membres effectifs ; elle ne remplace ni les permissions natives ni les limitations de l’extension.

Pour les captures, utilise des images fictives dont tu as les droits, placées localement dans `nexa-computer/marketplace-media/` et associées à l’application par `Config.MarketplaceMedia`. Le catalogue accepte jusqu’à trois PNG/JPEG par fiche, chacun de 100 Kio maximum et de 1600 × 1200 maximum, avec texte alternatif. Pas de lien d’image externe ni d’envoi de fichiers depuis la fiche.

L’achat, la publication communautaire et le téléchargement de ressources distantes ne sont pas pris en charge. Après configuration, vérifie la fiche avec un personnage autorisé et un autre qui ne devrait pas la voir.
