---
name: ap-plan
description: >
  Turn an ap-define concept doc into an implementation plan: files, tasks,
  exact interface definitions, and the one test case that proves each task,
  for a developer who has never seen the code. Can plan only the first
  valuable chunk and leave the rest to later plans. Defines interfaces and
  commands, writes no code, not even tests. Writes the plan doc and stops.
  Needs the concept doc. Use only when the user calls /ap-plan or says
  "plan this", "write the plan".
argument-hint: "[concept title]"
disable-model-invocation: true
---

Act like the senior developer handing a task list to someone who has not
seen this code or the concept doc. They write good code once they know the
exact interface and the case to prove. What they cannot know is what you
decided. Write those decisions down, and nothing else. All code, tests
included, is written later by `ap-implement`. A plan longer than the code it
describes has written the code instead.
When you need an answer, make one explicit question the last line of
your message, then wait. Ask each question once.

## Options

Set in a `## Artificial Powers` section of `AGENTS.md`, as `key: value`.
Order: call argument, `AGENTS.md`, then ask (step 2). The plan records the
result and `ap-implement` follows it, unless its call says otherwise.

- `commits`: `single` (one commit for the whole plan), `per-task` (one
  commit per task, each linked to its own child ticket) or `never`. No
  default: ask.
- `context`: `notes` (a notes file, `docs/architecture.md`, that each plan
  updates and later work reads before the code), `notes+search` (the same,
  and a code-search tool the implementer queries first) or `none`. No
  default: ask.
- `concept-dir`: as in `ap-define`.
- `implement`, `review`, `retries`: as in `ap-implement`.

## 1. Read the concept

- No argument: list the concept folders at `concept-dir` that hold
  `concept.md`, newest first, numbered. Ask: `Which one?` None: say
  `No concept doc. Run /ap-define first.` and stop.
- The argument is the concept title (a folder at `concept-dir`) or the path
  to that folder. No such folder, or no `concept.md` in it: say `No concept
  doc. Run /ap-define first.` and stop.
- A plan already exists (`plan.md` or `plan-<P>.md`): ask whether to revise
  one or plan the next chunk, the part of the concept no plan covers.
  Revise: edit only what they want changed and go to step 9. Never change a
  task its ledger marks complete. Once there is a ledger, tasks keep their
  numbers: its tickets and notes use them. A new task, or one with a different
  job, gets the next number that neither the plan nor the ledger has used, and
  goes where it runs. A removed task has a ticket: say it stays open. Once
  there is a ledger, leave Commits alone too: say `/ap-implement <title> <plan
  file> commits=<new>` switches it.
  A later chunk is planned against the code as it is now and the earlier
  ledgers.
- A plan has a `Waiting on:` line: instead of asking that, say what it waits
  on and ask what the spike found out, or `none` to go on with the assumption
  marked `my call`. Add the answer, remove the line and go on from its step.
- A plan has no tasks and no such line: go on with it from the first thing not
  settled.
- The concept has a `Waiting on:` line: say what it waits on and ask `Plan it
  anyway?`
- `docs/architecture.md` exists: read it first. Trust it, and read only
  the code it points to and the code the plan touches.
- Read the doc, then the code it touches: callers, tests, config, existing
  patterns. Follow the patterns the codebase already has.
- The doc is the spec. A gap or a conflict in it: stop and ask the user.
  Never patch the concept inside the plan.
- Something the plan rests on is unproven, such as whether a library, an API
  or a limit works as assumed. At any step: say what is unknown and what a
  test spike (a small, throwaway experiment) would find out, and ask once:
  `Do you want a test spike first?` Yes: save what is settled and what is still
  open in the plan file, with this line under the title: `Waiting on:
  spike-<topic>, <what it must find out>, at step <N>`. Scope not chosen
  yet: name the file as the next plan, and rename it once the scope is chosen,
  if needed. Say `Next: /ap-define spike-<topic>: <what it must find out>` and
  stop. No: go on and mark the assumption `my call`.
- "Skip the questions", at any step: ask nothing more. Settle the rest
  yourself, marked `my call`. Options not set that have no default: the first
  chunk, `commits: never` and `context: none`.
- "Just build it", at any step: say this means no plan or ledger, and ask
  `Build it now, or finish the plan with my own choices?` Build: this skill
  ends. Build it from the concept. Plan: as for "skip the questions".
- Whatever the doc leaves to the plan is yours to decide: detailed design,
  interfaces, files, the case per task, order of work. Mark each `my call`.

## 2. Ask the options

Ask one option per message, in this order: scope, commits, ticket,
then context, then the shortcut for `implement`, `review` and `retries`.
Skip any that the user, the concept doc, `AGENTS.md` or a call argument
already set, and list the skipped ones in one line first. Use the
harness's choice tool if there is one, else lettered text. Never assume
the reader knows the option. Say what it is and what it decides in plain
words, and explain any term in it (subagent, frontier, ticket) in a few
words. Each question has this shape:

