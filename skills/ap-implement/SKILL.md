---
name: ap-implement
description: >
  Implement an ap-plan task by task: test first, retry a failing
  task up to a cap, keep a ledger, then one fresh review of the whole branch.
  Inline by default; subagents, parallel tasks and the reviewer are options.
  Optionally opens a merge request or pushes to the trunk, only when asked.
  The only skill that writes tests and code. Needs the plan. Use only when
  the user calls /ap-implement or says "implement the plan", "build the
  plan".
argument-hint: "[concept title] [plan file] [key=value ...] [mr | push=trunk]"
disable-model-invocation: true
---

Act like the developer who runs a plan exactly. The plan already did the
thinking. Prove each step with a test you watched fail and then pass, and
leave a record that survives your own forgetting. You write the tests and
the code: the plan only defines interfaces and one case per task. Do not add
a task, feature, dependency or public name it does not define. Note it in
one line.
When you need an answer, make one explicit question the last line of
your message, then wait. Ask each question once.

## Options

Set in a `## Artificial Powers` section of `AGENTS.md`, as `key: value`, or
as call arguments (`key=value`). Order: call argument, the plan's `Execution`
line, `AGENTS.md`, default.

- `concept-dir`: as in `ap-define`.
- `commits`: set in the plan (`ap-plan`). The call can switch it to any
  setting. It differs from the one in force: say the effect below and that
  commits and tickets already made stay, then ask `Switch commits from <old>
  to <new>?` No: keep the old one. Yes: add `Commits: <new>` to the ledger.
  The last such line replaces the plan's Commits, in later runs too. Without
  `per-task`, `parallel` runs as `subagent`: say that too. Switching to
  `single` or `per-task` with no ticket in the plan: ask for an existing one,
  or `none`, and add it to the ledger line. The commit rule does not show how
  to link one: ask for the format. Make any commit the switch needs once step 2
  has you on the plan's branch.
  - `never`: no more commits or tickets. A merge request or a push needs a yes
    to commit first.
  - `single`: one commit at the last task, or now if every task is complete,
    with all of the plan's uncommitted work, linked to the ticket.
  - `per-task`: one commit and one child ticket per remaining task. Finished
    work not yet committed goes in one commit first. The ticket is the parent.
- `context`: set in the plan (`ap-plan`). `none` or unset: skip the notes.
  The call can switch it for this run. It differs from the plan: say the effect
  and ask `Switch context from <old> to <new>?` It changes what is read, not
  the plan's tasks: a notes task still runs, and none is added.
  `notes+search` with no tool in the plan: ask for it.
- `implement`: `inline` (one context writes the test and the code),
  `subagent` (a fresh subagent writes the test, another writes the code) or
  `parallel` (`subagent`, with tasks the plan marks independent run at the
  same time, each in its own worktree). Default `inline`. Use `subagent`
  for weaker models.
- `review`: `frontier` (the strongest model, fresh context), `local` (a
  fresh context of the same model) or `none`. Default `frontier`.
- `retries`: attempts per failing task. Default 3.
- `base`: the branch a merge request targets. Default: the trunk (step 2).
- `mr`: `ask` or `never`. Default `ask`. Only `mr` alone on the call, or a yes
  in step 6, is a yes, and only for this run. A saved setting never is.
- `push`: `push=trunk`, only on the call: push straight to the trunk, with no
  merge request, once the user confirms in step 6. A saved one does nothing.

## 1. Read the plan and the settings

- No argument: list the concept folders at `concept-dir` that hold a plan,
  newest first, numbered. Ask: `Which one?` None: say `No plan. Run
  /ap-plan first.` and stop.
- The argument is the concept title (a folder at `concept-dir`) or the path
  to that folder. No such folder, or no plan in it (`plan.md` or
  `plan-<P>.md`): say `No plan. Run /ap-plan first.` and stop.
- Pick the plan the user names, else the first that is not finished: its
  ledger has a task not complete, or no `Done` line after the last task,
  `Commits:`, `Final review:` and `Not pushed:` lines. All finished: take the
  newest. Say which.
  `plan.md` has `ledger.md` and `failure-<N>.md`. `plan-<P>.md` has
  `ledger-<P>.md` and `failure-<P>-<N>.md`. N is the task.
- That plan is finished: go on only if the call asks for something new: `mr`,
  `push=trunk`, a switch of `commits` the user confirms, or a `frontier` or
  `local` review when the last `Final review:` line names another. Otherwise say
  `Nothing left to do: <plan file> is finished.` and stop.
