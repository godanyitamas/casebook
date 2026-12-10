---
type: case
status: active
created: 2026-12-10
topics:
  - observability
  - freshness
  - migration
  - ownership
  - databricks
---

# Rebuilding legacy operational dashboards on unified telemetry

## Problem

A legacy multi-page Power BI dashboard system reports volume (file count and size at several time grains), delay at several grains and stages of the flow, and business errors aggregated from the per-datasource error tables. Behind it sits a web of stored procedures, intermediate tables and a few Databricks preparation jobs. Its sources are mainly `processed_files`, plus the error tables, some target tables and a pre-landing file log (a Delta table describing files before they reach the landing zone).

The business finds it slow, complicated and unreliable, and the direction is toward Databricks-centered tooling. Databricks dashboards were agreed as the target. The question is what to build: the existing pages on new tables, or something designed from what consumers need now that `process_telemetry` and its derived tables exist.

---

## What I currently think

*(2026-12-10, before any build.)*

I anticipated this rework while designing the telemetry. It was too early to design for the dashboards, but I kept them in mind.

Internal meetings had already decided which pages and reports to keep, or to merge into a single page. For me, rework means stepping back from what exists and starting from what we need: who consumes the data, what they want to see, and the steps that best get us there. The meeting with the client and the dashboard owner was useful for hearing exactly that.

It is also a chance to enrich the reporting: message and Delta sources were never covered, and the new tables are normalized and easy to join with system tables. I think building this is far simpler than the stored-procedure web.

Databricks dashboards make sense: SQL, low entry level, Genie support, and they sit next to the assets we use every day.

Constraints: plug in all file ingestion jobs, migrate the downstream dependencies of `processed_files`, switch to `process_telemetry`, and import the `processed_files` history. I am confident about the technical side; it is time-consuming rather than risky.

---

## Questions

- Who consumes each page, and which decision or action does it support?
- What does "unreliable" mean concretely, and where does it come from?
- Which current pages can `process_telemetry` and its derived tables replace, and which need other sources?
- Who decides the target design: the earlier internal decisions, the client, the dashboard owner, or this redesign?

---

## Observations

- **Agreed:** Databricks dashboards as the target tool.
- **Proposed (by me):** the dashboard owner maps the current layout (what exists, what feeds which page); I put the new tables and the target next to it, so the gap and the build path are visible.
- **My role so far:** coordinating, and providing my side of the "what do we have now" discussion. How to proceed from there is not decided.
- **Dependency:** the dashboards read `processed_files`, which only goes away once every file ingestion job reports to `process_telemetry`, downstream consumers are migrated and the history is imported (see the telemetry case, 2026-11-18).

---

## Hypotheses

### H1: The new tables make the dashboards much simpler than the stored-procedure web

Supported if most pages become plain queries on the derived tables. Refuted, or narrowed, if the error, target-table and pre-landing pages keep needing their own preparation.

### H2: Reliability complaints come from the data pipeline behind the dashboards, not from Power BI

Supported if concrete complaints trace back to the preparation logic or `processed_files` content. Refuted if they are mostly about refresh, performance or presentation. Either way, a new tool alone does not settle it.

---

## Agent challenge (not verified)

- **The telemetry covers only part of the current dashboards.** Volume and processing delay map onto `process_telemetry`. The business-error page and the pre-landing delay come from other sources, and so does anything read from target tables. In particular, delay before the landing zone is a population that telemetry never sees: processing starts after it. The simplicity claim (H1) holds for the pages telemetry covers; the rest still needs a design.
  - **My answer:** the pre-landing file log has two partition columns, prepared for pruning, and a file `source_id` contains both (parent folder and subfolder), so joining it to the new tables should not be hard. Every job will be plugged into the monitoring, so every job will produce telemetry. The error tables are the only source without an alternative yet; if needed, the same job and output table as before can stay.
  - **Agent note:** the join then depends on `source_id` keeping the folder convention, which is the unenforced convention from the telemetry case (2026-12-10).
- **Find out what "unreliable" means before building.** If it means wrong or inconsistent numbers, the cause may sit in the preparation logic or in `processed_files` itself (the telemetry case notes legacy reporting as inconsistent and fragmented). Moving tools fixes slowness and complexity but not necessarily trust. Two or three concrete past complaints would show which.
  - **My answer:** agreed; I will ask the business which complaints they had.
- **New definitions will produce different numbers.** Users will compare the new delay and volume figures with the old ones. Completion age, end-to-end freshness and hourly volume are defined differently from the legacy metrics, so the numbers will differ even when both are right. Without a stated mapping of old definitions to new, a correct dashboard can still be read as unreliable.
  - **My answer:** I see no issue. Columns can be named anything; the client and I agree on what we want to see and name it accordingly. I came prepared: the columns for these delays and metrics exist, we only need to choose.
- **Mapping the current layout first can anchor the redesign on the current state,** which is what you want to avoid. It works if each page is mapped together with its consumer and the decision it supports, so pages without one can be dropped.
  - **My answer:** agreed; avoiding that anchoring is exactly my intent. I added two columns to the map, "what this does" (my understanding of what the page shows) and "new telemetry" (what I have for it).
  - **Agent note:** both columns describe the data side; who uses each page and what they do with it is still to come from the alignment.
- **Decision rights.** The earlier internal meetings already chose pages. Your approach reopens that choice; whether the client agreed to reopen it, and who signs off the target, is worth stating.
  - **My answer:** decisions are always open. My approach is gentle pushback and suggestions when I see that one outcome could be better than another.
- **The dashboards and the transition overlap.** Unless the rebuild waits for the full file migration, it will run while some file jobs still report only to `processed_files`. Either it waits, or it reads both sources for a while, with two definitions side by side.
- **Genie depends on table and column descriptions,** which connects this case to the metadata ownership case.

---

## Investigation

### 2026-12-10: layout map annotated

- **Done:** next to the dashboard owner's layout map, I added two informal columns: "what this does" (my understanding of what each page shows) and "new telemetry" (what I have for it).
- **Planned (2026-12-11):** propose an alignment with the dashboard owner, then start discussing what to build and how.

---

## Conclusion

Not yet.

## What changed in my understanding?

Not yet.

## Reusable lesson

Not yet.

---

## Open questions

- Which consumers use which page, and what do they do with it?
- Which concrete complaints make the current dashboards "unreliable"?
- Does the business-error page stay as it is on the error tables, or does it change?
- Does the pre-landing file log join `process_telemetry` (shared file path or another key), so that delay before and after landing appears in one view?
- Does the rebuild wait for the full file migration, or run on both sources during the transition?
- How will old and new definitions of delay and volume be explained to users?
- Who owns the new dashboards after the build: the current owner, my team, or the client?
- How does this relate to the planned engineering platform dashboard (monitoring case) and the cost dashboard: separate audiences, or shared pages?

---

## Connections

- `cases/unified-data-observability-and-lineage.md`: the telemetry model, the `processed_files` transition and the legacy history import; the reporting rework is named there as a separate thread (2026-11-18).
- `cases/monitoring-and-alerting-on-unified-telemetry.md`: the client presentation that proposed rebuilding these dashboards on the new tables, and the planned engineering platform dashboard.
- `cases/databricks-cost-intelligence-loop.md`: a dashboard built for opportunity detection; the same lesson that the questions should drive the design, not the available metrics.
- `cases/databricks-comment-metadata-ownership.md`: Genie needs descriptions, and the business owns their meaning.
