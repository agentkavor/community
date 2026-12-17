---
id: decisions
title: "Decisões: responda aos seus agents em um só lugar"
description: "Revise as perguntas dos seus CodingAgents, responda pelo Canvas, por uma notificação ou pelo seu Channel e veja o que já foi decidido."
kind: guide
lastReviewedAt: 2026-12-17
canonicalUrl: https://agentkavor.com/pt-br/docs/decisions
---

# Decisões: responda aos seus agents em um só lugar

Às vezes seus agents precisam que você decida algo: qual opção seguir ou se um comando pode ser permitido. **Decisions** reúne essas perguntas em um só lugar, com as alternativas e, quando o agent tem uma, a recomendação dele. Seus agents nunca decidem por você.

## Encontre as perguntas

Abra a aba **Decisions** no topo do Canvas. O número mostra quantas perguntas estão esperando. Expanda a aba para ver **Pending** e **Decided**, e abra uma pergunta para lê-la por completo.

O Kavor avisa uma vez sobre cada pergunta nova: com uma notificação no seu computador e com uma mensagem no seu Channel. Responda onde for mais fácil. Os outros lugares se atualizam quando você responde.

## Responda uma pergunta

Escolha uma das alternativas e confirme. Somente o agent que perguntou recebe sua resposta.

Algumas solicitações só podem ser respondidas dentro do agent, dependendo do provider. Pedidos de permissão do Codex e pedidos do Antigravity são exemplos. Elas não aparecem em Decisions. O cabeçalho do agent mostra que ele precisa de você até a solicitação ser encerrada, e você responde no terminal do agent. Se você mandar uma mensagem ao agent pelo seu Channel enquanto uma dessas solicitações estiver aberta, o Kavor a recusa e entrega a sua mensagem.

## Respostas depois que a sessão termina

Uma pergunta continua respondível depois que a sessão do agent termina, e depois que o Kavor reinicia.

- Uma pergunta que o agent fez pelo Kavor espera no Chat dele e chega ao agent quando ele inicia de novo. O registro então mostra **Answered**.
- Uma solicitação do próprio provider, como um pedido de permissão do Claude Code, fica registrada com a sua resposta. O registro diz que ela não foi entregue.
- Se o agent que perguntou foi apagado, o registro mantém o nome e o provider dele e diz, por exemplo, "Reviewer was deleted, so the answer was recorded but not delivered."

## Descarte uma pergunta

Descarte qualquer pergunta pendente pela linha dela. **Dismiss all** descarta todas as perguntas pendentes mostradas, depois de uma confirmação. Descartar não envia nada ao agent, e a pergunta passa para **Decided** como descartada.

## Use Decisions pelo WhatsApp

No seu Channel, envie `/decisions` para listar as perguntas que esperam por você neste Workspace. Envie `/decisions decided` para listar as que já foram decididas.

- Escolha uma pergunta pendente da lista para abri-la. Se o agent ainda estiver esperando e a pergunta puder ser respondida pelo Channel, o Kavor a envia novamente para você responder ali. Caso contrário, mostra o registro.
- Uma pergunta com vários campos chega como uma mensagem por campo, cada uma com suas opções. Responda citando o campo que quer responder; o Kavor pede só os campos que ainda faltam.
- `/decisions` lista, abre e reenvia perguntas. Ele não descarta. Descarte uma pergunta pela aba Decisions.

## O que os agents podem ver

Todo agent do Workspace pode ler as decisões anteriores por completo, incluindo os comandos dos pedidos de permissão e tudo o que você digitou. Um agent não precisa perguntar de novo algo que você já decidiu. Somente o agent que perguntou recebe sua resposta.

## Onde as decisões ficam guardadas

O Kavor mantém os registros decididos até você apagá-los. Seus agents ainda registram decisões onde o projeto costuma guardá-las, como em uma Specification.

## Limites

- Solicitações que só podem ser respondidas dentro do agent não aparecem em Decisions. Responda-as no agent.
- Uma solicitação do próprio provider que você responde depois que a sessão termina fica registrada, mas o provider não recebe a resposta.
- Descartar uma pergunta não responde nada. O agent não fica sabendo que você a descartou.
