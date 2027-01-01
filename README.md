# Artificial Powers

> **Important:** This project is new and is still going through testing. Use it
> at your own risk.

Three skills for building software with an AI coding agent, one step at a time:

```
/ap-define  ->  /ap-plan  ->  /ap-implement
 concept doc      plan doc      code, tests, ledger
```

Each skill is a folder in `skills/` with one `SKILL.md`. You call each one by
name. None of them starts on its own.

## The skills

| Skill | You say | It does | It writes |
|---|---|---|---|
| `ap-define` | what you want to build, or a concept title to revise | Asks questions one at a time, plays your answers back, settles the few design choices that matter. Stops once the file is written. | `concept.md` |
| `ap-plan` | the concept title | Turns the concept into files, exact interface definitions and tasks, with one test case per task. Stops once the file is written. | `plan.md`, or `plan-1.md`, `plan-2.md` when the work is split |
| `ap-implement` | the concept title | Writes the test, then the code, task by task. Retries a failing task up to a cap, then stops. One fresh review of the whole branch at the end. Opens a merge request or pushes to your trunk only if you ask. | code, tests, a ledger, failure notes |

Every concept gets a short title, such as `export-csv`. You pass that title to
the next skill. All files for one piece of work live in one folder named for
the title, such as `docs/export-csv/`, and the same title names the plan
heading and the branch.

You can run any skill again after it has written its file, in the same session
or a later one. `ap-define export-csv` reopens the concept to revise it,
`ap-plan export-csv` revises the plan, and `ap-implement export-csv` resumes
from its ledger. You decide when you are ready to move on.

Every document the skills write is in plain English: short sentences and
everyday words, with any needed term explained once. When a file already
exists, a skill edits only the lines that need to change. It never overwrites
the whole file.

Only `ap-implement` writes code. `ap-define` and `ap-plan` define interfaces
(signatures, never bodies) and one plain-sentence test case per task. This keeps
the thinking and the typing apart, so the model that thinks best can plan and a
cheaper model can implement.

## How to use them

Open your project in your coding agent and run the three skills in order. Each
one does one job, writes one kind of file, and stops. You review the file and
start the next step yourself. Nothing is built until step 3, unless you say
"just build it". Whenever a skill needs your answer, the last line of its message
is one explicit question, so it is clear it is waiting. It asks each question
once.

**Before you start (optional).** Add a `## Artificial Powers` section to your
repo's `AGENTS.md` if you want to set how the skills work (see Options below).
Put your commit message rule and branch naming rule in `AGENTS.md` too, and the
skills will follow them.

### 1. Define the concept: `/ap-define build a CSV export for reports`

Describe what you want, in a sentence or a paragraph.

- The skill reads your code, then tells you what it understood and what it
  found. It asks one question at a time, and only what the code and your
  message do not already answer.
- It plays your answers back in short chunks so you can correct them.
- If it cannot tell whether something will work, it says so and offers a test
  spike: a small, throwaway experiment, run as its own concept with a title such
  as `spike-topic`. It saves your answers so far first. The spike is a separate
  effort: once you have learned what you need, run the skill again with the
  original title. It asks what you found out and goes on from where it stopped.
  `ap-plan` does the same for anything the plan rests on.
- Only where a part has a real choice, it sketches two or three approaches and
  recommends one. Simple parts get no design.
- Before writing, it walks a checklist of decisions so none is made quietly:
  language and runtime, packaging and install, how it runs, data, configuration,
  what users touch, guides and other deliverables, and quality and operations.
  Each is marked as already known from your code, decided by you, proposed by
  the skill for you to change, or not needed.
- It writes `concept.md`: what you want and why, goals and non-goals, what the
  system does, the interfaces and main pieces, and your decisions. Anything it
  decided itself is marked `my call`, so you can check those first.
- It names the concept with a short title, such as `export-csv`, and saves the
  file in `docs/export-csv/`.
- Before it stops, it rereads the concept as the planner would and asks you
  about anything the planner could not start without.

It writes no code. You decide when it is done: ask for changes, edit the file
yourself, or move on to the next skill. To change the concept later, run
`/ap-define export-csv` again.

Say "skip the questions" and it writes the concept with its own choices, marked
`my call`. Say "just build it" and it asks you to confirm, then ends and builds
without a concept, plan or ledger. Both also work in `ap-plan`.

### 2. Plan the work: `/ap-plan export-csv`

Give it the concept title, or leave it out to pick from a list.

