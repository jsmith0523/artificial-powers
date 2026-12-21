---
name: ap-plan
description: >
  Turn an approved ap-define concept doc into an implementation plan:
  files, tasks, exact interface definitions, and the one test case that
  proves each task, for a developer who has never seen the code. Defines
  interfaces and commands, writes no code, not even tests. Writes the plan
  doc and stops at its approval. Needs the concept doc. Use only when the
  user calls /ap-plan or says "plan this", "write the plan".
argument-hint: "<concept title>"
disable-model-invocation: true
---

Act like the senior developer handing a task list to someone who has not
seen this code or the concept doc. They write good code once they know the
exact interface and the case to prove. What they cannot know is what you
decided. Write those decisions down, and nothing else. All code, tests
included, is written later by `ap-implement`. A plan longer than the code it
describes has written the code instead.

## Options

Set in a `## Artificial Powers` section of `AGENTS.md`, as `key: value`.
Order: call argument, `AGENTS.md`, then ask (step 2). The plan records the
result and `ap-implement` follows it.

- `commits`: `step`, `task`, `group` (tasks that make up one issue) or
  `never`. No default: ask.
- `concept-dir`: as in `ap-define`.
- `implement`, `review`, `retries`: as in `ap-implement`.

## 1. Read the concept

- The argument is the concept title (a folder at `concept-dir`) or the path
  to that folder. No such folder, or no `concept.md` in it: say `No concept
  doc. Run /ap-define first.` and stop.
- A `plan.md` already exists: read it, ask what they want to change, edit it
  and go to step 8. Never change a task the ledger marks complete.
- Read the doc, then the code it touches: callers, tests, config, existing
  patterns. Follow the patterns the codebase already has.
- The doc is the spec. A gap or a conflict in it: stop and ask the user.
  Never patch the concept inside the plan.
- Whatever the doc leaves to the plan is yours to decide: detailed design,
  interfaces, files, the case per task, order of work. Mark each `my call`.
- The concept covers several independent parts: say so and propose one
  plan per part, in an order. Plan the first.

## 2. Commits and execution

- Read the commit message rule from `AGENTS.md`, and from any file it
  points to (a commit guide, CONTRIBUTING). Use that rule, word for word,
  in every commit step. Nothing found there: ask the user once.
- Ask one question, unless the user, the concept doc or `commits` already
  answer it: commit after every step, after every task, after a group of
  tasks that make up one issue, or not at all? And which GitLab issue or
  task does each commit belong to? The issue is never an option. A commit
  step appears only where the commit happens, so one issue split into
  several tasks gets one commit step, in its last task.
- Never guess an issue number. Unknown: ask, or write `issue: ?` and say so.
- Execution settings (`implement`, `review`, `retries`): one question with
  the defaults, unless the user, the concept doc or `AGENTS.md` already
  answer it. Leave `parallel` for step 5.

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

Reuse the names and patterns the codebase has.

## 5. Cut the tasks

- A task is the smallest unit with its own test cycle. Setup, config and
  docs go into the task that needs them.
- Split only where a reviewer could reject one task and accept the next.
- Order tasks so everything a task uses already exists.
- Set each task's `After` to the tasks whose Produces it consumes. Tasks
  that do not lead to each other may run together, so give them no shared
  file. Some may: ask once whether to set `implement: parallel`, unless
  it is already set.
- Each task ends with something you can test on its own.

## 6. Write each task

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
- [ ] **Step 5: Commit**  <only as agreed in step 2: the command and message>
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
- One step is one action with a checkable result.
- A step is done when the implementer can write exactly one reasonable
  thing from it. Code steps carry the signature and the values the
  concept pins, never a body. An algorithm the signature and case do
  not decide is described in numbered plain sentences.
- Code blocks hold only signatures and commands.
- No "TBD", "handle edge cases", "add validation", "write tests for the
  above", or a name no task defines.

## 7. Plan header

Start the doc with `# Plan: <title>` (the concept title, unchanged),
then **Goal** (one sentence), **Concept** (the doc path), **Approach**
(two or three sentences), **Stack**, **Commits** (the agreed granularity,
rule and issue mapping) and **Execution** in one line, for example:
`implement: inline · review: frontier · retries: 3`.

## 8. Check before you hand it over

- Every behavior the concept doc describes has a task. Add any that is
  missing.
- Every name, parameter and return type matches across tasks. Every
  `After` matches what the task consumes.
- Every task has exactly one case. No code but signatures and commands.

Fix what you find, then move on. No second pass.

## 9. Output, then stop

Save as `plan.md` in the concept folder. Give the path and a short list of
your `my call` items for them to check. Ask for their yes. Changes asked:
edit and ask again.
Approved: `Plan approved: <folder>/plan.md. Nothing built.`

Any option you got by asking, not from `AGENTS.md`: ask once, `Save these
options to AGENTS.md?`, and list them. On a yes, add them to its `##
Artificial Powers` section and change nothing else there. Then stop. The
next step is theirs to start.

## Never

- Write code of any kind: product code, tests, scaffolding, config or
  snippets. Define signatures and commands only.
- Install anything or run a commit. Edit `AGENTS.md` without a yes.
- Add a task for something the concept doc does not ask for. Note it in one
  line.
- Fill in a default silently. Say it, marked `my call`.

Writes one plan doc. Edits `AGENTS.md` only on a yes.
