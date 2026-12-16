---
id: decisions
title: "Décisions : répondez à vos agents au même endroit"
description: "Examinez les questions de vos CodingAgents, répondez depuis le Canvas, une notification ou votre Channel, et consultez ce qui a été décidé."
kind: guide
lastReviewedAt: 2026-12-16
canonicalUrl: https://agentkavor.com/fr/docs/decisions
---

# Décisions : répondez à vos agents au même endroit

Parfois, vos agents ont besoin que vous décidiez quelque chose : quelle option retenir, ou s'il faut autoriser une commande. **Decisions** rassemble ces questions au même endroit, avec les solutions possibles et, lorsque l'agent en propose une, sa recommandation. Vos agents ne décident jamais à votre place.

## Trouver les questions

Ouvrez l'onglet **Decisions** en haut du Canvas. Le nombre indique combien de questions attendent une réponse. Développez l'onglet pour voir **Pending** et **Decided**, et ouvrez une question pour la lire en entier.

Kavor vous prévient une fois pour chaque nouvelle question : par une notification sur votre ordinateur et par un message dans votre Channel. Répondez là où c'est le plus simple. Les autres emplacements se mettent à jour quand vous répondez.

## Répondre à une question

Choisissez l'une des solutions et confirmez. Seul l'agent qui a posé la question reçoit votre réponse.

Certaines demandes ne peuvent être traitées que dans l'agent, selon le provider. C'est le cas des demandes d'autorisation de Codex et des demandes d'Antigravity. Elles apparaissent quand même dans Decisions, marquées **Answer in the agent**. Répondez-y dans le terminal de l'agent.

Quand le provider ne peut pas indiquer à Kavor qu'une demande a été traitée, la question reste dans Pending jusqu'à ce que vous la rejetiez. **Dismiss** la retire de Pending et n'envoie rien à l'agent.

## Utiliser Decisions depuis WhatsApp

Dans votre Channel, envoyez `/decisions` pour lister les questions qui attendent votre réponse dans ce Workspace. Envoyez `/decisions decided` pour lister celles qui ont déjà reçu une décision.

- Choisissez une question en attente dans la liste pour la revoir. Si l'agent attend toujours et que la question peut être traitée depuis le Channel, Kavor la renvoie pour que vous puissiez répondre là. Sinon, Kavor affiche le dossier.
- Choisissez **Dismiss** sur un élément **Answer in the agent** pour le retirer de Pending. Rien n'est envoyé à l'agent.

## Ce que voient les agents

Tous les agents du Workspace peuvent lire intégralement les décisions passées, y compris les commandes des demandes d'autorisation et tout ce que vous avez saisi. Un agent n'a pas besoin de redemander ce que vous avez déjà décidé. Seul l'agent qui a posé la question reçoit votre réponse.

## Où les décisions sont conservées

Kavor garde la liste jusqu'à ce que vous supprimiez une entrée. Vos agents continuent d'enregistrer leurs décisions là où votre projet les conserve, par exemple dans une Specification.

## Limites

- Certaines demandes ne peuvent être traitées que dans l'agent, comme indiqué plus haut. Elles restent dans Pending jusqu'à ce que le provider signale leur clôture ou que vous les rejetiez.
- Rejeter une question ne répond à rien. L'agent ne sait pas que vous l'avez rejetée.
