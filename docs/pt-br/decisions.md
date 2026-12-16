---
id: decisions
title: "Decisões: responda aos seus agents em um só lugar"
description: "Revise as perguntas dos seus CodingAgents, responda pelo Canvas, por uma notificação ou pelo seu Channel e veja o que já foi decidido."
kind: guide
lastReviewedAt: 2026-12-16
canonicalUrl: https://agentkavor.com/pt-br/docs/decisions
---

# Decisões: responda aos seus agents em um só lugar

Às vezes seus agents precisam que você decida algo: qual opção seguir ou se um comando pode ser permitido. **Decisions** reúne essas perguntas em um só lugar, com as alternativas e, quando o agent tem uma, a recomendação dele. Seus agents nunca decidem por você.

## Encontre as perguntas

Abra a aba **Decisions** no topo do Canvas. O número mostra quantas perguntas estão esperando. Expanda a aba para ver **Pending** e **Decided**, e abra uma pergunta para lê-la por completo.

O Kavor avisa uma vez sobre cada pergunta nova: com uma notificação no seu computador e com uma mensagem no seu Channel. Responda onde for mais fácil. Os outros lugares se atualizam quando você responde.

## Responda uma pergunta

Escolha uma das alternativas e confirme. Somente o agent que perguntou recebe sua resposta.

Algumas solicitações só podem ser respondidas dentro do agent, dependendo do provider. Pedidos de permissão do Codex e pedidos do Antigravity são exemplos. Elas continuam aparecendo em Decisions, marcadas como **Answer in the agent**. Responda no terminal do agent.

Quando o provider não consegue informar ao Kavor que a solicitação foi respondida, a pergunta fica em Pending até você descartá-la. **Dismiss** a remove de Pending e não envia nada ao agent.

## Use Decisions pelo WhatsApp

No seu Channel, envie `/decisions` para listar as perguntas que esperam por você neste Workspace. Envie `/decisions decided` para listar as que já foram decididas.

- Escolha uma pergunta pendente da lista para vê-la de novo. Se o agent ainda estiver esperando e a pergunta puder ser respondida pelo Channel, o Kavor a envia novamente para você responder ali. Caso contrário, mostra o registro.
- Escolha **Dismiss** em um item **Answer in the agent** para removê-lo de Pending. Nada é enviado ao agent.

## O que os agents podem ver

Todo agent do Workspace pode ler as decisões anteriores por completo, incluindo os comandos dos pedidos de permissão e tudo o que você digitou. Um agent não precisa perguntar de novo algo que você já decidiu. Somente o agent que perguntou recebe sua resposta.

## Onde as decisões ficam guardadas

O Kavor mantém a lista até você excluir um item. Seus agents ainda registram decisões onde o projeto costuma guardá-las, como em uma Specification.

## Limites

- Algumas solicitações só podem ser respondidas dentro do agent, como descrito acima. Elas permanecem em Pending até o provider informar que foram encerradas ou até você descartá-las.
- Descartar uma pergunta não responde nada. O agent não fica sabendo que você a descartou.
