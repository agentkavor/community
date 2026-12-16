---
id: decisions
title: "Decisiones: responde a tus agentes en un solo lugar"
description: "Revisa las preguntas que hacen tus CodingAgents, respóndelas desde el Canvas, una notificación o tu Channel, y consulta lo que ya se decidió."
kind: guide
lastReviewedAt: 2026-12-16
canonicalUrl: https://agentkavor.com/es/docs/decisions
---

# Decisiones: responde a tus agentes en un solo lugar

A veces tus agentes necesitan que decidas algo: qué opción tomar o si permites un comando. **Decisions** reúne esas preguntas en un solo lugar, con las alternativas y, cuando el agente tiene una, su recomendación. Tus agentes nunca deciden por ti.

## Encuentra las preguntas

Abre la pestaña **Decisions** en la parte superior del Canvas. El número indica cuántas preguntas esperan. Expande la pestaña para ver **Pending** y **Decided**, y abre una pregunta para leerla completa.

Kavor te avisa una vez por cada pregunta nueva: con una notificación en tu computadora y con un mensaje en tu Channel. Responde donde te resulte más fácil. Los demás lugares se actualizan cuando respondes.

## Responde una pregunta

Elige una de las alternativas y confírmala. Solo el agente que preguntó recibe tu respuesta.

Algunas solicitudes solo pueden responderse dentro del agente, según el provider. Las solicitudes de permiso de Codex y las de Antigravity son ejemplos. Siguen apareciendo en Decisions, marcadas como **Answer in the agent**. Respóndelas en la terminal del agente.

Cuando el provider no puede informar a Kavor de que la solicitud se respondió, la pregunta permanece en Pending hasta que la descartes. **Dismiss** la quita de Pending y no envía nada al agente.

## Usa Decisions desde WhatsApp

En tu Channel, envía `/decisions` para listar las preguntas que esperan tu respuesta en este Workspace. Envía `/decisions decided` para listar las que ya se decidieron.

- Elige una pregunta pendiente de la lista para volver a verla. Si el agente sigue esperando y la pregunta puede responderse desde el Channel, Kavor la envía de nuevo para que la respondas ahí. Si no, muestra el registro.
- Elige **Dismiss** en un elemento **Answer in the agent** para quitarlo de Pending. No se envía nada al agente.

## Qué pueden ver los agentes

Todos los agentes del Workspace pueden leer las decisiones anteriores completas, incluidos los comandos de las solicitudes de permiso y todo lo que escribiste. Un agente no necesita volver a preguntar algo que ya decidiste. Solo el agente que preguntó recibe tu respuesta.

## Dónde se guardan las decisiones

Kavor mantiene la lista hasta que eliminas una entrada. Tus agentes siguen registrando las decisiones donde tu proyecto las guarda, como en una Specification.

## Límites

- Algunas solicitudes solo pueden responderse dentro del agente, como se describe arriba. Permanecen en Pending hasta que el provider informe que se cerraron o hasta que las descartes.
- Descartar una pregunta no responde nada. El agente no sabe que la descartaste.
