# Onboarding report template

The sections and their order are fixed. Omit a context section when the repo has no such context.

```markdown
# Onboarding: <repo name>

> Generated <date> from commit `<short sha>` on `<branch>`. Facts cite files; re-run the skill when they drift.

## At a glance
| Context | Complexity | Coupling | Top reliability effort |
|---|---|---|---|
| <context> | <rating> | <rating> | <name> |

**Biggest payoff across the repo:** <effort> — <why it beats the others>

## Path to safe-to-change
1. **<effort>** · <context> · <S | M | L> — unblocks <what comes after it>
…

## Tech stack
| Area | Choice | Version | Source |
|---|---|---|---|

## Repo shape
<single app | monorepo: tool>. One row per package: path, context, purpose.

## Run locally
1. <prerequisite with version>
2. <command> — <what it does>
…
**Agent docs:** <what each file tells an agent, where it contradicts the scripts, or "none">
**Gotchas:** <one bullet each>

## CI/CD
### <pipeline file>
- **Trigger:** …
- **Jobs:** <job → job → job>
- **Blocks merge:** …
- **Deploys to:** <environment, and how promotion happens>
- **Expects:** <secret and env var names>

## Frontend
<the analyst's report, from Summary to Open questions, plus Custom hooks and Effect audit>

## Backend
<the analyst's report>

## Infrastructure
<the analyst's report>

## Tests
<the Tests analyst's report, from Summary to Open questions>

## Across contexts
- **Seams:** <where a change in one context forces a change in another, `file:line` each side>
- **Converged findings:** <findings two analysts reached independently>

## Questions for a teammate
- <question> — <who would know>
```