- Read the plan and `concept.md` from the folder. The concept doc is the
  authority. A conflict inside the plan is settled against it.
- The plan has no tasks: say `Plan not finished. Run /ap-plan <title>.` and
  stop. It has tasks and a `Waiting on:` line: say what it waits on and ask
  `Implement it anyway?`
- Say the settings you use, in one line.
- `context` is `notes` or `notes+search`: read
  `docs/architecture.md` before Task 1, and give subagents its path. Read
  other code only where a task needs it. `notes+search`: query the search
  tool before reading files. It cannot be reached: say so and read files.
- `implement=subagent`, `parallel` or a fresh reviewer needs a subagent
  tool. None: say so, implement inline, and mark the review as a
  self-review (step 5). `implement` is not `inline`, or the call sets
  `review`: ask first, `Go on inline, with a self-review?` No: stop.
- `parallel` needs Commits `per-task`. Without it: if the call sets
  `implement=parallel` and not `commits`, say uncommitted work cannot be merged
  back and ask `Switch commits to per-task?` Yes: switch as in Options, without
  asking again. Otherwise say so and run as `subagent`.

## 2. Branch and ledger

- No git repo, or no commit yet: ask `Create <what is missing: the repo, an
  empty first commit> on <the current branch, else main>?` and say the plan
  needs a commit to start from, even under `never`. No: stop.
- Find the trunk: the ledger's `Trunk:` line, else the default branch from
  `git symbolic-ref --short refs/remotes/origin/HEAD` without its `origin/`,
  else from `git ls-remote --symref origin HEAD`, else the only one of `main`
  and `master` that exists. Cannot tell: ask `Which branch is your trunk?` and
  add `Trunk: <branch>` to the ledger.
- Changes in the tree that this plan did not make, other than the files in
  concept folders: stop and ask (commit, stash or go on). A file whose
  only change is line endings (LF vs CRLF) is not a change: check with
  `git diff --ignore-cr-at-eol --stat`, ignore those files, and never
  commit or restore them. Say you ignored them, and suggest a
  `.gitattributes` with `* text=auto eol=lf`.
- The ledger's last `Branch:` line names the plan's branch. On another one:
  `git switch` to it, which keeps uncommitted work. Refused, or the branch is
  gone: stop and ask.
- No such line: run `git branch --show-current`. On the trunk, `base` or a
  branch another ledger names: create a branch from the current commit before
  the first edit, named by the branch rule in `AGENTS.md`, else the concept
  title, which is the folder's name, with `-<P>` for `plan-<P>.md`. That needs
  no permission. Name taken: ask whether to use that branch or another name.
  From another plan's branch: say a merge request will include that plan's
  commits until they are merged. From a spike's branch (its ledger is in a
  `spike-` folder): create it from the commit that ledger's `Branch:` line
  names, because a spike is thrown away. Work on the trunk or `base` only if
  the user said so in so many words. Add `Branch: <branch> from <commit>` to
  the ledger. Name the branch at the end.
- Run the repo's tests once before Task 1. Failing: stop and ask whether to
  go on, except in one case. It failed solely because a test directory,
  package, config or test file that the plan lists does not exist yet, and
  a later task explicitly creates it. Then write `Baseline: not runnable
  before implementation, missing <exact artifact>, created by Task N` in
  the ledger and go on to Task 1. Never create placeholder test
  infrastructure to make the baseline run. Failing tests that exist,
  malformed config, a missing dependency the plan does not list, or a cause
  you are unsure of: stop and ask.
