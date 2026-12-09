---
title: Courrier et boîtes de service
description: Configure le domaine RP, une adresse de service, ses permissions et ses pièces jointes.
sidebar_position: 3
---

Nexa Mail est une messagerie interne au serveur RP. Une adresse comme `accueil@ville.rp` sert aux échanges entre personnages et services Nexa. L’envoi et la réception passent par le serveur FiveM et sa base.

| Paramètre de `config/server.lua` | Type | Valeur livrée | Quand l’utiliser |
| --- | --- | --- | --- |
| `Config.MailDomain` | Texte | `ville.rp` | Suffixe des adresses des nouveaux profils. Une adresse déjà créée reste en base. |
| `Config.ServiceMailboxes` | Table ID → boîte | `accueil` | Définit des boîtes collectives avec adresse, libellé et règles. |
| `Config.MailImages` | Table ID → image | `nexa` avec `label = 'Papier à en-tête Nexa'` et `file = 'nexa-pliage.jpg'` | Propose une illustration locale dans Courrier. Le fichier livré se trouve dans `web/dist/mail-images/`. Les URL externes sont exclues. |
| `Config.Limits` | Table numérique | 10 envois/minute, 20 destinataires, 5 pièces jointes, sujet 140, corps 12 000 | Dimensionne le volume des envois. Voir [toutes les limites](./applications.md#limites). |

## Créer une adresse professionnelle

L’adresse `accueil@ville.rp` existe déjà dans la configuration livrée. Adapte cette entrée ou utilise un nouvel identifiant et une adresse unique pour un autre service.

```lua
Config.ServiceMailboxes.accueil = {
    label = 'Accueil de la mairie',
    address = 'accueil@ville.rp',
    enabled = true,
    rules = {
        { type = 'job', name = 'mairie', minGrade = 0, read = true },
        { type = 'job', name = 'mairie', minGrade = 2, send = true, manage = true }
    }
}
```

1. Remplace `mairie` et les grades par ceux de ton serveur. Une règle correspond à un [accès public, métier ou ACE](./frameworks.md#regles-dacces), auquel tu ajoutes les droits de la boîte.
2. Redémarre Nexa. Si une modification de la boîte est déjà en base, adapte-la aussi dans **Administration**.
3. Avec un citoyen, envoie un courrier à l’adresse de service. Avec un agent de grade 0, vérifie la lecture. Avec un agent de grade 2, vérifie la réponse depuis la boîte du service et les actions de gestion.

| Champ | Type et défaut | Effet |
| --- | --- | --- |
| `address` | Texte, requis | Adresse RP unique. Elle est immuable dès que la boîte a été créée en base. |
| `label` | Texte, requis | Nom présenté dans Courrier. |
| `enabled` | Booléen facultatif, actif si absent | Met un service hors ligne en le passant à `false`. |
| `rules` | Liste requise | Cumule les droits des règles qui correspondent au personnage. |
| `read` | Booléen facultatif, absent = aucun droit | Consulte la boîte et ses messages. |
| `send` | Booléen facultatif, absent = aucun droit | Rédige, gère les brouillons et envoie au nom du service. |
| `manage` | Booléen facultatif, absent = aucun droit | Gère notamment les déplacements de messages et les dossiers de la boîte. Ajoute explicitement les droits de lecture et d’envoi nécessaires. |

Une pièce jointe correspond à une version d’un document Nexa. L’expéditeur doit pouvoir lire la version, et le destinataire doit avoir les droits sur la boîte et sur le document. Si tu retires le partage ou mets le document à la corbeille, le courrier peut encore afficher le nom de la pièce jointe alors que son ouverture est refusée.
