# Task list for Copilot: 18 LTS + telemetry migration of File modules

Working list for the migration (2026-12-20), written to hand to Copilot one phase at a time. Not a case. Delete or fold into a case once it has served its purpose.

**How to use:** fill in the `<...>` placeholders, then give Copilot the "Context" section plus one phase. Copilot stops at every **STOP** and waits for my decision.

---

## Context for Copilot

**Goal:** migrate File-source modules to Databricks 18 LTS and to the new telemetry reporting, with **zero drift** from the reference pattern.

**Rules (apply to every phase):**

1. Deterministic parts are scripts and checks, not prose. If a rule can be checked by a tool, write the check.
2. Never guess values that come from production or lookup tables. Read them from the per-module input file. If a value is missing, insert the marker `MIGRATION_INPUT_REQUIRED` and list it in the report. Values that differ per environment are wired as config or job-parameter references, never hardcoded.
3. Never change, skip or delete a test to get a green run.
4. Never edit shared files (Core, the skill, the checker, CI) during a module migration. Propose changes in the report instead.
5. If a module does not fit the File pattern, or anything is unclear: stop and report. Do not improvise or adapt the pattern.
6. Do not touch `txnAppId`, checkpoint locations or write idempotency logic.

**Inputs:**

- Base branch: `<main>`
- Branch prefix of the migration runs: `<migrate/>`
- Build tool and test command: `<sbt / maven / gradle>`
- Reference File module migrated by hand: `<module>`, its pre-migration commit `<sha>`, its migration commit `<sha>`
- Canonical reporting method: `<path>`
- Skill location: `<path to SKILL.md>`
- Migration guide (wiki export or file): `<path>`

---

## Phase 0: inventory of the runs that already finished (read-only)

- [ ] List all branches matching `<migrate/>*`. For each: `git diff --stat <main>...<branch>` and the list of changed files.
- [ ] Use git worktrees (`../wt/<branch>`) so the main checkout in IntelliJ is not switched.
- [ ] For each branch, **in a separate session**, read the diff and write `MIGRATION_REPORT.md` in the format below (Phase 5). Describe only; do not edit code.
- [ ] Combine the reports into one table: branch, files touched, deviations from the reference module, missing values, test status, skill feedback.
- [ ] Sort each difference into one of three groups: **(a)** drift a check should catch; **(b)** a real difference between modules (allowed variant or stop condition); **(c)** an ambiguous skill instruction.
- [ ] Merge nothing. **STOP:** I review the table.

## Phase 1: style enforcement

- [ ] Propose a `.scalafmt.conf` that matches the current code style. Show the diff it would produce on 2 modules before committing. **STOP:** I approve the config.
- [ ] Add scalafix rules for these banned constructs and conventions: `<list>`.
- [ ] Add a CI step that fails when formatting or scalafix would change anything.

## Phase 2: the reporting method, identical everywhere

- [ ] **Option A (preferred):** propose a shared File-reporting method or trait in Core that modules only call. Show the API and one module migrated to it. **STOP:** this is my decision (Core versioning, release timing).
- [ ] **Option B (if A is not possible now):** keep one canonical copy at `<path>` that the skill pastes verbatim, and let the checker compare it (Phase 3).

## Phase 3: checker script `<checks/migration-check.sh>`

One script, one output line per check, non-zero exit if any check fails:

- [ ] Formatting check passes (scalafmt, scalafix).
- [ ] Reporting method: extract it from the module, format it, and diff against the canonical copy (Option B), or verify the Core call (Option A). Any difference fails.
- [ ] Changed files vs `<main>` are all on the allow-list: `<list of allowed paths/patterns>`.
- [ ] Forbidden items are unchanged: `txnAppId`, checkpoint locations, idempotency code. Fail if any diff line touches them.
- [ ] No `MIGRATION_INPUT_REQUIRED` marker left.
- [ ] `MIGRATION_REPORT.md` exists and has every section.
- [ ] Tests: compare against the baseline (Phase 4). Only **new** failures fail the check. Tests excluded as `RequiresSqlServer` are listed as "not run".
- [ ] **Test the checker:** it must pass on the hand-migrated reference module, and each check must fail on a deliberately broken copy. **STOP:** I review.

## Phase 4: tests

- [ ] Find the tests that need SQL Server. Propose tagging them with a ScalaTest tag `RequiresSqlServer` and excluding them locally with `-l`. **STOP** before tagging in bulk.
- [ ] Baseline script: run the module's tests on the pre-migration code and save the results (passed / failed / not run). After migration, compare.
- [ ] Not now: SQL Server in Docker (Testcontainers) or in CI, only if company policy allows. Until then these tests stay "not verified" in every report.

## Phase 5: update the skill (propose a diff, I approve)

Keep `SKILL.md` short and procedural. Details go in reference files.

**Steps in the skill:**

1. Check that the module is a File module matching the reference pattern. If not: **stop and report**.
2. Read the per-module input file `<module>/migration-inputs.<yaml>`. Missing value → marker + listed in report. Never invent a value.
3. Run the test baseline.
4. **Phase A, runtime:** 18 LTS changes (scripted where possible). Compile, test, commit.
5. **Phase B, telemetry:** reporting method (verbatim or Core call), source-specific telemetry following the reference module. Compile, test, commit.
6. Run the formatter.
7. Run the checker. Done only when it passes.
8. Write `MIGRATION_REPORT.md`.

**References the skill links to:** migration guide, the reference File module (pre and post commit), canonical reporting method, report template.

**Report template (`MIGRATION_REPORT.md`):**

- Module name and type
- Steps done, in order
- Deviations from the reference pattern, and why
- Values that need input (production / lookup)
- Tests: baseline vs after, new failures, not run (SQL Server)
- Not verified (deployed run, replay, performance)
- Feedback on the skill: which instruction was unclear or did not fit

## Phase 6: check the existing branches with the new checks

- [ ] Run the checker on every `<migrate/>*` branch (worktrees). Add the results to the Phase 0 table.
- [ ] **STOP:** I decide which branches to fix, redo or drop.

## Phase 7: replay test

- [ ] Check out the pre-migration commit of each hand-migrated module (at least one per File subtype). Run the skill.
- [ ] Compare with the migration I actually did. Each difference → missing check, allowed variant, or skill fix.
- [ ] Repeat after every change to the skill.

## Phase 8: orchestrator

- [ ] One module per worker, on its own branch `<migrate/><module>`.
- [ ] A worker is done only when the checker passes and the report is written.
- [ ] Workers never edit shared files. Skill feedback goes into the report.
- [ ] The orchestrator collects reports and checker results into one table. It never merges.
- [ ] Fan out to all modules only after Phase 7 is clean.

---

## For me (not for Copilot)

- IntelliJ: set the Scala formatter to scalafmt (uses `.scalafmt.conf`), enable format on save.
- IntelliJ: Git → Compare with Branch to review a flagged module without switching.
- Put always-on team conventions in `.github/copilot-instructions.md`. The procedure stays in the skill. Anything that must never be violated goes in CI.
- Check the current Copilot docs for where the desktop app loads skills from and whether it exports session history. Either way, the report file and the checker are the source of truth.

## Later, separate task: RDM parsers

- [ ] Diff 5–10 of the existing parsers and list what actually varies.
- [ ] Only parameters vary → one generic parser + config per source. Some logic varies → extension points, or a template rendered from config.
- [ ] RDM Excel → config with a script for the fixed tabs; LLM only for unclear cells. Validate the config against a schema and send the problems back to the analyst.
- [ ] Test on old RDMs: the new flow must reproduce the existing parsers or configs.
