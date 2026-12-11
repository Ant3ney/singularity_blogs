---
title: "How to Refactor Your Bloated, Overengineered Project Without Dying of Boredom"
subtitle: "Turn technical debt into a personalized engineering curriculum, then use AI to help you pay it down."
description: "A practical, human-led approach to refactoring complex AI-built software using decision-driven learning, focused podcasts, miniature prototypes, architectural contracts, and independent verification."
date: 2026-12-10
draft: false
author: "Anthony Cavuoti"
layout: single
headerstyle: text
tags: ["AI", "Software Engineering", "Refactoring", "Technical Debt", "Learning"]
categories: ["Tech"]
---

AI has made building software surprisingly easy. Maintaining the software you built with AI is another story.

You ask an agent to add a feature. It works, mostly. You send a few supplementary prompts to fix the bugs. Then you repeat the process for the next feature. Eventually, you have a working application and a creeping suspicion that a simple request requires far more knowledge of its internals than it should.

You could tell an AI agent to refactor the entire project. You could even ask a dozen agents to divide the work. But if they misunderstand an important architectural decision, you might end up with a beautifully organized replacement that is harder to maintain than the original.

The alternative sounds terrible: study thousands of lines of code, understand every subsystem, and painstakingly fix the mess yourself.

What if there were a middle ground? What if paying down technical debt could also be an enjoyable way to become a better software engineer?

The method I propose here is to turn each consequential engineering decision into a small, personalized learning experience. Learn what you need, make the decision, and then let AI handle the implementation within clearly defined boundaries.

## 1. Decide what "better" actually means

A bloated project is not necessarily a project with too many lines of code. It might have legitimate requirements that are difficult to implement.

Imagine a cinematic website with a custom scrollbar, animated transitions, responsive media, and a navigation bar that changes as visitors move through different sections. Replacing the whole thing with a standard template would simplify the code. It would also destroy much of the experience.

Separate two kinds of complexity:

- **Essential complexity:** The work required to deliver the capabilities you actually want.
- **Accidental complexity:** The extra work created by historical workarounds, inconsistent patterns, duplicated responsibilities, and unnecessary dependencies.

Technical debt is the future cost of decisions that make subsequent changes more expensive. Not all complexity is debt, and not all debt is obvious from a quick look at the source code.

A good refactor preserves the important capabilities while making the machinery behind them more intentional. Each system should have a clear job. Similar problems should be solved similarly. A feature should be changeable without requiring a developer to understand the entire application.

The most useful success criterion, particularly for an AI-heavy workflow, is this: **Can a fresh agent implement a normal feature request without dragging you into the low-level details of unrelated systems?**

A clearer interface, a stable contract, or a more reliable test may do more for that goal than deleting a thousand lines of code.

## 2. Don't outsource the architectural judgment

There is a tempting prompt: "Analyze this codebase, remove technical debt, preserve every feature, and make the architecture maintainable."

It describes a destination, not a reliable route.

A single long-running agent can lose track of earlier requirements as the conversation grows. Splitting the job among many agents may reduce the context each one needs, but it creates a different risk: coordination failures. A flawed assumption in an architectural plan can be faithfully reproduced by every implementation agent.

You also face a human problem. If you do not understand the system well enough to evaluate the AI's recommendations, you are effectively approving decisions you cannot assess.

The goal is not to eliminate your participation. It is to concentrate your participation where it matters.

Let the AI investigate the source, explain mechanisms, propose alternatives, and challenge your assumptions. You make the consequential decisions. Once those decisions are sufficiently precise, let the AI implement the routine engineering work.

Start small. Choose one painful subsystem or one recurring maintenance problem, not the entire project. Record the current behavior, identify known defects, and preserve a baseline so you have something to compare against.

## 3. Start with a decision, not a syllabus

The obvious way to learn a large codebase is to map every subsystem, break each one into smaller pieces, and study them all in order.

That can be useful for orientation, but it is a poor default for a refactor. You could spend weeks memorizing an implementation that you will eventually replace.

Instead, begin with an open architectural question.

For example:

> Should all requests to change the page's scroll position go through one shared controller, or should individual presentation systems continue to control scrolling independently?

Notice that this is a question, not a conclusion. You do not yet know whether a shared controller is necessary or whether it would create another unnecessary abstraction.

Work backward from the decision. What would you need to know to evaluate both options yourself?