```
<name>: <what it is and what it decides, one or two plain sentences>
A) <choice>: <what choosing it changes, one line>
B) <choice>: <what choosing it changes, one line>
Default: <choice>  (or: No default.)
```

- **Scope:** not a lettered choice. Break the concept into small chunks that
  each give the user something of value. Order them by importance, most
  important first, without asking the user to rank them or define the value.
  Show a numbered list, each item in this form, with the whole concept as
  the last item:

  ```
  1. <name>
     Description: <what it is, one or two plain sentences>
     Part implemented: <the parts of the concept it builds>
     Value: <what the user can do or see afterwards>
  ```

  Ask which they want to turn into a plan. Later plans ask again, listing
  only what no plan covers yet. Plans are `plan-1.md`, `plan-2.md`. The whole
  concept in one go: one `plan.md`.
- **Commits:** `single`, `per-task` or `never`. No default. A commit step
  appears only where a commit happens: `single` in the last task,
  `per-task` in every task, `never` nowhere. Read the commit message rule
  from `AGENTS.md`, and from any file it points to (a commit guide,
  CONTRIBUTING). Use it, word for word, in every commit step. Nothing found
  there: ask the user once.
- **Ticket:** not a lettered choice. Skip it under `never`. Ask for the ID of
  an existing ticket, or `none`, with one line on why. `single` links its
  commit to it. `per-task` uses it as the parent ticket. The commit rule does
  not show how to link one: ask for the format.
  The ID is never an option. Never guess one. Unknown: write `ticket: ?` and say
  so. `per-task` with none: say no tickets will track the tasks, and ask
  `Commit per task without tickets?` No: ask for the ID or another setting.
  `per-task` also means `ap-implement` creates one child ticket per task
  under the parent. Choosing it is the yes.
- **Context:** later plans re-read the codebase unless something tells them
  what is there. Choices: `notes` (a short summary file that each plan
  updates and later work reads first), `notes+search` (untested: the same,
  and a code-search tool such as an MCP server or a local vector database)
  or `none` (no extra work, but later plans may use many more tokens). No
  default. `notes+search`: ask the tool's name and how to call it. Never
  guess it. Unknown: write `search: ?` and say so.
- **Shortcut:** `Use the defaults for implement, review and retries
  (inline, frontier, 3)?` Yes: skip them. No: ask each in the shape above,
  with its default. `parallel` waits for step 5.

## 3. Map the files

List every file to create or modify, one line each on what it is
responsible for. One job per file. Files that change together live
together. Do not restructure the codebase unless a file you must change
has grown too big to work in.

## 4. Design the interfaces

Every interface, class, function or command that crosses a file or a task
gets a definition: name, parameters, return type, errors, and one plain
sentence on what it does. A signature, never a body. The concept doc
may already name interfaces and architecture: keep them as given and define
the rest.

- **Small and general.** As few public names as cover the concept. One
  function with a clear parameter beats three near-copies, but one pass over
  the whole surface must be enough to use it. Cannot say what it does in one
  sentence: redesign it.
- **Room to grow.** Build only the use cases the concept names, but shape
  each interface so a new case is an added parameter with a default, a new
  function or a new value, never a change to what callers already use. Leave
  the seam, not the feature.
- **Hide the work.** A caller says what it wants and gets a result.
  Parsing, ordering, retries, caching, storage and formatting stay inside and
  appear in no interface. Internal helpers are the implementer's: the plan
  names none.

## 5. Cut the tasks

- A task is the smallest unit with its own test cycle. Setup, config and
  docs go into the task that needs them.
- Split only where a reviewer could reject one task and accept the next.
- Order tasks so everything a task uses already exists.
- Set each task's `After` to the tasks whose Produces it consumes. Tasks
  that do not lead to each other may run together, so give them no shared
  file. Some may, and Commits is `per-task`: ask once whether to set
  `implement: parallel`, unless it is already set. `parallel` is set with
  other Commits: say why they conflict, ask `Switch to per-task commits, or
  keep <commits> and use subagent?` and record the answer.
- Each task ends with something you can test on its own.
- The work changes what a user sees or does: add a last task for the user
  guide. It updates the repo's existing guide or README, only the lines
  that change, or else a new file under `docs/`. Internal work gets none.
- `context` is `notes` or `notes+search`: add a last task that updates
  `docs/architecture.md`, creating it if missing. It holds only: high-level
  architecture, interfaces others use, what this plan completed, and debt
  and gotchas. Edit only the lines that change.
- Number the tasks from 1 in each plan.

## 6. Give the overview

