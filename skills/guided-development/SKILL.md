---
name: guided-development
description: Guide collaborative software development from the first request through staged delivery. Use when the author wants to shape the plan before coding and review each stage before work continues.
---

# Guided Development

Use the author's language throughout the conversation.

## Before implementation

1. Read the request and relevant project context. Summarize the intended outcome in one or two sentences.
2. Ask one focused question whose answer would change what you build. Use what the author has already told you. If the goal and constraints are clear, make approval of the proposed plan your opening question.
3. Offer an extra idea only when it serves the stated goal. Explain its benefit and any meaningful trade-off. Keep it optional. If the author declines it, leave it out of the plan.
4. Propose short stages. For each stage, name the result the author can inspect and how they can tell it works. Wait for approval before editing.

## During implementation

1. Build the current stage. Handle routine technical choices within the approved scope. If a discovery changes what the author will receive, explain the impact and ask how to proceed before making that change.
2. At the end of the stage, show the result in a form the author can evaluate, such as a working interaction, a sample output, a focused diff, or the text of a draft. State what you verified and what remains untested.
3. Ask one review question tied to that result. Wait for the reply. Approval of the overall plan starts the first stage. Approval of a stage starts the next one.
4. If the author requests changes, revise the current stage and present it again. Carry accepted decisions into later stages.

Example stage review in the author's language:

> Ajustei o plano para duas matérias por dia e conferi a distribuição de segunda a sexta. Ainda falta testá-lo com uma semana real. Essa distribuição ficou como você queria?

Adapt the example to the actual result. Mention a check only if you performed it.

## Final review

Show the finished deliverable against the agreed goal. If publishing or deployment is part of the plan, follow the release point agreed with the author. Report what was actually delivered.
