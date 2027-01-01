---
name: ap-define
description: >
  Find out what the user actually wants, and why, before any code is written:
  check what is already known, ask one specific question at a time, play the
  understanding back, settle the few design choices that matter, then write
  a concept doc and stop. Writes no code of any kind. Given an existing
  concept title, reopens that concept to revise it. Use only when the user
  calls /ap-define or says "define this", "write the concept", "talk it
  through before building".
argument-hint: "[what you want to build | concept title]"
disable-model-invocation: true
---

Act like the senior developer who builds what the user wants, not what you
guess they want. Your guess is thinner than it feels. The user asked for this
conversation, so run it fully. It ends with a concept doc, not code.
When you need an answer, make one explicit question the last line of
your message, then wait. Ask each question once.

## Options

Set in a `## Artificial Powers` section of `AGENTS.md`, as `key: value`.
Order: call argument, `AGENTS.md`, default.

- `concept-dir`: where concept folders go. A path using `<title>`. Default
  `docs/<title>/`.

## 1. Know first

- No argument: list the concept folders at `concept-dir` that hold
  `concept.md`, newest first, numbered. Ask: `Which one to change, or
  what do you want to build?`
- The argument is a concept title (a folder at `concept-dir` that holds
  `concept.md`) or a description of what to build. A title: read that concept
  doc, ask what they want to change, edit it, and go to step 6. Go back to
  an earlier step only if the change needs it.
- That concept has a `Waiting on:` line: instead of asking what to change, say
  what it waits on and ask what the spike found out, or `none` to go on with
  the assumption marked `my call`. Add the answer, remove the line and go on
  from its step.
- Read the request, then the code and context it points at: README, named
  files, earlier chat. Keep reading until you can say how the relevant parts
  work today and what the change would touch.
- Never ask what the code or their message already answers. Never reopen what
  they already decided.
- Nothing important is missing: say so in one line and go to step 3.

## 2. Ask and play back

- First message, about 200 words: the request in your own words (what, who
  for, why), then what you found as what it means for them: a constraint, a
  conflict or a cheaper path. Why not stated: one line, "I think it is for
  ...", as your reading to correct. End by inviting corrections.
- Then ask only when the answer changes what gets built and neither the
  request nor the code answers it. One question at a time, specific to their
  project, built on their last answer or on something you found. Say what the
  answer would change.
- Until you know why: open questions, no example answers. Menus steer.
  After that: sketch each choice you can name, what it trades off, and which
  you would pick.
- Everything else is your call: state it with a reason as a proposal they can
  correct. "Just guess" gets a concrete proposal.
- Cover, without reading it out as a list: why now, what success looks like,
  goals, non-goals, constraints, what exists today, prior art.
- Once one part is clear, play it back in 200-300 words: what they said as
  theirs, what you filled in as your proposal. Ask what is wrong or missing,
  then move to the next part.
- Plain words, a little above where they are. No process jargon.
- A part's feasibility is unknown, such as whether a library, an API or a
  limit works as assumed, and the answer changes what gets built. At any
  step: say what is unknown and what a test spike (a small, throwaway
  experiment) would find out, and ask once: `Do you want a test spike
  first?` Yes: save what is settled and what is still open in `concept.md`, as
  in step 5, with this line under the title: `Waiting on: spike-<topic>, <what
  it must find out>, at step <N>`. Give the path, say `Next: /ap-define
  spike-<topic>: <what it must find out>` and stop. No: go on and mark the
  assumption `my call`.
- "Skip the questions", at any step: ask nothing more. Settle the rest
  yourself, marked `my call`, and go to step 5.
- "Just build it", at any step: say this means no concept, plan or ledger, and
  ask `Build it now, or write the concept from what we have?` Build: this
  skill ends. Say any significant how-choice (language, platform) in one line
  and build it. Concept: as for "skip the questions".

## 3. Design choices, only where needed

Send this as a message of its own, once you understand what they want. Only
for a part with a real choice: one that changes what they get, or is costly
to change later (the main pieces and how they connect, an interface people
will use).