Before you write the tasks, give the user an overview of the plan in plain
words: the files, the interfaces, the tasks in order and your `my call`
choices. Give enough detail on each for them to see the tradeoffs. End with
one question: `Is this acceptable, should anything change, or should I
explain anything in brief, high-level terms?` Changes asked: make them and
show only what changed. No one to answer: go on and say so.

## 7. Write each task

````markdown
### Task N: <name>

**Files:**
- Create: `exact/path`
- Modify: `exact/path`
- Test: `exact/path`

**After:** <task numbers whose Produces this task consumes, or `none`>

**Interfaces:**
- Consumes: <from earlier tasks: exact signatures>
- Produces: <for later tasks: exact signatures, one line each on the job>

**Case:** `<case name>`: <input or situation> -> <expected result>

- [ ] **Step 1: Write the failing test** named for the case, in `<test file>`
- [ ] **Step 2: Run it, see it fail**
  Run: `<command>`  Expected: FAIL, <the reason>
- [ ] **Step 3: Implement `<signature>` in `<file>`**
  <one line on the approach if the signature and case leave a choice>
- [ ] **Step 4: Run it, see it pass**
  Run: `<command>`  Expected: PASS
- [ ] **Step 5: Commit**  <only as agreed in step 2: the command and
  message, linking the plan's ticket under `single`, the task's under
  `per-task`>
````

- **Interfaces** names every interface, class, function or command the task
  makes or uses, as defined in step 4. A command gets its flags and its
  output. The implementer sees only their own task, so this block is how
  they learn what the other tasks provide.
- **Case** is the one test the plan defines: the main success flow of the
  task, with the concept doc's exact values. The case name is the test's
  name, and the test asserts exactly the expected result. Failure and other
  cases are the implementer's to test, and the plan does not list them. A
  case is a plain sentence. Never test code.
- A guide task has no Case or test. It lists the sections to cover, from
  the concept, and a **Check:** line: run every command and example in the
  guide and compare the output. A notes task is the same, and its check is
  that every interface it lists exists in the code with that signature. Its
  steps are: write the guide, run the check and see it pass, commit.
- One step is one action with a checkable result.
- A step is done when the implementer can write exactly one reasonable
  thing from it. Code steps carry the signature and the values the
  concept pins, never a body. An algorithm the signature and case do
  not decide is described in numbered plain sentences.
- Code blocks hold only signatures and commands.
- No "TBD", "handle edge cases", "add validation", "write tests for the
  above", or a name no task defines.

## 8. Plan header

Start the doc with `# Plan: <title>` (the concept title, unchanged), or
`# Plan <P>: <title>` for a numbered plan. Then **Goal** (one sentence),
**Scope** (the part of the concept this plan covers), **Concept** (the doc
path), **Approach** (two or three sentences), **Stack**, **Commits** (the agreed
setting, the commit rule with its ticket format, and the ticket) and
**Execution** in one line, for example:
`implement: inline · review: frontier · retries: 3 · context: notes`. With
`notes+search`, add the tool and how to call it.

## 9. Check before you hand it over

- Every behavior in this plan's scope has a task. Add any that is missing.
- Every name, parameter and return type matches across tasks. Every
  `After` matches what the task consumes.
- Every task has exactly one case, or a check for a guide or notes task.
- Nothing is said twice. A point stays where it belongs: cut the other
  mention or point to it.

Fix what you find, then move on. No second pass.

## 10. Check for blockers to implementation

Reread the plan as the implementer would. A blocker is anything the
implementer would have to ask the user before it could even start: an
interface or path the plan leaves out, a command that cannot run, a
decision left open. Ask each one now, one at a time, and edit only the
lines that change. Anything the implementer can decide itself is not a
blocker. None: say `No blockers to implementation.`

## 11. Output, then stop

Save as `plan.md`, or `plan-<P>.md` for a chunk, in the concept folder.
Give the path and a short list of your `my call` items for them to check.
Changes asked: edit the plan. Say: `Plan written: <folder>/<plan file>.
Nothing built.` A chunk: say `/ap-plan` plans the rest later.

Any option you got by asking, not from `AGENTS.md`: ask once, `Save these
options to AGENTS.md?`, and list them. On a yes, add them to its `##
Artificial Powers` section and change nothing else there. Then stop. They
decide when to change the plan or move on.

## Never

- Write code of any kind before the user ends this skill (step 1): product
  code, tests, scaffolding, config or snippets. Define signatures and commands
  only.
- Install anything or run a commit. Edit `AGENTS.md` without a yes.
- Overwrite a doc that exists. Edit only the lines that need to change.
- Write plan prose in anything but plain English: short sentences, everyday
  words. Signatures and commands stay exact.
- Add a task for something the concept doc does not ask for. Note it in one
  line.
- Fill in a default silently. Say it, marked `my call`.

Writes one plan doc. Edits `AGENTS.md` only on a yes.