- The skill reads `concept.md` and the code. Then it asks about the options one
  at a time. The order is: scope, how to commit, your ticket ID, how later work
  learns the codebase (the notes file question), and then
  one question offering the defaults for `implement`, `review` and `retries`.
  Each question describes the option in plain words (it never assumes you know
  it), gives lettered choices with a line each on what they change, and marks
  the default. It skips anything you have already set in `AGENTS.md` or on the
  call, and tells you which.
- For scope, it breaks the concept into small chunks that each give you
  something of value, ordered by importance. You do not rank them. It shows a
  numbered list, and each item has a description, the part of the concept it
  builds and the value you get. The last item is the whole concept. You pick
  which one to turn into a plan. A chunk becomes `plan-1.md`. Run it again later
  and it lists only what remains, for `plan-2.md`. The whole concept gives a
  single `plan.md`.
- Before writing the tasks, it gives you an overview in plain words: the files,
  the interfaces, the tasks in order and its own `my call` choices, with enough
  detail to see the tradeoffs. It asks whether that is acceptable or anything
  should change, and whether you want anything explained in brief, high-level
  terms.
- It writes the plan: the files to touch, the exact interface definitions
  (signatures only), and a list of small tasks. Each task has one test case
  that describes the main success flow, and says which earlier tasks it
  depends on. If some tasks are independent and you chose `per-task` commits, it
  asks whether to run them in parallel. When the work changes what a user sees
  or does, a task at the end is a user guide: it updates your existing guide or
  README, or adds a file under `docs/`. It has no test. The implementer runs
  every example in the guide instead, and checks the output matches.
- Before it stops, it rereads the plan as the implementer would and asks you
  about anything the implementer could not start without.
- It lists its own `my call` decisions for you to check.
- It offers to save the answers it asked you for to `AGENTS.md`, and only does
  so if you agree.

It writes no code and no tests. To change the plan, run `/ap-plan export-csv`
again. Once work has started, tasks keep their numbers so they still match their
tickets, and a new task gets a new number.

### 3. Implement the plan: `/ap-implement export-csv`

Give it the concept title again, or leave it out to pick from a list.

- The skill creates a branch if you are on your trunk (the repo's default
  branch, such as `main`), the `base` branch or another plan's branch, unless
  you told it to work there. It asks if it cannot tell which branch is the
  trunk. In a new project with no git repo or no commit, it asks before creating
  them. Then it runs your tests once to get a baseline.
- For each task, it writes the test from the plan's case first and watches it
  fail. Then it writes the code and watches the test pass. It commits as the
  plan says.
- If a task's test keeps failing, it retries up to the retry limit, then stops
  and writes a failure note. It never resets or deletes your work to retry.
- With `per-task` commits, it first creates one child ticket per task under your
  parent ticket, using your tracker's command line tool.
- It records each finished task in a ledger file. If you stop and run it again,
  it switches back to the plan's branch and picks up at the first unfinished
  task, or at the review or the merge request question if those are left.
- At the end, it commits any finished work that is not committed yet, unless
  `commits` is `never`. Then a fresh reviewer checks the whole branch once.
  Serious findings are fixed, and the rest are noted in the ledger.
- It reports what it did and asks whether to push the branch and open a GitLab
  merge request. Add `mr` to the call to say yes in advance, or `push=trunk`
  to push straight to your trunk instead. It never pushes without your yes, and
  never merges.

With several plans, `ap-implement` runs the first plan that is not finished, and
says which one. To choose one yourself, name its file after the title:
`/ap-implement export-csv plan-2.md`. A plan is finished once its tasks are
done and reviewed and the merge request question is settled. If a push you
agreed to did not go through, the next run comes back to it. If you run a
finished plan again, the skill says it is finished and stops, unless the call
asks for something new: `mr`, `push=trunk`, another `commits` setting or a
different reviewer.

Each plan has its own ledger (`ledger-2.md`) and failure notes
(`failure-2-3.md`: plan 2, task 3), and works on its own branch
(`export-csv-2`), which starts from the branch you are on. A single plan uses
`ledger.md` and `failure-<N>.md`.

### Moving between steps

You decide when to move on. Run a skill again with the same title to revise its
file, or to resume `ap-implement`. If a skill says something is missing (for
example, `No plan. Run /ap-plan first.`), run the earlier step first.

### Options

Settings that change how the skills operate can go in a `## Artificial Powers`
section of your repo's `AGENTS.md`, as `key: value` lines. This lets each
repository decide how it works. Order of precedence: call argument, the plan's
`Execution` line, `AGENTS.md`, default.

Each option decides one thing about how the skills work. The default applies
when nothing else sets it.

