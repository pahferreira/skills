---
name: code-review
description: Review a pull request for drift from its description, semantics, comment noise, coupling, complexity, and missing abstractions; returns findings ranked by severity, each with the trade-off of merging it as is.
argument-hint: "[PR number | URL | branch]"
disable-model-invocation: true
model: opus
---

Review the pull request in `$ARGUMENTS` against its own description and the house conventions of this repo. The reviewer is new here, so every finding is grounded in what the codebase already does, and the review is this skill's only output: post nothing, change no code.

## 1. Load the PR

Resolve the target:

- PR number or URL: `gh pr view <n> --json title,body,baseRefName,headRefName,files,commits` and `gh pr diff <n>` (`glab mr view` / `glab mr diff` on GitLab).
- Branch name, or nothing: the current branch's PR; when it has none, diff against `main` (`git diff main...HEAD`) and ask the user for the intent in one line.

When the description links an issue or ticket, read that too: it is part of the **spec**.

Set aside lockfiles, generated code, snapshots, and vendored code; the review covers hand-written changes.

Done when you hold the diff, the base branch, and a list of the spec's **claims**: each behaviour the description says the PR adds, changes, or leaves alone.

## 2. Learn the house

Read what the repo says about itself: `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, the lint and formatter configs. Then, for each changed file, open one or two neighbours in the same directory to see the local idiom: naming, error handling, how modules talk to each other, how much is commented.

Done when you hold **house notes**: the prevailing conventions of every changed directory, one line each.

## 3. Size the review

Group the hand-written changes into **areas**: a workspace, package, or top-level module, as the repo's layout draws them. Then pick the tier:

| Tier | When | Line-up |
| --- | --- | --- |
| **Small** | under 500 changed lines, one area | Review inline, all six lenses. |
| **Medium** | 500–1000 lines, or two areas | Two reviewers: **structure** (Drift, Coupling) and **local** (Semantics, Comment noise, Complexity, Abstraction). |
| **Large** | over 1000 lines, or three or more areas | Three reviewers: **structure** (Drift, Coupling), **readability** (Semantics, Comment noise), and **shape** (Complexity, Abstraction). |

Every reviewer's scope is the whole diff, and the line-up stops at three.

Move up one tier when the PR changes an interface other areas consume: exported types, API contracts, database schema, shared config.

Post the tier and line-up in one line per reviewer (lenses, scope) and go on without waiting.

Done when every hand-written file belongs to exactly one area and the line-up covers every lens over every hunk.

## 4. Review

[`reviewer.md`](reviewer.md) defines the lenses and the report each reviewer returns.

- **Small**: read `reviewer.md` and follow it yourself, owning all six lenses over the whole diff.
- **Medium and Large**: launch every reviewer in one message as parallel `general-purpose` agents with `model: opus`. Each prompt carries:
  - first line: "Read `<absolute path to this skill's reviewer.md>` and follow it."
  - its lenses and scope (file paths)
  - the spec's claims and the PR description, verbatim
  - the house notes, verbatim
  - how to read the diff: the `gh pr diff` / `git diff` command from step 1, narrowed to its scope

Done when every reviewer's report is in hand.

## 5. Rank

Merge the reports. When two reviewers flag the same `file:line`, keep one finding and fold the other's point into it.

Assign each finding the severity of the consequence of merging it as is:

- 🔴 **Blocker**: ships behaviour that is wrong or contradicts the spec.
- 🟠 **Major**: raises the cost of every later change in this area (coupling, a function too tangled to change safely, a name that will mislead the next reader into a bug).
- 🟡 **Minor**: costs readers time in this file (a missed abstraction, an unclear local name).
- ⚪ **Nit**: taste; safe to merge.

Within a severity, order by blast radius: how much code or how many people it touches.

Done when every finding from every report is ranked or merged into another, and each carries one severity, a `file:line`, and a one-sentence **trade-off**: what the team gains by merging it now versus what it pays later.

## 6. Report

Print the review in chat:

```markdown
## Review: <PR title> (#<n>)

**Verdict:** <approve | approve with follow-ups | request changes>: <one line why>

**Scope:** <tier> · <n> reviewers · <areas>

**Spec:** <n> met · <n> missing · <n> contradicted · <n> unclaimed changes

### Findings

1. 🔴 **Blocker** · Drift · `path/to/file.ts:42`
   <what is wrong, in one or two sentences>
   **Trade-off if merged:** <gain now vs cost later>
   **Suggestion:** <the change, as a sentence or a short snippet>

2. 🟠 **Major** · Coupling · `...`
   ...

### Questions for the team

- <a convention you could not confirm from the code, phrased as a question to the author>
```

Leave out an empty section. When there are no findings, say so in the verdict and list what you checked.

Done when the review is printed and every finding from step 5 appears in it, in rank order.
