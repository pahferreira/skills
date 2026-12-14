---
name: onboarding-repo
description: Onboard onto an unfamiliar repo: stack, CI/CD, how to run it locally, then parallel Frontend / Backend / Infrastructure / Tests analysts, ending in an ordered path to a codebase that is safe to change.
argument-hint: "[path] [output-path]"
disable-model-invocation: true
---

Onboard the user onto the repo at `$ARGUMENTS` (default: the current directory). You build the **orientation** yourself, then dispatch one **analyst** per context for a design review. This skill reads and reports. It leaves the working tree exactly as it found it.

The user is a new engineer here. Write for someone who knows how to engineer but has never seen this codebase: name the file, the command, and the reason behind it.

The review serves one goal: a codebase that is **safe to change**, so people and coding agents can evolve it fast. Two things make it so: deep modules that keep a change local, and a tight, honest **feedback loop** that goes red when a change breaks behaviour. Rank every recommendation by how much it moves the repo toward that goal.

## 1. Orient

Build the **orientation** from the environment. Every fact cites the file it came from.

- **Stack**: languages, frameworks, and their versions, from the manifests (`package.json`, `go.mod`, `pyproject.toml`, `Gemfile`, `pom.xml`, `Cargo.toml`, …) and lockfiles. Include the package manager, build tool, test runner, linter and formatter, the datastores, queues and external services the code talks to, and the auth provider.
- **Shape**: single app or **monorepo**. For a monorepo, read the workspace config (`pnpm-workspace.yaml`, `turbo.json`, `nx.json`, `go.work`, `lerna.json`, Cargo workspaces, …) and list every package with its path and a one-line purpose.
- **CI/CD**: read every pipeline file (`.github/workflows/`, `.gitlab-ci.yml`, `.circleci/`, `Jenkinsfile`, `azure-pipelines.yml`, `bitbucket-pipelines.yml`, …). For each one, record its trigger (push, PR, tag, schedule, manual), its jobs in order, which checks block a merge, and where it deploys to, along with the environments and how promotion between them happens. Name the secrets and env vars it expects, never their values.
- **Run locally**: the exact command sequence from a fresh clone to a running app plus a passing test run. Take it from the README, `CONTRIBUTING.md`, `Makefile`, `package.json` scripts, `docker-compose*.yml`, `.env.example`, `.tool-versions` / `.nvmrc`, and devcontainer config. Include prerequisites with versions, env setup, seeding and migrations, and the ports each service listens on. When the docs and the scripts disagree, trust the scripts and flag the drift.
- **Agent docs**: `CLAUDE.md`, `AGENTS.md`, `.cursor/rules`, `.github/copilot-instructions.md`. Record what each tells an agent and where it contradicts the scripts, or record that none exist.
- **Gotchas**: whatever a newcomer would trip on. That covers undocumented required env vars, services that must already be running, steps CI runs that local scripts skip, and a stale README.

Run only commands that cost seconds and change nothing (`--version`, `--help`, listing scripts). Leave installs, builds, and servers to the user, written into the run-locally sequence.

Done when every stack entry cites its manifest, every pipeline file is accounted for, and the run-locally sequence goes from `git clone` to a running app with no step left as "set up the environment".

## 2. Split into contexts

Assign every app and package to one **context**:

- **Frontend**: what runs in the browser or on a device, plus the UI kits and client SDKs it consumes.
- **Backend**: servers, APIs, workers, jobs, the domain logic they share, and the database schema and migrations.
- **Infrastructure**: IaC (Terraform, Pulumi, CDK, CloudFormation), Kubernetes and Helm, Dockerfiles, CI/CD definitions, and deploy and ops scripts.

A shared package belongs to the context that consumes it most, and the other context lists it as a dependency. A context with nothing in it gets no analyst.

**Tests** cuts across the other three: it owns every test file, test config, fixture, e2e package, and CI test job, wherever they sit. It always runs, because a repo without tests needs that analyst most. The other analysts read tests to understand code, and report only on production code.

Post the split, one line per context with its paths, and go on without waiting.

Done when every package from step 1 sits in exactly one of Frontend, Backend, or Infrastructure, and every test path sits under Tests.

## 3. Dispatch

Launch every analyst in one message as parallel `general-purpose` agents with `model: opus`. Each prompt carries:

- first line: "Read `<absolute path to this skill's analyst.md>` and follow it.", or for Tests: "Read `<absolute path to this skill's tests.md>` and follow it."
- for Frontend, a second line: "Then read `<absolute path to this skill's frontend.md>` and add its checks."
- the orientation, verbatim
- its context and the paths it owns
- the other contexts and their paths, so it treats them as neighbours

Done when every analyst has returned its report.

## 4. Write the report

Fill [`report-template.md`](report-template.md) with the orientation and every analyst's report. Write it to `.onboarding/<repo-name>.md`, or to the output path given in `$ARGUMENTS`. Keep the analysts' findings intact, with their `file:line` citations. Your own addition is the cross-context section, built from:

- the **seams** between contexts, meaning where one context's change forces another's
- findings that two analysts reached independently
- the single reliability effort with the biggest payoff across the whole repo, chosen from the analysts' top-1 picks, with the reason it beats the others
- the **path**: every top-1 effort plus the refactors worth doing, put in the order they should land. An effort goes after whatever it depends on: a refactor lands after the tests that would go red if it broke behaviour, and cheap loop fixes (a single-file test command, a missing merge gate, accurate agent docs) land first because they speed up everything after them. Each step names its context, its effort size, and what it unblocks.

Add `.onboarding/` to `.git/info/exclude` so the report stays out of this repo's history without touching its `.gitignore`.

Done when the file exists, every analyst's diagram, rating, five refactors, and top-1 effort appear in it, and every top-1 effort has a place on the path.

## 5. Brief the user

Reply with the report path, then:

- the run-locally sequence
- one line per context: complexity, coupling, and top-1 effort
- the cross-repo top effort
- the first three steps of the path
- the three questions to bring to a teammate, meaning the things the code could not answer (why a choice was made, who owns what, what is about to change)