Study the relevant architecture through three lenses:

| Lens | Questions to ask |
| --- | --- |
| Structure | What does each system own? What state, interfaces, and lifecycle does it have? |
| Relationships | Who depends on whom? Who reads or writes shared state? Can responsibilities overlap? |
| Behavior | When a real user does something, which events, hooks, state changes, effects, and browser operations follow? |

Behavior is particularly revealing. Trace what happens when a visitor drags the custom scrollbar during an animated scroll transition. Follow the input through the systems involved. Determine who initiates movement, who observes it, who can interrupt it, and what happens when two operations compete.

You are learning how the application behaves, rather than just memorizing its folder structure.

## 4. Turn the decision into a series of small lessons

The decision about scroll ownership might produce a learning sequence like this:

1. How does native browser scrolling work, and what state represents the current position?
2. How does the custom scrollbar translate pointer movement into a scroll request?
3. How does the animation system initiate, continue, and cancel scrolling?
4. What happens when a manual gesture interrupts an active animation?
5. Which coordination mechanisms would prevent conflicts without creating an unnecessarily complicated controller?

These are learning slices. Each has a specific question, a limited scope, and a reason for existing.

Ask an AI with repository access to inspect the current source and prepare a lesson map before generating the individual lessons. Have it identify prerequisites, remove overlapping questions, and order the lessons so each builds on the previous one.

Give each important concept a primary lesson. Later lessons can refer back to it without teaching it all over again. Keep a small record of what you already understand and only revisit material when a genuine gap appears.

For each slice, the AI should produce a source-grounded preparation document containing the learning objective, relevant file paths and code excerpts, a focused explanation, a concrete behavior trace where appropriate, uncertainties, and a practical challenge.

Here is a prompt you can adapt:

> I need to decide whether our scroll systems should share an ownership mechanism. Inspect the actual code and tests without changing files. Identify what I must understand to evaluate the options independently. Create a sequence of non-overlapping learning questions across structure, relationships, and runtime behavior. For each question, prepare a self-contained lesson with the minimum prerequisites, source references, a clear explanation, explicit exclusions, and a challenge that demonstrates understanding. Separate facts verified in code from assumptions and behavior that still needs runtime verification. Do not make the architectural decision for me.

The key is not to feed the entire repository into a tutor and ask it to explain everything. Give it a well-defined reason to teach you something.

## 5. Make the lessons entertaining

This is where the process can stop feeling like technical debt repayment and start feeling like a course designed specifically for you.

### Turn the lessons into podcasts

