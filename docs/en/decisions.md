---
id: decisions
title: "Decisions: answer your agents in one place"
description: "Review the questions your CodingAgents ask, answer them from the Canvas, a notification or your Channel, and check what was decided."
kind: guide
lastReviewedAt: 2026-12-17
canonicalUrl: https://agentkavor.com/en/docs/decisions
---

# Decisions: answer your agents in one place

Your agents sometimes need you to decide something: which option to take, or whether to allow a command. **Decisions** collects those questions in one place, with the alternatives and, when the agent has one, its recommendation. Your agents never decide for you.

## Find the questions

Open the **Decisions** tab at the top of the Canvas. The number shows how many questions are waiting. Expand the tab to see **Pending** and **Decided**, and open a question to read it in full.

Kavor tells you once about each new question: with a notification on your computer and with a message in your Channel. Answer wherever is easiest. The other places update when you do.

## Answer a question

Choose one of the alternatives and confirm it. Only the agent that asked receives your answer.

Some requests can only be answered inside the agent, depending on the provider. Codex permission requests and Antigravity requests are examples. They do not appear in Decisions. The agent's header shows that it needs you until the request closes, and you answer in the agent's terminal. If you message the agent through your Channel while one of these requests is open, Kavor declines it and delivers your message.

## Answers after a session ends

A question stays answerable after the agent's session ends, and after Kavor restarts.

- A question the agent asked through Kavor waits in its Chat and reaches the agent when it starts again. The record then shows **Answered**.
- A provider's own request, such as a Claude Code permission prompt, is recorded with your answer. The record says it was not delivered.
- If the agent that asked was deleted, the record keeps its name and provider and says, for example, "Reviewer was deleted, so the answer was recorded but not delivered."

## Dismiss a question

Dismiss any pending question from its row. **Dismiss all** dismisses every pending question shown, after one confirmation. Dismissing sends nothing to the agent, and the question moves to **Decided** as dismissed.

## Use Decisions from WhatsApp

In your Channel, send `/decisions` to list the questions waiting on you in this Workspace. Send `/decisions decided` to list the ones already decided.

- Choose a pending question from the list to open it. If the agent is still waiting and the question can be answered from the Channel, Kavor sends it again so you can answer it there. Otherwise it shows the record.
- A question with several fields arrives as one message per field, each with its own choices. Reply to the field you want to answer; Kavor asks only for the fields still missing.
- `/decisions` lists, opens and sends questions again. It does not dismiss them. Dismiss a question from the Decisions tab.

## What agents can see

Every agent in the Workspace can read past decisions in full, including the commands in permission requests and anything you typed. An agent does not need to ask again for something you already decided. Only the agent that asked receives your answer.

## Where decisions are kept

Kavor keeps decided records until you delete them. Your agents still record decisions where your project keeps them, such as a Specification.

## Limits

- Requests that can only be answered inside the agent do not appear in Decisions. Answer them in the agent.
- A provider's own request that you answer after its session ends is recorded, but the provider does not receive the answer.
- Dismissing a question answers nothing. The agent does not learn that you dismissed it.
