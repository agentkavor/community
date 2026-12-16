---
id: decisions
title: "Decisions: answer your agents in one place"
description: "Review the questions your CodingAgents ask, answer them from the Canvas, a notification or your Channel, and check what was decided."
kind: guide
lastReviewedAt: 2026-12-16
canonicalUrl: https://agentkavor.com/en/docs/decisions
---

# Decisions: answer your agents in one place

Your agents sometimes need you to decide something: which option to take, or whether to allow a command. **Decisions** collects those questions in one place, with the alternatives and, when the agent has one, its recommendation. Your agents never decide for you.

## Find the questions

Open the **Decisions** tab at the top of the Canvas. The number shows how many questions are waiting. Expand the tab to see **Pending** and **Decided**, and open a question to read it in full.

Kavor tells you once about each new question: with a notification on your computer and with a message in your Channel. Answer wherever is easiest. The other places update when you do.

## Answer a question

Choose one of the alternatives and confirm it. Only the agent that asked receives your answer.

Some requests can only be answered inside the agent, depending on the provider. Codex permission requests and Antigravity requests are examples. They still appear in Decisions, marked **Answer in the agent**. Answer them in the agent's terminal.

When the provider cannot tell Kavor that a request was answered, the question stays in Pending until you dismiss it. **Dismiss** removes it from Pending and sends nothing to the agent.

## Use Decisions from WhatsApp

In your Channel, send `/decisions` to list the questions waiting on you in this Workspace. Send `/decisions decided` to list the ones already decided.

- Choose a pending question from the list to see it again. If the agent is still waiting and the question can be answered from the Channel, Kavor sends it again so you can answer it there. Otherwise it shows the record.
- Choose **Dismiss** on an **Answer in the agent** item to remove it from Pending. Nothing is sent to the agent.

## What agents can see

Every agent in the Workspace can read past decisions in full, including the commands in permission requests and anything you typed. An agent does not need to ask again for something you already decided. Only the agent that asked receives your answer.

## Where decisions are kept

Kavor keeps the list until you delete an entry. Your agents still record decisions where your project keeps them, such as a Specification.

## Limits

- Some requests can only be answered inside the agent, as described above. They stay in Pending until the provider reports them closed or you dismiss them.
- Dismissing a question answers nothing. The agent does not learn that you dismissed it.