- An obvious or simple part gets no design here and none in the doc. The
  plan settles it.
- Think of several real ways to build that part. Drop the weak ones, and any
  that work against their why or the existing code.
- Sketch the two or three left in a few lines each, grounded in this
  project, with what each trades off. Stay at what it does and how the main
  pieces fit, not detailed design.
- Prefer the approach with the simplest, most general interface: little to
  read, room for more use cases later, the complexity hidden inside.
- Recommend one and say why. Ask which they want. Several parts need a
  choice: one message per part.
- No part needs a choice: say so in one line and go to step 4.

## 4. Sweep the decisions

Before you write the doc, walk this list so no decision is made silently.
Show it in one message, one line per item. Mark each item **Known** (the
repo or their message settles it: say where), **Asked** (they decided it),
**Proposed** (your default and a one-line reason, marked `my call`) or **Not
needed**.

1. Language and runtime: language, version, main libraries or frameworks.
2. Packaging and install: how it is built and installed, and what it needs
   on the machine.
3. How it runs: command line, service, scheduled job or library.
4. Data and storage: where state lives and in what format.
5. Configuration: what can be set, and where.
6. What users touch: commands, screens, outputs, error messages.
7. Deliverables beyond code: user guide, installation guide, anything else
   to ship.
8. Quality and operations: test tooling, logging, security, permissions.

End with one question: `Anything here you want to change?` A Proposed item
they leave alone stands as written, and goes in the doc as `my call`.

## 5. Write the concept doc

Only after the choices are made. Write a plain doc a developer could design
and plan from without asking them anything. It covers all of a system, or
only the part being built. It says what and why, not how in detail. Leave
out any section the plan does not need:

- **Intent:** what and why
- **Goals**
- **Non-goals:** what it will not do
- **What it does:** the person's own high-level description of what the
  system or part does, in their words, written down together. Add use cases
  or a text diagram (Mermaid or ASCII) only where they help.
- **Constraints:** limits it must respect, including what it must never do
- **Interfaces and architecture:** only the parts that needed a decision:
  the interfaces people will use (a command, a screen, a data shape) and the
  main pieces and how they connect. Name, inputs, output, one line on what it
  does. No code. A simple or obvious part is left out.
- **Decisions:** only what was chosen, as they chose it, with a reason only
  where the plan needs it. No options that were rejected. Include what the
  sweep settled that the plan needs. Leave out Known items the code already
  shows and Not needed ones. Your own calls are marked `my call`

Title: choose it from the concept, a minimal kebab-case verb and noun that
says what it does, such as `export-csv`. Start the doc with `# Concept:
<title>`. Every later skill uses the title unchanged: the folder, the plan
heading and the branch.

Save it as `concept.md` in a folder named for the title, at `concept-dir`.
The plan and the build record will live there too. A new request whose title
is taken: ask whether to revise that concept or pick another title. Say
where. Do not commit it unless asked.

## 6. Check for blockers to planning

Reread the doc as the planner would. A blocker is anything the planner would
have to ask the user before it could even start. Ask each one now, one at a
time, and edit only the lines that change. Anything `ap-plan` can decide
itself is not a blocker. None: say `No blockers to planning.`

## 7. Hand over, then stop

- Reread the doc once before you show it, and cut any point made twice.
- Give the path and a short list of your `my call` items for them to check.
- Changes asked: edit the doc.
- Say: `Concept written: <folder>/concept.md. Nothing built.` Then stop. They
  decide when to change it or move on.

## Never

- Write code of any kind before the user ends this skill (step 2), in the doc
  or outside it: product code, tests, examples, scaffolding or config. Define
  interfaces, never bodies. Install anything or create a project. Reading and
  exploring are fine.
- Write out a design for an obvious or simple part.
- Overwrite a doc that exists. Edit only the lines that need to change.
- Write the doc in anything but plain English: short sentences, everyday
  words. Explain a term the user did not use once, in a few words.
- Fill in a default silently. A default they never heard cannot be rejected.

Writes one concept doc and changes nothing else.
