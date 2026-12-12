---
title: "Référence de l’API Nexa SDK 1"
---

Cette référence concerne les extensions exécutables compatibles avec NexaComputer 3.3.0. Elle décrit le contrat public, pas les événements internes du bureau. Une extension téléchargée ou copiée est du **code serveur de confiance** : relisez-la avant de l’autoriser.

## Déclarer une extension

Le manifeste `nexa.manifest.json` déclare `id` (ou `appId`, identique si les deux sont présents), `labels.fr` et `labels.en`, `version` au format SemVer, `apiVersion: 1`, `entry` (fichier HTML local) et `icon`. Les chemins sont relatifs à la ressource et ne désignent pas des URL externes. L'ID commence par une lettre minuscule ASCII, puis contient des minuscules, chiffres ou traits de soulignement, pour 3 à 32 caractères.

Champs facultatifs : `manifestVersion: 1`, `minNexa`, `maxNexa`, `author`, `description`, `category`, `documentation`, `capabilities` et `dependencies`. Une dépendance indique `id`, `kind` (`sdk` ou `module`) et éventuellement `minVersion`. La validation locale ne démarre pas ces dépendances. Leur présence, leur version et leur état sont vérifiés par le serveur ; aucun téléchargement silencieux n’en découle.

## API de l’interface

Dans l’iframe de l’application, importez le module fourni avec le Toolkit. L’origine du bureau doit être exacte (en NUI, `https://cfx-nui-rp_computer`, sans barre finale). Le modèle Toolkit gère le cas à part du Dev Preview local.

| Signature | Contrat |
| --- | --- |
| `connectDesktop(origin, { timeoutMs? })` | Ouvre un pont. Délai de 8 000 ms par défaut, entier de 1 à 30 000 ms. |
| `ready`, `state`, `apiVersion` | Attendre la promesse `ready`. États : `connecting`, `ready`, `failed`, `closed`. La version vaut 1 quand le pont est prêt. |
| `call(name, input?)` | Appelle une action serveur enregistrée. `input` est un objet ; un objet vide est utilisé par défaut. La promesse renvoie les données de l’action. |
| `onTheme(listener)` | Abonne au thème, avec remise immédiate du thème connu, et renvoie une fonction de désabonnement. |
| `applyDesktopTheme(theme, root?)` | Applique langue, thème, accent et variables CSS à l’élément donné ou à la racine du document. |
| `storage.get(key)`, `storage.set(key, value)` | Lit `{ found, value? }` ou enregistre une valeur JSON et renvoie `{ saved: true }`. Capacité `storage.self` requise. |
| `notify(title)` | Notifie le personnage courant, renvoie `{ sent: true }`. Titre de 180 caractères maximum. Capacité `notifications.self` requise. |
| `close()` | Libère les abonnements et requêtes en cours dans cette iframe. Ce n’est ni une désinstallation ni un appel serveur de fermeture. |

Le stockage est propre à l’application **et** au personnage : 64 clés, chacune jusqu’à 48 caractères parmi lettres ASCII, chiffres, `_` et `-` ; 4 Kio de JSON par valeur. Un résultat d’action Lua est borné à 32 Kio de JSON. Le pont limite à 16 requêtes en attente. TypeScript dispose notamment des types `Action<Input, Output>`, `Json`, `DesktopTheme` et `DesktopConnection` dans les déclarations fournies.

## Exports serveur Lua

| Export de `rp_computer` | Signature et résultat |
| --- | --- |
| `RegisterApp` | `RegisterApp(spec)` enregistre le manifeste au nom de la ressource appelante. |
| `RegisterAppAction` | `RegisterAppAction(id, name, inputSchema, handler)` enregistre une action pour une application dont la ressource est propriétaire. |
| `UnregisterApp` | `UnregisterApp(id)` retire l'enregistrement actif du propriétaire. Ne l'utilisez pas comme suppression de données ou réinitialisation de droits. |

Les exports renvoient soit `{ ok = true, data = … }`, soit `{ ok = false, code = … }`. Un gestionnaire d’action reçoit deux arguments, `(context, input)`. Le serveur fixe `context.profileId` et `context.stationId` ; les champs d'entrée sont validés selon le schéma. Les types acceptés sont `string` (avec `maxLength` facultatif), `number`, `boolean`, `date` et `choice` (avec `options`). Un champ est obligatoire par défaut ; utilisez `required = false` pour le rendre facultatif. Rendez des données simples sérialisables en JSON. Le gestionnaire Lua reste responsable des règles métier et des droits hors de ce contrat.

## Autorisation, révocation et erreurs

Une demande du manifeste n’est pas un droit. L’administrateur autorise d’abord la ressource locale, puis décide de l’activation et des capacités dans Extensions. Les règles du Store, du poste et de la session restent applicables. Une révision révoquée ou une ressource arrêtée rend une ancienne instance inutilisable : ne mettez pas les données en cache pour contourner ce refus. Après réautorisation, fermez puis rouvrez l’application si nécessaire. Une révocation ne doit pas être interprétée comme annulation rétroactive d’un effet déjà validé.

Les appels d’interface rejettent avec `NexaSDKError`. `INVALID_INPUT` signale une entrée ou configuration invalide ; `NO_SESSION` une interface sans session exploitable ; `TIMEOUT` l’absence de réponse dans le délai. `FORBIDDEN` indique un droit manquant, `NOT_FOUND` une action ou une instance indisponible (notamment après invalidation), `RATE_LIMIT` une limite atteinte, `UNAVAILABLE` une indisponibilité. Traitez aussi les codes inconnus sans afficher de données sensibles. Ne relancez pas automatiquement une écriture après un délai expiré : son exécution serveur peut avoir abouti.
