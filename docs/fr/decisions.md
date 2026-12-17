---
id: decisions
title: "Décisions : répondez à vos agents au même endroit"
description: "Examinez les questions de vos CodingAgents, répondez depuis le Canvas, une notification ou votre Channel, et consultez ce qui a été décidé."
kind: guide
lastReviewedAt: 2026-12-17
canonicalUrl: https://agentkavor.com/fr/docs/decisions
---

# Décisions : répondez à vos agents au même endroit

Parfois, vos agents ont besoin que vous décidiez quelque chose : quelle option retenir, ou s'il faut autoriser une commande. **Decisions** rassemble ces questions au même endroit, avec les solutions possibles et, lorsque l'agent en propose une, sa recommandation. Vos agents ne décident jamais à votre place.

## Trouver les questions

Ouvrez l'onglet **Decisions** en haut du Canvas. Le nombre indique combien de questions attendent une réponse. Développez l'onglet pour voir **Pending** et **Decided**, et ouvrez une question pour la lire en entier.

Kavor vous prévient une fois pour chaque nouvelle question : par une notification sur votre ordinateur et par un message dans votre Channel. Répondez là où c'est le plus simple. Les autres emplacements se mettent à jour quand vous répondez.

## Répondre à une question

Choisissez l'une des solutions et confirmez. Seul l'agent qui a posé la question reçoit votre réponse.

Certaines demandes ne peuvent être traitées que dans l'agent, selon le provider. C'est le cas des demandes d'autorisation de Codex et des demandes d'Antigravity. Elles n'apparaissent pas dans Decisions. L'en-tête de l'agent indique qu'il a besoin de vous jusqu'à la clôture de la demande, et vous répondez dans le terminal de l'agent. Si vous envoyez un message à l'agent depuis votre Channel pendant qu'une de ces demandes est ouverte, Kavor la refuse et transmet votre message.

## Réponses après la fin d'une session

Une question reste disponible pour réponse après la fin de la session de l'agent, et après le redémarrage de Kavor.

- Une question posée par l'agent via Kavor attend dans son Chat et parvient à l'agent quand il redémarre. Le dossier affiche alors **Answered**.
- Une demande propre au provider, comme une demande d'autorisation de Claude Code, est enregistrée avec votre réponse. Le dossier indique qu'elle n'a pas été transmise.
- Si l'agent qui a posé la question a été supprimé, le dossier conserve son nom et son provider et indique, par exemple, « Reviewer was deleted, so the answer was recorded but not delivered. »

## Rejeter une question

Rejetez n'importe quelle question en attente depuis sa ligne. **Dismiss all** rejette toutes les questions en attente affichées, après une seule confirmation. Rejeter n'envoie rien à l'agent, et la question passe dans **Decided** comme rejetée.

## Utiliser Decisions depuis WhatsApp

Dans votre Channel, envoyez `/decisions` pour lister les questions qui attendent votre réponse dans ce Workspace. Envoyez `/decisions decided` pour lister celles qui ont déjà reçu une décision.

- Choisissez une question en attente dans la liste pour l'ouvrir. Si l'agent attend toujours et que la question peut être traitée depuis le Channel, Kavor la renvoie pour que vous puissiez répondre là. Sinon, Kavor affiche le dossier.
- Une question à plusieurs champs arrive sous forme d'un message par champ, chacun avec ses choix. Répondez en citant le champ voulu ; Kavor ne demande que les champs encore manquants.
- `/decisions` liste, ouvre et renvoie les questions. Il ne les rejette pas. Rejetez une question depuis l'onglet Decisions.

## Ce que voient les agents

Tous les agents du Workspace peuvent lire intégralement les décisions passées, y compris les commandes des demandes d'autorisation et tout ce que vous avez saisi. Un agent n'a pas besoin de redemander ce que vous avez déjà décidé. Seul l'agent qui a posé la question reçoit votre réponse.

## Où les décisions sont conservées

Kavor conserve les dossiers décidés jusqu'à ce que vous les supprimiez. Vos agents continuent d'enregistrer leurs décisions là où votre projet les conserve, par exemple dans une Specification.

## Limites

- Les demandes qui ne peuvent être traitées que dans l'agent n'apparaissent pas dans Decisions. Répondez-y dans l'agent.
- Une demande propre au provider à laquelle vous répondez après la fin de la session est enregistrée, mais le provider ne reçoit pas la réponse.
- Rejeter une question ne répond à rien. L'agent ne sait pas que vous l'avez rejetée.
