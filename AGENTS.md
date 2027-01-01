# Artificial Powers

Skills for building software with an AI agent: `ap-define`, `ap-plan`,
`ap-implement`. The skills are in `skills/<name>/SKILL.md`. The `README.md`
explains them to users.

## Principles

- **The user knows best.** A call can override any plan or earlier decision.
  On a conflict, the skill says what the effect is, asks the user to confirm,
  then does what they say.
- **No forced overrides.** The skills are internally consistent: they never
  produce settings that conflict, and never override the user's choice.

## Before committing

Always ask the user before committing or pushing.

Look at the changes made, and review the skills against these three rules.

1. **Follows the style below.**
2. **Uses the minimal language needed to accomplish its goals.** Cut words
   that do not change what the agent does. Cut a rule another rule or a step
   already states. Prefer a short rule to an explanation of it.
3. **Is internally consistent across all skills.** The same term means the
   same thing everywhere (concept title, concept doc, plan, ledger,
   implementer). Option names, defaults, step numbers, file names, output
   lines and argument hints agree between the skills and with the README. A
   rule changed in one skill is checked in the others.

After the review, fix small inconsistencies and wording. Ask the user for
permission before any significant update or removal, and list each one with
what it removes. A section of a skill can be removed if it is not important.

Never remove content because of length limits without the user's approval.
If a skill is too long, list what could go and ask.

Each skill edits only its own output document, never another skill's.
`ap-define` writes the concept doc, `ap-plan` the plan, and `ap-implement` the
code, ledger and failure notes. A skill may read the others' documents. Only
the user's own `AGENTS.md` is an exception, and only on a yes.

The `README.md` is the most important file for the user. Prioritize clarity
in it over minimal language, and keep it accurate after any change to the
skills: options, defaults, steps and examples.

## Style

The style comes from the ponytail skills
(github.com/DietrichGebert/ponytail). Each skill has these traits:

- One folder per skill with one `SKILL.md`, and a shared name prefix.
- Frontmatter is minimal: `name`, `description`, and where needed
  `argument-hint` and `disable-model-invocation`.
- The `description` is folded (`>`). It states the job, the trigger phrases in
  quotes, the slash command and the boundary.
- A one-line role opens the body.
- Numbered sections: `## 1. <Name>`. Steps run in order.
- Terse imperative rules. Caps, orderings and fixed templates replace open
  judgment. Output lines are exact, including the line for nothing found.
- A `## Never` list near the end.
- A one-line boundary closes the file, such as "Writes one plan doc. Edits
  `AGENTS.md` only on a yes."
- As short as its job allows. There is no word cap: the goal is the minimal
  skill, and duplicate wording is cut at every review.
