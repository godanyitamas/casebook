# Inbox

- [x] Retrospective: streaming parser rework — promoted to [case draft](cases/streaming-file-parser-rework.md).
- [x] Concept candidate: explicit progress state / unit of work. Correctness comes from making each unit of work, its identity and its completion explicit, recorded state, instead of relying on timing or on outputs appearing. Cases: progress tables + completion barrier (productionizing), per-date completion ledger (repartitioning), orphan retry state (late-arriving data), batch identity (`query_id`, `batch_id`) instead of a hand-written name + date `txnAppId` (observability). Promoted to [concept draft](concepts/explicit-units-of-work.md).
- [x] Concept candidate: physical layout follows the readers. Layout and access pattern form a contract: the layout is designed for the dominant readers (you can't please everyone equally), and every other reader, including new processes and ad hoc queries, has to take the layout into account to get the performance. Cases: business partition columns for the largest tables (productionizing); a functional column added next to `ingestion_date` (repartitioning); a downstream Gold job that did not benefit from that table's good partitions until it pruned explicitly (append-only CDC, reading the repartitioned table); liquid clustering instead of identity partitions (observability). Promoted to [concept draft](concepts/layout-follows-readers.md).
- [x] Terminology: "partition" means two things in this casebook. A table partition is a directory in the layout (`ingestion_date`, business columns); a Spark partition is one task's input. They meet only through file sizes: Spark sorts and packs the files of all selected table partitions together, so one task can read files from several dates, and a large splittable file can span several tasks (`DataSourceScanExec`, `FilePartition`; `labs/spark-job-anatomy/`). Candidate one-line note for `concepts/layout-follows-readers.md`. Added there (repo review, 2026-11-23).
- [ ] Runtime migration: two repos from Databricks 16.4 LTS (Scala 2.12) to 18 LTS, shipped together with the telemetry rollout (every job reports to `process_telemetry`) and the metrics/freshness modules. Capture whatever breaks or surprises. Things to watch (unverified, check release notes): Spark 3.5 → 4.x, Scala 2.12 → 2.13 (collections, dependency cross-builds), ANSI mode on by default (casts/overflow that returned null may throw; cf. the decimal type issue in the observability case). Open: bundling means a production behaviour change can't be attributed to runtime vs telemetry, and telemetry has no 16.4 "before". Becomes a case only if something changes an assumption. 2026-11-25: first release on 18 LTS, no issues so far.
- [ ] Career: switch to a senior data/platform role with design scope in about 6–12 months, after the current migration and monitoring rollout show outcomes. Before then: ask for Senior Consultant explicitly, start French, check Paris pay ranges and English-speaking companies with design scope, check contract clauses, have a first real conversation with my tech lead. Create `career/` only when there is lead feedback or a cross-case review worth keeping.
- [ ] Tomorrow: review the 18 LTS + telemetry migration skill (File sources only), bring the draft + one migrated File module and its pre-migration commit for a replay. Points from the chat, unverified: style via scalafmt/scalafix + CI, not prose; reporting method identical everywhere → move to Core, or one canonical copy + checker that diffs it; production/lookup values from a per-module input file, missing → placeholder marker the checker rejects, agent stops and asks; file allow-list + forbidden list (`txnAppId`, checkpoints, idempotency) checked by script; tests: run before and after, only new failures count, tag SQL Server tests and report them as not run, never edit/skip tests to get green. Also: how to collect feedback from parallel orchestrated runs and compare their outputs. Related idea: RDM → config → template/generic parser instead of 50+ copy-paste parsers (first check: diff 5–10 parsers to see what actually varies). Task list for Copilot: [copilot-migration-tasks.md](copilot-migration-tasks.md).

## Agent ideas on top of the telemetry system (2026-12-23)

From a chat with an agent. Nothing is built or tested. Items marked *(agent)* are suggestions I have not accepted yet. Related: `cases/monitoring-and-alerting-on-unified-telemetry.md`, `cases/unified-data-observability-and-lineage.md`, `cases/operational-dashboards-on-unified-telemetry.md`, `cases/databricks-comment-metadata-ownership.md`.

**Shared idea:** SQL functions and metric views supply the facts; the agent picks which to use and explains the result. Alerts say *that* something changed, the agent helps narrow down *where*. It does not prove *why*.

### Worth exploring

- [ ] **Ad-hoc telemetry agent (Genie Agent).** Answers the questions the dashboards did not predict: volumes, delays, durations, trends.
  - Start with `process_metrics_per_batch`, `process_metrics_per_hour` and `process_end_to_end_freshness`. Only metrics marked as ready; scores stay out until they are cleaned up.
  - A few metric views: they store the definition of a number (`SUM(seconds) / SUM(files)`), not its result, so it is correct at any grouping.
  - The custom views on system tables need comments, because Genie cannot find them from the official docs.
  - Quality loop: benchmark of real questions with checked SQL (start with 10–15, grow to 30+), feedback buttons, review of the generated SQL. Failed questions become benchmark questions.
  - Known traps to put in the benchmark *(agent)*: batch duration summed over raw file rows; averaged hourly percentiles; UTC hours; renamed jobs (`job_id` vs `job_name`); `is_legacy_import IS NOT TRUE`.
- [ ] **File journey: a predefined SQL function, `trace_file`.** Pre-landing file log → `process_telemetry` → `process_end_to_end_freshness`, one row per step with the time since the previous step.
  - Inputs: `source_id`, plant, file name; optionally a period and a job name, so the clustering keys of `process_telemetry` can be used. Missing job name: look it up by `source_id` in `process_metrics_per_hour`.
  - Matching: full paths differ, so join on parent folder + subfolder + plant + extracted file name. I expect this to be unique; some file names do not match.
  - Limits: lineage is per batch, so "the batch containing this file reached Gold", not "this file's data is in Gold". Compute ages from the file's own time, not the stored source-to-end age. Check the time zone of the log.
  - The log is at least a day late: a recent file missing from it means nothing yet. No match → say so, never guess a similar file.
- [ ] **Job health: a second function, `job_health` *(agent)*.** For a job and a time window, checks in order: working → surge → pressure → stuck. Gives context to the journey: where the file's trail ends decides which job to check.
  - Same checks as the follow-up to an alert: volume or time per file? One source or all? File sizes? This job or upstream? Since a release?
- [ ] **Improve the pre-landing file log.** Inherited, badly laid out, inconsistent names; I want to get involved. The client is open to optimizing it or changing the layout (e.g. liquid clustering).
  - *(agent)* First a small cleaned table, refreshed daily (`source_id`, plant, file name, sent time), used by the function and the dashboard; layout change second.
- [ ] **Inventory of files in the landing zone.** Closes the gap "arrived but not processed", which telemetry cannot see and the log shows only a day later. The SQL warehouse currently cannot look into the storage.
  - *(agent)* A scheduled job on a cluster that already has access writes the files it finds to a table. Depends on whether processed files stay there and how many there are to list.
- [ ] **Watching jobs after a release.** Problems after releases did not always crash a job (slow or strange behaviour), and later checks depend on the release owner. Use the alerting job filtered to the released jobs, with allowance for catch-up, rather than a separate agent. Write down the past issues as known examples for H19.
- [ ] **Slow-job profiling skill.** Triggered by hand for unusual cases only: Spark UI, plan, data volumes. Many known errors are fixed in seconds and do not need an agent.
- [ ] **Code failures: Copilot in the repo, not Genie.** Genie does not see the source behind the JARs. Give Copilot the stack trace, the deployed version and the changes since the last good release.
- [ ] **Additions to the migration skill plan *(agent)*** ([copilot-migration-tasks.md](copilot-migration-tasks.md)): compare the output of the old and new module on the same input; keep one hand-migrated module unseen as a final test; write down what "replay passed" means before running it.

### Parked

- **Lot journey ("what happened to my lot?").** Of interest beyond engineering, but specific to certain pipelines. Possible route: find the lot's rows in each layer, then use their `_query_id` / `_batch_id` stamps.
- **Deployment agent.** Only prepares and verifies; never deploys to production. Needs my description of the current release steps first.
- **General crash-report agent.** Most failures come from code, access or parameters. Try the built-in Diagnose Error first.

### First steps

1. Test the file match: one day (at least 3–4 days old) and one `source_id`, log vs telemetry. Count matched, only in log, only in telemetry, repeated. Decides whether `trace_file` is feasible and gives numbers for improving the log.
2. Collect 10–15 real questions in people's own words. So far: what happened to this file, and how long did it take? What happened to my lot? Why did the monitoring job crash? Is there a surge of input files? Is the job under pressure? Is it working at all? Is data stuck?
