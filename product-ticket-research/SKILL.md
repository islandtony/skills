---
name: product-ticket-research
description: Research a Jira ticket for the implementation feasibility, draft a plan, implementation spec, and QA plan
argument-hint: "[ticket-number]"
model: claude-opus-5-5
effort: high
disable-model-invocation: true
---

# Product ticket research

- Ticket: **$0**
- Repos root: !`echo "${REPO_ROOT_DIR:?not set in settings.json env}"`
- Repos present: !`ls "${REPO_ROOT_DIR:?not set in settings.json env}"`
- Plans dir: !`echo "${OBSIDIAN_PROJECTS_REPO_DIR:?not set in settings.json env}"`
- QA artifacts dir: !`echo "${QA_ARTIFACTS_DIR:?not set in settings.json env}"`/$0/

Reader: a very senior engineer. Terse and technical. No filler, no restating the ticket, no explaining basics.

## Workflow

1. **Ticket.** Fetch $0 with the Atlassian tools: description, acceptance criteria, comments, linked issues, parent epic, attachments, and any linked Confluence pages. If the ticket can't be fetched, stop and say so.
2. **Existing plan.** Plan path: `<plans dir>/$0 - <ticket summary, filesystem-safe>.md`. Glob `<plans dir>/$0*.md`. If a plan exists, read it, keep every answer in section 1, and update the plan in place rather than rewriting from scratch.
3. **Scope discovery.** From the ticket, list candidate repos (mc, cloud, cloud-helm, endpoint-agent, ...). If 3 or more repos are likely touched, spawn one read-only (Explore) subagent per repo **in parallel**; otherwise do it inline. Subagent brief: ticket summary + acceptance criteria, the repo path, and "find entry points, files/classes to change, existing feature flags that could be reused, data models and tables touched. Return `path:line` refs and one line each. No prose."
4. **Deep dives.**
   - **DB migrations**: see Rules. Estimate row counts from code, fixtures, or tools you have; if you can't, mark it as an assumption.
   - **Snowflake**: if any Snowflake object is touched, spawn the Snowflake subagent (brief below). Start it as soon as you know which objects are touched, and keep working while it runs.
   - **Performance / storage / compute / concurrency**: ground claims in numbers. If observability tools (e.g. Coralogix) are available, pull current request volume, latency, and error rates for the affected services. Otherwise state the assumed volumes.
   - **Version skew**: old endpoint agents talking to new cloud, new agents talking to old cloud, and mixed old/new pods during a helm rolling deploy.
5. **Checkpoint.** If an open question would change the approach, ask me (AskUserQuestion, at most 4 questions) **before** writing the plan. Record my answers in section 1. Non-blocking unknowns go in section 1 as open, or in section 6.
6. **Write the plan** using the template below.
7. **QA artifacts** (only if the feature involves files: upload/download, DLP, clipboard, printing, etc.). Once the plan is written, spawn the QA subagent (brief below). Add the files it reports to the QA table.
8. **Verify.** Every file/class/flag referenced exists (spot-check `path:line`). Flag names match across sections 2, 3 and 4. Tables render (see Rules).
9. **Chat reply**: the plan path, a 2-line approach summary, and open questions. Nothing else.

## Rules

**Feature flags (default: on, unless I say otherwise)**
- One flag per behavior, shared across components where possible (cloud, mc and agent read the same LD flag; don't duplicate it per service).
- Flag off by default: existing behavior unchanged, byte for byte.
- Flag turned off **after** being on: anything written while it was on (rows, columns, files, agent config, cached policy) must still be readable and harmless. Say explicitly how each artifact is handled.
- For every flag, state where it is evaluated (server, agent, UI), the evaluation context (tenant/user), and how the client gets the value.

**DB migrations**
- Expand/contract only. A schema change must work with both old and new code during the rolling deploy. Destructive steps go in a later phase.
- Small backfill (default threshold: under ~1M rows and under ~1 minute): code/EF migration. Larger: a Quartz job that is idempotent, resumable, batched and throttled, and runs behind the flag.
- For each migration: kind, affected tables, estimated rows, lock/blocking risk, rollback.

**Snowflake**
- Changing an existing table's or view's behavior requires a new versioned object (e.g. `VIEW_V2`), with consumers migrated explicitly. Adding a nullable column needs no new version.
- Check parent and child objects for breakage: `SELECT *`, positional column use, `UNION` column alignment, downstream dashboards and exports.

**Evidence**
- Cite `repo/path:line` for claims about existing code.
- Anything not verified gets a bold **Assumption** prefix.

**Obsidian markdown**
- Tables: header row, separator row, no blank lines inside the table, escape `|` in cells as `\|`, no multi-line cells (use `<br>`).
- Use YAML properties at the top (template). Code identifiers go in backticks.

## Snowflake subagent brief

```
Read-only Snowflake impact research for Jira $0.
Change summary: <what changes in which Snowflake objects>.
Migrations live in: <repo/path>.
Find:
1. Every object touched and its current version.
2. Upstream and downstream dependencies (views, tasks, streams, procs, dbt models, exports) up to 2 levels.
3. Breaking-point risks: SELECT *, positional refs, UNION alignment, type changes.
4. Whether this change needs a new versioned object, and which consumers must move.
Return a table: object | relation (parent/child) | risk | evidence (path:line) | action. Then 3 lines max of recommendation.
```

## QA subagent brief

```
Create QA test files for Jira $0 in <QA artifacts dir>.
Feature: <2 lines>. QA steps that need files: <list with expected outcome>.
Rules: synthetic data only (fake but well-formed SSNs, card numbers, keys); filenames say what they test (e.g. dlp-ssn-positive.docx, dlp-near-miss.txt); include both positive and negative/near-miss cases; keep files small.
Write a README.md in that dir mapping file -> QA step -> expected result.
Return: list of files with one line each.
```

## Output template

```markdown
---
ticket: $0
jira: <url>
date: <YYYY-MM-DD>
repos: [<repo>, ...]
flags: [<flag>, ...]
status: draft
---

# $0 — <ticket summary>

## 0. Description
<3-4 sentences: what, and the chosen approach>

## 1. Additional research
<Only my answers, and results from subagents, browser or other non-grep tools.>
**Q:** ... **A:** ... *(source: me / Snowflake subagent / Coralogix / ...)*

## 2. Implementation
### Phase 1 — <name>
- **Changes:** <repo: component, path, what>
- **Why:** <choice vs alternative, one line each>
### Phase 2 — ...

## 3. Configuration
| Kind | Key | Default | Envs | Notes |
| --- | --- | --- | --- | --- |

## 4. Rollout
<Ordered steps: deploy order across components, flag targeting (internal tenant, canary tenants, %), success signals, rollback trigger and action.>

## 5. QA
| # | Step | Expected | Artifact |
| --- | --- | --- | --- |

## 6. Gaps
- <risk after rollout> → <mitigation or owner>
```