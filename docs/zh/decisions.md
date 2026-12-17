---
id: decisions
title: "决定：在一个地方回应你的 agents"
description: "查看你的 CodingAgents 提出的问题，在 Canvas、通知或你的 Channel 中回答，并查看已经做出的决定。"
kind: guide
lastReviewedAt: 2026-12-17
canonicalUrl: https://agentkavor.com/zh/docs/decisions
---

# 决定：在一个地方回应你的 agents

有时你的 agents 需要你做出决定：选择哪个方案，或是否允许某个命令。**Decisions** 会把这些问题集中在一处，并列出备选方案；如果 agent 有推荐，也会一并显示。你的 agents 从不替你做决定。

## 找到问题

打开 Canvas 顶部的 **Decisions** 标签页。数字表示有多少问题正在等待。展开标签页即可看到 **Pending** 和 **Decided**，打开某个问题即可阅读全文。

对于每个新问题，Kavor 只会提醒你一次：在你的电脑上发出通知，并在你的 Channel 中发送一条消息。选择最方便的地方回答即可，其他位置会在你回答后同步更新。

## 回答问题

选择一个备选方案并确认。只有提出问题的那个 agent 会收到你的回答。

某些请求只能在 agent 内部回答，具体取决于提供方。例如 Codex 的权限请求和 Antigravity 的请求就是如此。它们不会出现在 Decisions 中。agent 的标题栏会一直显示它需要你处理，直到该请求关闭；请在 agent 的终端中回答。如果你在此类请求仍然打开时通过 Channel 给该 agent 发送消息，Kavor 会拒绝该请求并传递你的消息。

## 会话结束后的回答

会话结束后，以及 Kavor 重启后，问题仍然可以回答。

- 通过 Kavor 提出的问题会保留在 agent 的 Chat 中，agent 再次启动时会收到你的回答。记录随后显示 **Answered**。
- 提供方自身的请求（例如 Claude Code 的权限提示）会连同你的回答一起记录，但记录会注明未送达。
- 如果提出问题的 agent 已被删除，记录会保留其名称和提供方，并显示例如："Reviewer was deleted, so the answer was recorded but not delivered."

## 忽略问题

你可以从任一待处理问题所在的行将其 Dismiss。**Dismiss all** 会在一次确认后，忽略当前显示的所有待处理问题。Dismiss 不会向 agent 发送任何内容，该问题会以已忽略的状态移到 **Decided**。

## 通过 WhatsApp 使用 Decisions

在你的 Channel 中发送 `/decisions`，即可列出本 Workspace 中等待你处理的问题。发送 `/decisions decided`，则列出已经做出决定的问题。

- 从列表中选择一个问题即可打开。如果 agent 仍在等待，且该问题可以在 Channel 中回答，Kavor 会重新发送，方便你在那里回答；否则会显示该记录。
- 包含多个字段的问题会按字段各发一条消息，每条都有自己的选项。回复你想回答的那个字段即可；Kavor 只会询问仍缺少的字段。
- `/decisions` 可以列出、打开和重新发送问题，但不会 Dismiss 它们。请在 Decisions 标签页中 Dismiss 问题。

## agents 能看到什么

Workspace 中的每个 agent 都可以完整阅读过去的决定，包括权限请求中的命令以及你输入的任何内容。agent 不需要为你已经决定过的事情再次询问。只有提出问题的那个 agent 会收到你的回答。

## 决定保存在哪里

Kavor 会保留已决定的记录，直到你删除。你的 agents 仍会把决定记录在项目通常保存它们的地方，例如 Specification 中。

## 限制

- 只能在 agent 内部回答的请求不会出现在 Decisions 中。请在 agent 中回答。
- 你在会话结束后回答的提供方自身请求会被记录，但提供方不会收到该回答。
- Dismiss 一个问题不会回答任何内容。agent 不会知道你已将其 Dismiss。