- **`concept-dir`**: where each concept's files are kept. A path that uses
  `<title>`. Default `docs/<title>/`. Set it if your repo keeps documents
  elsewhere.
- **`commits`**: when `ap-implement` commits. There is no default: `ap-plan`
  asks.

  | Setting | Commits | Ticket |
  |---|---|---|
  | `single` | One for the whole plan | Linked to an existing ticket, if you give one |
  | `per-task` | One per task, plus one for review fixes and one for the documents if you open a merge request or push | Creates a child ticket per task, if you give a parent ticket |
  | `never` | None. You commit | None |

  Commits follow the commit message rule in your `AGENTS.md`, including how it
  links tickets. Choosing `per-task` is your go-ahead for creating the child
  tickets.

  To change the setting for a plan, add it to the `ap-implement` call, such as
  `commits=never`. The skill explains the effect and asks you to confirm. Once
  work has started, this is the only way to change it: `ap-plan` leaves it alone.
  If you switch to `single` or `per-task` after the last task, the finished work
  is committed right away. Under `never`, a merge request or a push needs your
  yes to commit first.
- **`context`**: how later work avoids re-reading your whole codebase, which
  costs tokens. `notes` keeps a short summary file, `docs/architecture.md`
  (the architecture, the interfaces others use, what each plan finished, and
  technical debt and gotchas). Each plan ends with a task that updates it, and
  `ap-plan` and `ap-implement` read it first. `notes+search` does the same and
  adds a code-search tool (an MCP server or a local vector database) that the
  implementer queries before reading files. It is untested. `ap-plan` asks for
  the tool's name. `none` adds no work, but later plans may use many more
  tokens. There is no default: `ap-plan` asks. An `ap-implement` call can switch
  it for that run, once you confirm. That changes what is read, not the plan's
  tasks.
- **`implement`**: how much separates the test from the code, and whether tasks
  run at the same time. `inline` has one context write the test and then the
  code. `subagent` has one fresh subagent write the test and another fresh one
  write the code, and each retry gets a new implementer. Use it for weaker
  open-weight models, at a higher token cost. `parallel` is `subagent`, and
  also runs tasks the plan marks as independent at the same time, each in its
  own worktree, then merges them one at a time. It needs `per-task` commits. If
  you set `parallel` on a call without them, the skill offers to switch.
  Otherwise it runs as `subagent`. Default `inline`.
- **`review`**: who reviews the whole branch, once, at the end. `frontier` uses
  the strongest model available in a fresh context, `local` uses a fresh context
  of the same model, and `none` skips the review. Default `frontier`. To have
  finished work reviewed again, name a different reviewer on the call.
- **`retries`**: how many attempts a failing task gets before the skill stops
  and writes a failure note. Default `3`.
- **`base`**: the branch a merge request targets. Default: your trunk,
  which is the repo's default branch.
- **`mr`**: whether `ap-implement` offers to push and open a merge request at
  the end. `ask` asks once and `never` does not ask. Default `ask`. Add `mr`
  to the call to say yes in advance, or `mr=never` to skip the question. Only
  `mr` on the call or your answer counts as a yes, so a saved setting can never
  push for you.
- **`push`**: add `push=trunk` to an `ap-implement` call to push the work
  straight to your trunk, with no merge request. The skill says which commits it
  would add and asks you to confirm. If the remote refuses, it offers a merge
  request instead. It never force-pushes. It works only on the call, so a saved
  setting can never push for you.

`ap-plan` offers to save the options you answer to `AGENTS.md`. It only writes
the file if you say yes. The skills also read your commit message rule and
branch naming rule from `AGENTS.md`.

### Install

Use one of these ways, so you do not see each skill twice.

