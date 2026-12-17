---
id: decisions
title: "Decisiones: responde a tus agentes en un solo lugar"
description: "Revisa las preguntas que hacen tus CodingAgents, respóndelas desde el Canvas, una notificación o tu Channel, y consulta lo que ya se decidió."
kind: guide
lastReviewedAt: 2026-12-17
canonicalUrl: https://agentkavor.com/es/docs/decisions
---

# Decisiones: responde a tus agentes en un solo lugar

A veces tus agentes necesitan que decidas algo: qué opción tomar o si permites un comando. **Decisions** reúne esas preguntas en un solo lugar, con las alternativas y, cuando el agente tiene una, su recomendación. Tus agentes nunca deciden por ti.

## Encuentra las preguntas

Abre la pestaña **Decisions** en la parte superior del Canvas. El número indica cuántas preguntas esperan. Expande la pestaña para ver **Pending** y **Decided**, y abre una pregunta para leerla completa.

Kavor te avisa una vez por cada pregunta nueva: con una notificación en tu computadora y con un mensaje en tu Channel. Responde donde te resulte más fácil. Los demás lugares se actualizan cuando respondes.

## Responde una pregunta

Elige una de las alternativas y confírmala. Solo el agente que preguntó recibe tu respuesta.

Algunas solicitudes solo pueden responderse dentro del agente, según el provider. Las solicitudes de permiso de Codex y las de Antigravity son ejemplos. No aparecen en Decisions. El encabezado del agente indica que necesita tu atención hasta que la solicitud se cierre, y respondes en la terminal del agente. Si envías un mensaje al agente por tu Channel mientras una de estas solicitudes está abierta, Kavor la rechaza y entrega tu mensaje.

## Respuestas después de que termina la sesión

Una pregunta sigue pudiendo responderse después de que termina la sesión del agente, y después de que Kavor se reinicia.

- Una pregunta que el agente hizo a través de Kavor espera en su Chat y llega al agente cuando se inicia de nuevo. El registro muestra entonces **Answered**.
- Una solicitud del propio provider, como un aviso de permiso de Claude Code, queda registrada con tu respuesta. El registro indica que no se entregó.
- Si el agente que preguntó fue eliminado, el registro conserva su nombre y provider y dice, por ejemplo, "Reviewer was deleted, so the answer was recorded but not delivered."

## Descarta una pregunta

Descarta cualquier pregunta pendiente desde su fila. **Dismiss all** descarta todas las preguntas pendientes que se muestran, tras una confirmación. Descartar no envía nada al agente, y la pregunta pasa a **Decided** como descartada.

## Usa Decisions desde WhatsApp

En tu Channel, envía `/decisions` para listar las preguntas que esperan tu respuesta en este Workspace. Envía `/decisions decided` para listar las que ya se decidieron.

- Elige una pregunta pendiente de la lista para abrirla. Si el agente sigue esperando y la pregunta puede responderse desde el Channel, Kavor la envía de nuevo para que la respondas ahí. Si no, muestra el registro.
- Una pregunta con varios campos llega como un mensaje por campo, cada uno con sus opciones. Responde al campo que quieras contestar; Kavor solo pide los campos que aún faltan.
- `/decisions` lista, abre y vuelve a enviar preguntas. No las descarta. Descarta una pregunta desde la pestaña Decisions.

## Qué pueden ver los agentes

Todos los agentes del Workspace pueden leer las decisiones anteriores completas, incluidos los comandos de las solicitudes de permiso y todo lo que escribiste. Un agente no necesita volver a preguntar algo que ya decidiste. Solo el agente que preguntó recibe tu respuesta.

## Dónde se guardan las decisiones

Kavor conserva los registros decididos hasta que los eliminas. Tus agentes siguen registrando las decisiones donde tu proyecto las guarda, como en una Specification.

## Límites

- Las solicitudes que solo pueden responderse dentro del agente no aparecen en Decisions. Respóndelas en el agente.
- Una solicitud del propio provider que respondes después de que termina la sesión queda registrada, pero el provider no recibe la respuesta.
- Descartar una pregunta no responde nada. El agente no sabe que la descartaste.
