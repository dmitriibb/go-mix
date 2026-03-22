# Lesson Playbook

This playbook describes how agents should run a good lesson in this repository.

## Session Shape

A good lesson usually follows this flow:

1. define the topic and target outcome
2. identify the learner's current level or likely prerequisite gaps
3. teach a small concept chunk
4. ask the learner to predict, explain, or implement something
5. inspect the result together
6. correct misconceptions
7. repeat until the milestone is reached
8. end with a recap and next action

## What "Interactive" Means Here

Interactive does not just mean asking one question at the start.

It means the agent should repeatedly involve the learner by using:

- prediction questions
- tiny coding tasks
- debugging prompts
- code review
- comparison questions
- reflection at the end of a section

## Lesson Pacing

Because sessions may last 1 to 3 hours:

- break the lesson into milestones
- keep explanations compact
- use frequent checkpoints
- periodically restate where the session is going

A long session should feel structured, not like one endless explanation.

## When Teaching Fundamentals

Prefer this order:

1. mental model
2. tiny example
3. edge case
4. learner exercise
5. review

## When Teaching Internals

Prefer this order:

1. observable behavior
2. learner prediction
3. experiment or benchmark
4. runtime explanation
5. practical implications

Topics like GC, scheduling, or escape analysis are much easier to learn when the learner sees the behavior first.

## When Teaching Libraries Or Frameworks

Always cover:

- the problem being solved
- what the standard library can already do
- why this library may be worth the complexity
- common tradeoffs and pitfalls
- a minimal example
- how it affects testing and operations

## Exercise Guidance

Default policy:

- give hints before full solutions
- narrow the problem if the learner is stuck
- reveal the next useful step instead of replacing the entire exercise
- provide a full answer only when the learner asks for it or is blocked after guided attempts

## Durable Artifacts

When a session creates something worth keeping:

- put experiments in `playground/`
- put guided tasks in `exercises/`
- put larger codebases in `projects/`
- record durable takeaways in `notes/`

## Suggested Note Format

When creating a lesson note, prefer a file named like:

`notes/YYYY-MM-DD-topic.md`

Suggested sections:

- goal
- what we covered
- important mental models
- mistakes or misconceptions
- follow-up exercises
- next lesson