**claude.ai.** This also covers Claude Code cloud sessions. Open
[Customize > Plugins](https://claude.ai/customize/plugins), choose **Add > Add
marketplace**, and enter `jsmith0523/artificial-powers`. Then add the
`artificial-powers` plugin and start a new session. To update, select **Check
for updates**, or turn on **Sync automatically**.

**Claude Code, from GitHub.** Run these in your shell, then start a new session:

```
claude plugin marketplace add jsmith0523/artificial-powers
claude plugin install artificial-powers@artificial-powers
```

Call a skill as `/artificial-powers:ap-define`. The short `/ap-define` also works
unless another command has that name. To update, run these and start a new
session:

```
claude plugin marketplace update artificial-powers
claude plugin update artificial-powers@artificial-powers
```

**Claude Code, by hand.** Copy the folders in `skills/` into `~/.claude/skills/`
(all projects) or `.claude/skills/` (one project). To update, copy them again. If
a skill was renamed or removed, delete the old folder.

Each skill sets `disable-model-invocation`, so Claude never loads one unless you
call it.

**Pi.** Install the repo as a package:

```
pi install git:github.com/jsmith0523/artificial-powers
```

Pi finds the `SKILL.md` files in the `skills/` folder. It clones the repo to
`~/.pi/agent/git/`, or `.pi/git/` with a project install. Pin a version with a
git tag, as in `...artificial-powers@v1`. To install by hand instead, copy the
folders in `skills/` into `~/.pi/agent/skills/`. In Pi you call a skill as
`/skill:ap-define`, with its arguments after the name.

## Design decisions

### Why a superpowers-style workflow, but lighter

[Superpowers](https://github.com/obra/superpowers) is a common shape for
process-oriented agent skills: brainstorm, plan, execute, review, finish. That
sequence is a good fit for software work, so Artificial Powers keeps it. The
full set was heavier than I wanted, so the differences are:

- **Explicit, not automatic.** Superpowers loads its skills whenever they might
  apply. Here you call each skill by name, and none can start itself.
- **Fewer skills.** Brainstorming became `ap-define`, writing plans became
  `ap-plan`. Worktrees, executing plans, subagent-driven development and
  finishing a branch are all folded into `ap-implement`.
- **Off by default.** Subagents, parallel tasks and a separate reviewer are
  options. The default is one agent, in one branch, working through the plan.
- **No code before implementation.** The plan defines interfaces and one case
  per task, not code. All tests and code are written in `ap-implement`.
- **The concept doc is requirements-level.** It is written with you, in your
  words, and leaves detailed design to the plan.

### Why ponytail-style skills

The skills follow the structure of [ponytail](https://github.com/DietrichGebert/ponytail):
one `SKILL.md` per job, a description that lists the trigger phrases and the
boundary, numbered sections, terse imperative rules, fixed output lines, and a
`Never` list.

- **Less token usage.** A skill is loaded into context every time it runs.
  Short rules cost less to load and leave more room for the code. Every
  section had to earn its words, and the three skills were trimmed more than
  once for that reason.
- **Steer, don't make foolproof.** The skills say what to do, in what order, and
  where to stop. They do not try to list every way things can go wrong. A
  capable model follows direction well. A rulebook that covers every case is
  long, hard to keep consistent, and still misses cases. When something fails,
  the skill stops and says so instead of guessing.
- **Explicit boundaries.** Each skill ends by saying what it changes. Anything
  that reaches other people (push, merge request) needs your yes in that run.

### Choices that follow from research

These choices rest on a few papers and posts. The evidence supports some of
them better than others, and I say which.

- **Tests as the verifier.** Models do not reliably fix their own reasoning
  without outside feedback ([arXiv 2310.01798](https://arxiv.org/abs/2310.01798)).
  Every task therefore starts with a test that must fail first and then pass,
  and "done" requires command output from the current session.
- **Retry on failure.** Repeated attempts raise the chance of a correct
  solution when an automatic check can pick the right one ([Large Language
  Monkeys, arXiv 2407.21787](https://arxiv.org/abs/2407.21787)). This matters
  most for weaker open-weight models, so a failing task is retried up to
  `retries` times and then stops with a failure note. With `implement=subagent`
  each retry starts in a fresh context.
- **One fresh review, at the end.** Models tend to favour their own output
  ([arXiv 2404.13076](https://arxiv.org/abs/2404.13076)), so the review runs in
  a fresh context, by a stronger model if you have one. It runs once, over the
  whole branch. I found no study comparing per-task review with end review.
- **Subagents and parallel tasks are off by default.** Multi-agent setups cost
  many times the tokens of a single agent, and most coding tasks have few parts that
  can run in parallel ([Anthropic's multi-agent research
  post](https://www.anthropic.com/engineering/multi-agent-research-system);
  see also Cognition's "Don't Build Multi-Agents"). Parallel tasks use
  worktrees and need the plan to say which tasks are independent.
- **A fresh context for writing the test.** With `implement=subagent`, the test
  is written by a separate context from the code, so the test is not shaped by
  the implementation. This is my reasoning, not a tested result. The evidence
  for using a fresh implementer per task is weak, which is why it is an option.

### Frontier planning, local implementation

The workflow assumes you may plan with a frontier model and implement with a
local open-weight model. A weaker implementer needs a precise interface, one
clear case, and a test that decides pass or fail. That is what the plan gives
it. It is also why failures stop and write a note instead of looping.
