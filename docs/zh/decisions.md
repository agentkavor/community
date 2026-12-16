---
id: decisions
title: "决定：在一个地方回应你的 agents"
description: "查看你的 CodingAgents 提出的问题，在 Canvas、通知或你的 Channel 中回答，并查看已经做出的决定。"
kind: guide
lastReviewedAt: 2026-12-16
canonicalUrl: https://agentkavor.com/zh/docs/decisions
---

# 决定：在一个地方回应你的 agents

有时你的 agents 需要你做出决定：选择哪个方案，或是否允许某个命令。**Decisions** 会把这些问题集中在一处，并列出备选方案；如果 agent 有推荐，也会一并显示。你的 agents 从不替你做决定。

## 找到问题

打开 Canvas 顶部的 **Decisions** 标签页。数字表示有多少问题正在等待。展开标签页即可看到 **Pending** 和 **Decided**，打开某个问题即可阅读全文。

对于每个新问题，Kavor 只会提醒你一次：在你的电脑上发出通知，并在你的 Channel 中发送一条消息。选择最方便的地方回答即可，其他位置会在你回答后同步更新。

## 回答问题

选择一个备选方案并确认。只有提出问题的那个 agent 会收到你的回答。

根据提供方的不同，某些请求只能在 agent 内部回答。例如 Codex 的权限请求和 Antigravity 的请求就是如此。它们仍会出现在 Decisions 中，并标记为 **Answer in the agent**。请在 agent 的终端中回答。

当提供方无法告诉 Kavor 某个请求已被处理时，该问题会一直留在 Pending，直到你将其 **Dismiss**。Dismiss 会把它从 Pending 中移除，但不会向 agent 发送任何内容。

## 通过 WhatsApp 使用 Decisions

在你的 Channel 中发送 `/decisions`，即可列出本 Workspace 中等待你处理的问题。发送 `/decisions decided`，则列出已经做出决定的问题。

- 从列表中选择一个待处理的问题即可再次查看。如果 agent 仍在等待，且该问题可以在 Channel 中回答，Kavor 会重新发送，方便你在那里回答；否则会显示该记录。
- 在某个 **Answer in the agent** 条目上选择 **Dismiss**，即可将其从 Pending 中移除。不会向 agent 发送任何内容。

## agents 能看到什么

Workspace 中的每个 agent 都可以完整阅读过去的决定，包括权限请求中的命令以及你输入的任何内容。agent 不需要为你已经决定过的事情再次询问。只有提出问题的那个 agent 会收到你的回答。

## 决定保存在哪里

Kavor 会保留列表，直到你删除某一项。你的 agents 仍会把决定记录在项目通常保存它们的地方，例如 Specification 中。

## 限制

- 如上所述，某些请求只能在 agent 内部回答。它们会留在 Pending 中，直到提供方报告已关闭或你将其 Dismiss。
- Dismiss 一个问题不会回答任何内容。agent 不会知道你已将其 Dismiss。