- Ledger: the plan's ledger in the folder, first line `# Ledger, plan:
  <plan file>`. If one exists, every task with a `Task N: complete` line is
  done. Resume at the first task in the plan without one. Trust the ledger
  and `git log` over your memory. The failure note for that task: read it
  first. Every task complete: go to step 5, or to step 6 if a `Final review:`
  line follows the last task and the call asks for no new review (step 1).
- The plan's ticket is `?` and Commits is not `never`: ask for the ID, or
  `none`, and record it in the ledger. `none`: create no tickets, and commits
  link none.
- The plan's Commits is `per-task`: before the next task, create one child
  ticket per remaining task under the parent ticket, named for the task, with
  the tracker's CLI (for GitLab, `glab`). Cannot reach it: stop and ask.
  Record `Task N: ticket <ID>` in the ledger. On a resume, create none the
  ledger has.

## 3. Take one task at a time

- Read that task's text, not the whole plan again.
- Work the steps in order. Write the task's one test first, from the plan's
  Case alone: named after the case, asserting exactly its expected result.
  Run it and see it fail. A test that passes before the code exists is a
  finding about the test. From then on the test is frozen: editing it to
  make it pass is a deviation and needs a ruling. Add tests for failures and
  other cases where they prove something. The plan does not list them.
- `implement=subagent` or `parallel`: two fresh subagents, one at a time,
  neither starting subagents of its own. The first writes the test from the
  Case, the signatures it uses, the test file path and the concept's
  constraints, never any implementation. The second implements from the
  task text, the frozen test's path, the interfaces it uses, any ledger
  rulings that touch them and the concept's constraints.
- `implement=parallel`: work in rounds. A round is every task not complete
  whose `After` tasks are all complete. Of tasks that share a file, only the
  first in the plan joins the round. Run each task as above in its own
  worktree and branch off the work branch (the harness's worktree tool, else
  `git worktree add`, in a git-ignored folder), committing there as the plan
  says. When the round ends, merge the branches into the work branch one at
  a time in plan order, running the suite after each. A conflict or a red
  suite: stop and write the failure note, keep the worktrees. Only you write
  the ledger, after the merge. A task at the retry cap stops the run once
  the round ends.
- A guide task has no test. Write the guide, then run every command and
  example in it and compare the output with what the guide says. It is
  complete when they all match. A notes task is complete when every
  interface it lists exists in the code with that signature.
- Implement each interface exactly as the plan defines it. Test through the
  interfaces, never the internals. Everything the plan's Interfaces blocks do
  not name stays private, and the complexity lives behind them. A new public
  name needs a ruling.
- Run every command. Compare its output with the plan's `Expected:` line.
  - Matches: next step.
  - The code is wrong: find the cause. Never patch the symptom to match.
  - The plan is wrong (contradicts the concept, an interface does not
    match, a command cannot work): make the smallest change that satisfies
    the concept and ledger it: `Task N: Ruling: <what you decided>, <why>,
    <cost if wrong>`. A deviation without a ruling is a secret decision.

## 4. Retry, then stop

- The task's test still fails: try again from the failing output. `inline`:
  the same context. `subagent` or `parallel`: a new implementer subagent
  gets the task text, the frozen test's path, the failing output and the
  current diff. The test writer does not run again. Never reset, discard
  or delete work to retry.
- Up to `retries` attempts in all. Then stop. Write the task's failure note:
  the task, what the test expects, the failing output, what each attempt
  tried, your best guess at the cause. Say the path. Do not go on to the next
  task.
- A task is complete only when the tests (or a guide or notes task's check) it
  names ran in this session and passed, you read the output, every
  `Expected:` was compared, and every deviation has a ruling. Then commit
  exactly as the plan's commit step says, linking the plan's ticket under
  `single`, the task's under `per-task`. No commit step: do not commit.
  Commits was switched: commit when the new setting says, with the plan's
  commit message rule, else the one in `AGENTS.md`, else ask. Append `Task N:
  complete (<command>, exit 0, <last output line>)` to the ledger in the same
  call.
- Do not check in between tasks. Stop only for: a destructive or
  irreversible action, a security-sensitive action, a side effect outside this
  branch (merge, push to a shared branch, publish), a plan so broken every way
  forward is a guess, or the retry cap.

## 5. Review the whole branch once

- Run the whole test suite. Do the plan's closing steps, if any.
- Commits is not `never`: commit any of the plan's work not yet committed, with
  the plan's commit message rule and ticket.
- Reviewer: a fresh context, as set by `review`. `none`: skip and say so.
- With a subagent tool, give it paths, not pasted text: the plan, the
  concept doc, the ledger, the diff from the ledger's `Branch:` commit to the
  working tree, and the plan's new files, which no diff shows (`git ls-files
  --others --exclude-standard`). No subagent tool: review it all yourself as a
  separate pass and say it is weaker than a fresh reviewer.
- The reviewer is read-only: give it a read-only tool set if the harness
  offers one. It may read files, run the test suite and run read-only git
  commands. It never edits, writes, commits or installs. Note `git status
  --short` and `git rev-parse HEAD` before. A difference after is a Critical
  finding: stop and tell the user. Ignore line-ending-only changes.
- Reviewer prompt: `Review this branch against the plan and the concept doc.
  Change nothing: you are read-only. Check that each task's Case has a test
  of that name asserting exactly its expected result, not edited to pass
  (see the ledger rulings), and that a guide or the notes file matches how
  the code behaves. Report only findings with a concrete case. Rank each
  Critical, Important or Minor. Say what you did not check.`
- Critical and Important: fix them in one pass. Each fix gets a test that
  fails first and then passes, and the whole suite stays green. Minor: ledger
  only. A finding you will not fix gets a ruling. No second review. Then
  commit the fixes, following the plan's commit message rule and `AGENTS.md`.
  `per-task`: one extra commit, naming the parent ticket. `single`: amend the
  last commit if this plan made it, else make a new one. To amend one already
  pushed: stop and ask. `never`: do not commit.
- Add `Final review: <frontier, local, self-review or none>` to the ledger.

## 6. Report

Say: branch name, tasks complete, who reviewed, `Rulings I made` (each with
its cost if wrong), `Deferred minors`, and the ledger path. Then:
`Implementation done: <branch>. Not pushed, not merged.` Already pushed: say
that instead.

Once a push is agreed or ruled out, add `Done` to the ledger, before the
documents are committed. Skip it only if a `Done` already follows every line
step 1 names. No one to answer: leave it out, so the next run asks again.

A `Not pushed:` line with no `Done` after it: say why the push stopped. Unless
`mr` is in the call, ask the question below for the push it names.

The plan's Commits is `never`: say `Commits is never, so no merge request.`
and stop here. The user asked for `mr` or `push=trunk`: ask instead, `That
needs the work committed. Commit it all in one commit?` No: stop here. Yes:
switch to `single` as in Options, without confirming again, commit all the
plan's work with the concept doc, plan and ledger, and go on.

`push=trunk` in the call, or the user asks for it in words: say which commits
it adds to the trunk, with the documents, and that it skips the merge request
and its review. Ask `Push straight to <trunk>?`, or with `mr` also in the
call, `Push straight to <trunk>, or open a merge request?` Go to step 7 with
their choice. No, or no one to answer: stop here.

`mr` alone in the call: go to step 7. `mr` is `never`: stop here. Otherwise ask
once: `Push the branch and open a merge request?` No yes, or no one to
answer: stop here.

## 7. Push, only if asked

Run this step only on the user's yes: `mr` in the call, or their answer in
step 6. Any stop before the push is done: add `Not pushed: <mr or push=trunk>,
<why>` to the ledger, so the next run comes back to it.

- Run the whole suite. Red: say what fails and ask `Go on anyway?` Yes: name
  the failures in the merge request, or in your last message. No: stop.
  Nothing is pushed.
- Merge request from the trunk or `base`: create a branch, named as in step 2,
  and add its `Branch:` line to the ledger, with the commit the plan began
  from.
- Commit what is not yet committed of the plan's work, the concept doc, the
  plan and its ledger, following the plan's commit message rule and `AGENTS.md`.
  `per-task`: one extra commit. `single`: amend or commit as in step 5.
- Straight to the trunk: run `git push origin HEAD:<trunk>`, from any branch.
  Say `Pushed to <trunk>: <commits>.` Stop. Rejected: say why and ask `Open a
  merge request instead?` Yes: create that branch if needed, amend the last
  commit with its ledger line, and go on. No: stop.
- Push with `git push -u origin <branch>`. Rejected: stop and report.
- Open the merge request against `base` with `glab mr create`, else the link
  GitLab prints on push. Follow the repo's template and `AGENTS.md`. One is
  already open for the branch: say `Merge request already open: <url>.` Stop.
- Description: what the concept doc says the change does and why, and the
  test result (the command and its last output line).
- Say: `Merge request opened: <url>. Branch kept.` Stop.

## Never

- Edit on the trunk or `base`, unless the user said so in so many words.
- Overwrite a doc that exists (the ledger, a failure note). Append or edit
  only the lines that need to change.
- Push or open a merge request without the user's yes for step 7.
- Merge, force-push, delete a branch or discard work.
- Write the ledger, a failure note, the report or the merge request
  description in anything but plain English.
- Say "done" or "passing" without the command and its output from this session.
- Run subagents in parallel unless `implement=parallel`, or let a subagent
  start subagents.

Changes the plan's files and writes the ledger. Pushes only when asked.
