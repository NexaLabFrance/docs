---
title: Studio Web et Advanced Interface Builder
description: Compose une interface avancée, exporte sa définition et importe-la dans Nexa OS 2.1.1.
sidebar_position: 2
---

Studio Web est un éditeur distinct de FiveM. Il permet de construire et de prévisualiser une application avec des données fictives, puis d’exporter sa définition vers Nexa OS.

:::note[Paquet séparé]
L’archive `rp_computer` contient les guides de Studio Web et le rendu Nexa OS, mais ni le lanceur Studio Web ni son interface source. Les étapes suivantes s’appliquent au paquet compilé **Nexa Studio Web** distribué séparément. La livraison 2.1.1 ne fournit pas de validation de ce parcours en jeu.
:::

## Ouvrir le paquet Studio Web

Sur Windows, extrais le paquet séparé en dehors de `resources`, installe Node.js 22.12 ou plus récent dans la branche 22, ou Node.js 24, puis lance `Lancer-Nexa-Studio-Web.bat`. Le guide du paquet indique l’adresse locale `http://127.0.0.1:4173`. Le projet est stocké dans le navigateur pour cette adresse. Exporte tes projets avant de changer de navigateur, de port ou de machine.

## Construire un tableau de bord

1. Crée un projet en mode avancé. Un projet historique s’ouvre dans l’éditeur historique et peut être converti volontairement. Exporte une copie avant la conversion.
2. Sur **Accueil**, ajoute une **Pile verticale**. Place un en-tête puis une **Rangée** avec une **Barre latérale** et un **Panneau**. Ajoute les éléments par clic ou glisser-déposer. Les calques permettent de sélectionner un composant dans l’arborescence.
3. Dans le panneau, utilise une **Grille** pour des cartes. Règle par exemple deux colonnes en largeur standard et une en mode compact. Dans l’inspecteur, ajuste alignement, dimensions, marges, palette, fond et texte. Les styles restent limités aux propriétés proposées.
4. Ajoute une page **Suivi**. Dans la barre latérale, insère un composant **Navigation** et un **Élément de navigation**, puis sélectionne la page cible. Un bouton ou un lien peut aussi ouvrir une autre page.
5. Relie un **Formulaire** aux champs de la collection depuis **Données**. Ajoute un **Tableau des dossiers** et sélectionne sa collection. Le composant **Tableau** affiche du texte statique. Le Tableau des dossiers lit les enregistrements autorisés.
6. Passe dans **Aperçu**. Essaie une petite fenêtre, une largeur standard et une largeur large. Vérifie la navigation, le défilement, l’ordre de lecture et les formulaires. Saisis des exemples fictifs et change de rôle simulé pour explorer le rendu.
7. Valide et exporte en `.nexa` ou en ZIP FiveM. Réimporte le fichier dans Studio Web pour contrôler que la définition peut être rouverte.

| Composants | Usage |
| --- | --- |
| Piles, rangées, colonnes et grilles | Rangent les éléments dans un ordre lisible et adaptable. |
| Panneaux, sections, barres latérales et onglets | Regroupent le contenu. Un onglet appartient à un groupe d’onglets. |
| Navigation, boutons et liens | Dirigent vers une page ou une adresse RP/HTTPS autorisée selon le composant. |
| Texte, cartes, images et indicateurs | Présentent des informations. Une valeur saisie à la main reste une valeur d’affichage. |
| Formulaires et tableaux de dossiers | S’appuient sur les collections et les droits Nexa. |

Tu peux choisir des illustrations natives ou des images PNG, JPEG ou WebP intégrées au projet. Les limites avancées sont de 32 Kio par image et 96 Kio au total, dans la limite du paquet. Pour tester une fenêtre compacte, préfère les piles et grilles à un positionnement libre. Un calque masqué, un aperçu sous un rôle fictif et un bouton de navigation ne modifient pas les droits.

## Formats d’export

| Format | Contenu et compatibilité |
| --- | --- |
| `nexa-studio-v1` | Export JSON historique de l’éditeur natif pour les projets plats. |
| `nexa-package-v1` | Paquet portable à interface plate. Son manifeste indique le minimum 2.1.0 et le lecteur 2.1.1 le prend en charge. |
| `nexa-package-v2` | Paquet portable avec arborescence avancée. Son manifeste indique la version de format 2 et le minimum 2.1.1. Édite sa structure dans Studio Web. |

Le paquet transporte les pages, champs, collections, statuts et règles de l’application. Les réponses des joueurs, profils, installations et historiques en base restent sur le serveur. L’empreinte SHA-256 permet de vérifier que le contenu exact du paquet est intact. Vérifie séparément sa provenance et les accès déclarés.

## Importer puis publier

**Fichier `.nexa`**. Dans Nexa Studio, connecte-toi avec l’ACE d’administration, ouvre **Importer**, sélectionne le fichier ou colle son contenu, puis demande sa validation. Relis l’identifiant, la version, les droits et les postes. Fais une correspondance explicite avec un poste de recette si nécessaire. Confirme pour enregistrer un brouillon.

**ZIP FiveM**. Extrais le dossier `nexa_app_…` généré dans `resources`. Déclare exactement ce nom dans `Config.StudioWebPackageResources` et démarre la ressource après `rp_computer`. Elle place son fichier `application.nexa` en attente. Depuis **Importer**, sélectionne le dépôt et confirme le brouillon comme pour le fichier direct.

Dans les deux cas, ouvre le brouillon, relis l’aperçu, publie, puis installe l’application depuis le Store avec un personnage autorisé. Vérifie création, lecture, changement de statut et persistance selon [la recette](../support/depannage.md#recette-en-jeu). Les droits Studio seuls ne suffisent pas à importer un paquet portable. L’éditeur natif permet d’examiner et de publier le v2 importé, tandis que les modifications de sa structure se font dans Studio Web.

Pour une mise à jour, conserve l’identifiant, incrémente la version et préserve champs, collections et statuts déjà publiés. Nexa refuse notamment la suppression ou le changement de type d’un champ existant, l’ajout d’un champ obligatoire à une structure existante et le retour d’une interface v2 à v1.