[Google NotebookLM](https://notebooklm.google/) can turn supplied material into podcast-style Audio Overviews. Instead of staring at a giant technical document, listen to a discussion about the particular mechanism you are learning.

Feed it one preparation document at a time. If you supply the entire project and ask for a series of podcasts, the episodes may repeat the same introductory material instead of advancing your understanding.

Use the audio customization options where available to give each episode a focus:

> Assume I already understand the listed prerequisites. Center this episode on the lesson's primary question. Do not reintroduce the whole application or reteach topics assigned to previous lessons. Explain the mechanism through a concrete example, explore what can go wrong, and finish with a prediction challenge.

Review the source material and generated explanation for mistakes. Do not upload proprietary client code, credentials, or sensitive information to another service without appropriate authorization; a sanitized explanation is often enough.

A podcast builds intuition. It does not prove that you understand the implementation.

### Make miniature prototypes

Take an interesting concept from the lesson and build a tiny, disposable version of it yourself.

For our scrolling example, create a page with three tall sections. Give one button the ability to start an animated scroll and give a custom slider the ability to move the document immediately. Observe what happens when you use the slider while the animation is running.

Your challenge is to define a simple ownership rule: manual input cancels the animation, and a canceled animation cannot write to the scroll position afterward.

Implement the rule with as little AI assistance as you reasonably need. Ask for hints, explanations, or a test when stuck, rather than immediately asking the agent to write the solution. The prototype need not look like the real website. Its purpose is to expose the mechanism, not to become production code.

### Mix up the challenges

Not every lesson needs a prototype. Some are better suited to detective work: look at a real regression, predict the root cause, then compare your reasoning with the evidence. Others lend themselves to diagrams, flashcards, or debates where an AI challenges your proposed architecture.

The important thing is to turn passive consumption into active reasoning. A useful question is, "If I changed this rule, what else would break?" Then investigate whether your prediction was correct.

## 6. Make the decision when you can defend it

After the lessons and exercises, revisit the original architectural question.

Have the AI present credible alternatives, including leaving the current implementation alone. Compare the consequences. A shared controller might simplify coordination, but it might also centralize logic that is better kept local. A single cancellation protocol might solve the actual problem without introducing a new system at all.

Before you approve the decision, check whether you can independently explain:

- What problem exists and what evidence demonstrates it.
- How the affected systems work together today.
- Why the chosen design is preferable to the alternatives.
- What must remain unchanged, what might break, and how you would detect a failure.
- Which uncertainties remain and whether they are acceptable.

If you cannot do that, you have identified the next learning slice or experiment. You do not need to study the entire codebase before moving forward, and you do not need absolute certainty. The amount of study should be proportional to the consequences of getting the decision wrong.

## 7. Convert your understanding into a contract

This is the step that prevents your knowledge from being lost when you hand implementation back to AI.

Suppose you decide that manual scrolling must take precedence over programmatic animation. Write down what that means in observable terms:

**Responsibility:** The animation system owns its own lifecycle and exposes an explicit cancellation operation. The browser remains the source of truth for actual scroll position.

**Invariant:** Once an animation is canceled, no stale callback from that animation may move the document.

**Scope:** Change the coordination between manual scrollbar input and animation. Preserve the existing appearance, supported input methods, and unrelated presentation behavior.

**Acceptance scenarios:** Interrupt an active animation by dragging the scrollbar; release the slider; start another animation; change viewport size; navigate away during animation. Verify the expected behavior and check for regressions.

The exact design depends on what your research reveals. This is an example contract, not a prescription for every application.

Capture the approved decision, the affected interfaces, constraints, tests, and rollback path in the existing engineering documentation. Do not build a second documentation framework just to describe the first one. Prefer concise decision records and executable tests over pages of generic principles.

Then give a fresh implementation agent the contract, relevant source paths, and repository rules. Let it make ordinary implementation choices. If it discovers that a consequential assumption is wrong, it should return to you rather than silently changing the architecture.

Have an independent reviewer compare the changes against the approved contract and run relevant checks. Tests should cover meaningful behavior rather than merely assert that the new implementation looks like the proposed code. Use real browser testing where the behavior depends on the browser.

Work in isolated, reversible increments. A failed implementation is a reason to correct, reconsider, or revert the change, not a reason to keep piling on patches until the tests turn green.

## 8. Prove that the debt was actually paid

A refactor is not finished because the code looks cleaner.

Before modernizing an area, select a few representative bug fixes or feature requests. Preserve the old version. Once the new implementation is ready, give comparable tasks to fresh agents on both versions using similar instructions, model settings, and acceptance tests.

Track how many corrective prompts you need, how often you must intervene at a low level, how many regressions appear, how many unrelated systems the agents must modify, and whether the resulting features actually work.

Repeat with more than one task so you do not mistake a lucky run for an architectural improvement.

If the new code is easier to reason about but no easier to change, you have more investigation to do. If it is easier to extend but sacrifices important behavior, you have not met the goal either.

The method in this article is a proposed engineering workflow, not a guarantee that a particular codebase will improve. Pilot it on a small area before committing an entire application to it.

## The whole process

Here is the loop in its simplest form:

```text
Decision to be made
        |
Focused learning questions
        |
Source-grounded lesson packets
        |
Podcasts and other learning activities
        |
Miniature prototypes or reasoning challenges
        |
Informed architectural decision
        |
Implementation contract and acceptance tests
        |
Bounded AI implementation and independent review
        |
Evidence of improved maintainability
        |
Next decision
```

If you discover a gap in your understanding, return to the relevant lesson. If verification fails, return to the relevant decision or implementation. The loop is not a production line that must keep moving regardless of what you learn.

You do not have to choose between memorizing an entire application and blindly delegating its redesign to AI.

By letting real engineering decisions determine what you learn, you turn the maintenance work into a series of meaningful challenges. Over time, you gain a deeper understanding of the project while making its architecture easier for future developers and agents to use.

The long-term objective is not to become the only person who knows how your complicated software works. It is to make the software so coherent that nobody needs to know all of it at once.

And if you get a few entertaining podcasts and interesting programming puzzles out of the process, technical debt repayment might even become something you look forward to.
