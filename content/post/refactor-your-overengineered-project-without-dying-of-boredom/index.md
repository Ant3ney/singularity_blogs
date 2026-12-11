---
title: "How to Refactor Your Bloated, Overengineered Project Without Dying of Boredom"
subtitle: "A decision-driven approach to paying down technical debt with AI."
description: "Learn what you need to refactor complex software using focused lessons, podcasts, miniature prototypes, architectural contracts, and independent verification."
date: 2026-12-10
draft: false
author: "Anthony Cavuoti"
layout: single
headerstyle: text
tags: ["AI", "Software Engineering", "Refactoring", "Technical Debt", "Learning"]
categories: ["Tech"]
---

A project can work perfectly well and still be miserable to maintain. Every feature requires corrective prompts, a small bug affects unrelated systems, and eventually you need to explain the implementation to your AI agent just to get something simple done.

Asking AI to refactor everything at once risks creating a new mess. Adding more agents doesn't necessarily help: context rot can become coordination rot.

Instead, break the refactor into small engineering decisions and make learning enough to resolve each one an enjoyable part of the work.

## 1. Define what you're trying to improve

Complexity isn't automatically bad. A custom framework might exist because standard tools couldn't deliver the experience you wanted.

Distinguish essential complexity, which serves the product, from accidental complexity, which comes from hurried decisions, workarounds, duplicated responsibilities, and building on earlier mistakes.

Aim for an intentional codebase. Every system should have a defensible purpose, clear ownership, predictable interfaces, and consistent patterns. Changing one feature shouldn't require understanding the entire application.

A useful success criterion is whether a fresh AI agent can implement a high-level feature request without repeatedly needing low-level guidance.

## 2. Start with an architectural decision

Get a basic understanding of the architecture, then choose a recurring maintenance problem. Record the existing behavior that must be preserved.

Imagine an application with several components responsible for automatically saving documents. Sometimes older requests finish late and overwrite newer content.

Your architectural question might be: **Should these components save independently, or should one system coordinate their writes?**

Work backward from the decision to identify what you need to learn. Study the relevant code through three lenses:

- **Structure:** What does each system do, and how does it work?
- **Relationships:** How do systems communicate? Who owns or modifies shared state?
- **Behavior:** When a user performs an action, which events, callbacks, state changes, and operations occur, and in what order?

Trace what happens when someone edits a document while an earlier save is still running. Understanding this sequence is more useful than memorizing the names of every component.

## 3. Generate focused learning questions

Ask an AI with repository access to identify what you must understand to make the decision independently. For the autosave example:

1. How is document state represented?
2. What triggers a save, and what data does it capture?
3. What happens when saves finish out of order?
4. What guarantees could prevent older saves from overwriting newer content?

These are learning slices. Have the AI remove overlap, arrange them in prerequisite order, and create a separate preparation document for each question.

Each document should include a learning objective, source paths and code excerpts, a focused explanation, a concrete example, and any uncertainties.

Give each lesson explicit boundaries so it doesn't repeatedly introduce the same architecture. Keep a small record of what you've already learned.

## 4. Turn the lessons into podcasts and programming puzzles

Feed each preparation document into [Google NotebookLM](https://notebooklm.google/) to create a podcast-style Audio Overview. Instruct it to focus on that lesson's question, assume the prerequisites are understood, and avoid reteaching previous material.

Listen while walking, commuting, or doing chores. You're learning about a problem you actually care about through an entertaining conversation. Check explanations against the source, and don't upload proprietary code without permission.

Then put your understanding into practice. Build a tiny text editor that simulates two asynchronous save requests. Deliberately make the older request finish last. Can you prevent it from overwriting the newer version?

Build the prototype yourself with minimal AI assistance. Ask for hints rather than finished solutions. It doesn't need polished visuals or production architecture; it only needs to reproduce the mechanism you're studying.

Not every lesson needs a prototype. Investigate real bugs, predict the consequences of changes, debate architectural choices with AI, or use flashcards to reinforce important relationships.

Listening builds intuition. Solving a problem tests whether you actually understand it.

## 5. Make the decision and write the contract

Return to the original architectural question. Debate alternatives with AI, including leaving the implementation alone.

Before deciding, make sure you can explain how the systems interact, why your solution is preferable, what might break, and how you would detect failure. If you can't, create another learning slice.

Turn the approved decision into an implementation contract defining responsibilities, interfaces, invariants, scope, acceptance tests, and a rollback path.

For example, an autosave contract might require that stale requests never overwrite newer persisted content, failed saves remain visible and retryable, and unrelated editing behavior stays unchanged.

Give a fresh AI agent the contract, relevant source paths, and repository rules. Let it handle routine implementation choices, but require it to return to you if a consequential architectural assumption proves wrong.

Have an independent agent review the changes against the contract and run behavioral tests. Keep changes small and reversible. Record decisions in existing documentation so future agents don't need the original conversation.

## 6. Prove you've paid down the debt

A refactor isn't successful just because the code looks cleaner.

Preserve the old implementation and try representative feature requests on both versions using fresh agents with comparable settings. Track corrective prompts, regressions, unrelated systems modified, and how much low-level guidance you provide.

Repeat with several tasks. If the new implementation isn't easier to extend, reconsider the approach before expanding the refactor.

The entire process is a loop:

**Decision to be made → learning questions → preparation documents → podcasts → prototypes → informed decision → contract → AI implementation and verification.**

Then repeat.

You don't need to memorize the entire codebase or blindly delegate its redesign. Let real engineering decisions determine what you learn. Every lesson helps resolve a real problem, and every successful refactor makes the project easier to work with.
