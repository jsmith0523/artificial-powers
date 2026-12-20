# Artificial Powers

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
| `ap-define` | what you want to build | Asks questions one at a time, plays your answers back, settles the few design choices that matter. Stops at your approval. | `concept.md` |
| `ap-plan` | the concept folder | Turns the concept into files, exact interface definitions and tasks, with one test case per task. Stops at your approval. | `plan.md` |
| `ap-implement` | the concept folder | Writes the test, then the code, task by task. Retries a failing task up to a cap, then stops. One fresh review of the whole branch at the end. Pushes and opens a merge request only if you ask. | code, tests, `ledger.md`, `failure-<N>.md` |

All files for one piece of work live in one folder named for the concept, such
as `docs/export-csv/`. The same title is used for the plan heading and the
branch.

Only `ap-implement` writes code. `ap-define` and `ap-plan` define interfaces
(signatures, never bodies) and one plain-sentence test case per task. This keeps
the thinking and the typing apart, so the model that thinks best can plan and a
cheaper model can implement.

## How to use them

1. `/ap-define build a CSV export for reports`. Answer its questions. Review
   `concept.md`. Say yes.
2. `/ap-plan docs/export-csv`. Review `plan.md`. Say yes.
3. `/ap-implement docs/export-csv`. It works on a branch and leaves the result
   for you to review. Add `mr` to also push the branch and open a GitLab merge
   request.

Each skill stops and says what to run next. You start every step.

### Options

Settings that change how the skills operate can go in a `## Artificial Powers`
section of your repo's `AGENTS.md`, as `key: value` lines. This lets each
repository decide how it works. Order of precedence: call argument, the plan's
`Execution` line, `AGENTS.md`, default.

| Key | Values | Default |
|---|---|---|
| `concept-dir` | path using `<title>` | `docs/<title>/` |
| `commits` | `step`, `task`, `group`, `never` | asked by `ap-plan` |
| `implement` | `inline`, `subagent` | `inline` |
| `review` | `frontier`, `local`, `none` | `frontier` |
| `retries` | number of attempts | `3` |
| `workspace` | `branch`, `worktree` | `branch` |
| `base` | branch for the merge request | the plan's, else upstream |
| `mr` | `ask`, `never` | `ask` |

`ap-plan` offers to save the options you answer to `AGENTS.md`. It only writes
the file if you say yes. The skills also read your commit message rule and
branch naming rule from `AGENTS.md`.

### Install

Copy the folders in `skills/` into `~/.claude/skills/` (all projects) or
`.claude/skills/` (one project). Each skill sets `disable-model-invocation`, so
Claude never loads one unless you call it. If you rename or remove a skill,
delete the old folder.

## Design decisions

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
- **Off by default.** Subagents, worktrees and a separate reviewer are options.
  The default is one agent, in one branch, working through the plan.
- **No code before implementation.** The plan defines interfaces and one case
  per task, not code. All tests and code are written in `ap-implement`.
- **The concept doc is requirements-level.** It is written with you, in your
  words, and leaves detailed design to the plan.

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
- **Subagents and worktrees are off by default.** Multi-agent setups cost many
  times the tokens of a single agent, and most coding tasks have few parts that
  can run in parallel ([Anthropic's multi-agent research
  post](https://www.anthropic.com/engineering/multi-agent-research-system);
  see also Cognition's "Don't Build Multi-Agents"). Worktrees are only for
  several agents committing at the same time.
- **A fresh context for writing the test.** With `implement=subagent`, the test
  is written by a separate context from the code, so the test is not shaped by
  the implementation. This is my reasoning, not a tested result. The evidence
  for using a fresh implementer per task is weak, which is why it is an option.

### Frontier planning, local implementation

The workflow assumes you may plan with a frontier model and implement with a
local open-weight model. A weaker implementer needs a precise interface, one
clear case, and a test that decides pass or fail. That is what the plan gives
it. It is also why failures stop and write a note instead of looping.
