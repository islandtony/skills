---
name: address-review
description: Draft a plan for open comments on a current PR and draft a plan for their resolution
context: fork
model: claude-opus-5-5
effort: medium
disable-model-invocation: false
---

# Address PR Comments (grouped fan-out, plan approval first)

You are the **orchestrator**. You own triage, grouping, integration, git, and every GitHub reply. Subagents only edit code for the group they are given.

Input: a PR number. If none is given, use the PR for the current branch (`gh pr view --json number -q .number`). An optional `auto` argument skips the plan review gate (step 5). Without it, the gate is mandatory.

**Artifacts dir:** `/tmp/.pr-reviews/<PR>/` (referred to below as `$DIR`). All working files (`threads.json`, `plan.md`) go there, never in the repo.

**Two gates, both hard stops:**
1. **Plan gate (step 5)**: no code is written, and no subagent is spawned, until the user approves the plan.
2. **Publish gate (step 8)**: nothing is pushed or posted to GitHub until the user approves the result.

## 0. Preflight

1. `gh auth status` must succeed.
2. Working tree must be clean (`git status --porcelain` is empty). If not, stop and ask.
3. Check out the PR branch: `gh pr checkout <PR>`, then `git pull`.
4. Get the repo slug: `gh repo view --json owner,name -q '.owner.login + "/" + .name'`.
5. Find how this repo runs tests and lint (README, package.json, Makefile, pyproject, CI config). Note the commands; subagents will need them.
6. `mkdir -p /tmp/.pr-reviews/<PR>`. If `$DIR/plan.md` already exists, tell the user and ask whether to **resume** it (re-fetch threads, keep their earlier decisions, add new or changed threads) or **start fresh**.

## 1. Fetch unresolved threads

```bash
gh api graphql -F owner=OWNER -F repo=REPO -F pr=PR -f query='
query($owner:String!,$repo:String!,$pr:Int!){
  repository(owner:$owner,name:$repo){
    pullRequest(number:$pr){
      reviewThreads(first:100){
        nodes{
          id isResolved isOutdated path line
          comments(first:30){ nodes{ databaseId author{login} body diffHunk } }
        }
      }
    }
  }
}'
```

Keep threads where `isResolved` is false. Also skim top-level review bodies (`gh pr view PR --json reviews`) for requests not tied to a line. If there are more than 100 threads, paginate.

Save the raw result to `$DIR/threads.json`.

## 2. Triage every thread

Read the whole thread (later replies can change the ask) and the current code at `path:line`. Classify each as:

- **fix**: a clear change request, including ```suggestion blocks (apply those exactly unless the plan says otherwise).
- **question**: reviewer asks why or how; needs a reply, maybe no code change.
- **disagree**: you think the request is wrong or out of scope; needs a reasoned reply.
- **done/outdated**: already addressed by a later commit or the code no longer exists.
- **unclear**: ambiguous; flag for the user.

Write `$DIR/plan.md`: one row per thread with thread id, first comment databaseId, path:line, author, classification, one-line summary, and:
- for **fix**: the **proposed change**, concrete enough to review (what changes, where, and the approach if there's more than one way to do it)
- for **question** / **disagree**: the **proposed reply**
- for **unclear**: what you need to know

## 3. Group the fixes

Build groups from the **fix** threads only:

1. Start with one group per file.
2. Merge groups that are one logical change (e.g. a rename touching several files, or "extract this helper" plus "use the helper over here").
3. Merge any groups that would touch the same file or the same symbol. **Groups must be file-disjoint.** This is what makes parallel work safe.
4. Estimate each group's size: **small** (a few trivial edits, roughly under 30 changed lines) or **large** (real logic change, new tests, multi-file refactor).

Add the groups to `$DIR/plan.md`.

## 4. Decide who does what

- **Small groups**: do them yourself, inline, one after another. Spawning an agent for a typo costs more than it saves.
- **Large, file-disjoint groups**: one subagent per group, run in parallel. At most 4 at a time; queue the rest.
- **Only one large group**: do it yourself, or use one subagent just to keep your context clean.
- If two large groups can't be made file-disjoint, run them **sequentially**, the second after the first is integrated.

If the subagent tool supports worktree isolation, use it for every parallel subagent. If not, file-disjointness is your only protection; check it carefully.

## 5. Plan review gate (STOP)

Skip only if `auto` was passed. Otherwise:

1. Show the user the plan (and mention it lives at `$DIR/plan.md`, so they can also edit it directly):
   - a table per thread: #, path:line, reviewer's ask (short), classification, proposed change or reply
   - the groups, each marked inline or subagent, with the files it touches
   - open questions and unclear items
   - anywhere you chose between approaches, the alternative and why you didn't pick it (one line)
2. **Stop and wait.** Until the user explicitly approves, you may only read code and edit `$DIR/plan.md`. Do not edit repo files, apply suggestions, spawn subagents, run formatters or codegen, commit, or post on GitHub.
3. **Discuss and revise.** The user may reclassify threads, change approaches, rewrite replies, split or merge groups, drop threads, or ask you to investigate something. Read code as needed to answer. If the user says they edited `plan.md` themselves, re-read it before continuing. After each round, update `plan.md` and show only the rows that changed, plus anything regrouping affected.
4. **Approval must be explicit**, e.g. "go", "start", "proceed", "ship it". A question, "looks fine but change X", or silence is not approval. If unsure, ask "Start implementing?".
5. The user can approve part of the plan ("go on groups 1 and 3"). Implement only those and keep the rest in review.

Before implementing, re-read `$DIR/plan.md` once more. The approved plan is now the contract. Implement exactly what it says. If implementation shows an approved approach won't work, stop that group and come back with the problem and a revised proposal. Don't quietly change course.

## 6. Implement

Dispatch subagents for approved large groups, and do the approved inline small groups while they run.

### Subagent brief (template)

Subagents start with no context. The brief must stand on its own:

```
You are fixing one group of review comments on PR #<PR> in <owner/repo>, branch <branch>.

PR purpose (1-2 lines): <from PR title/body>
Full plan for context (read-only, do not edit): /tmp/.pr-reviews/<PR>/plan.md

You may ONLY modify these files: <list>. If a correct fix needs another file, stop and report it; do not edit it.

Comments to address:
- Thread <id> | <path>:<line> | @<author>:
  <full comment text, including later replies>
  Diff hunk: <diffHunk>
  APPROVED APPROACH (follow this exactly; it may differ from what the reviewer literally asked): <from plan.md>
- ...

If the approved approach turns out to be impossible or wrong, do not improvise. Report STATUS: not-fixed and explain why in NOTES.

Repo conventions: <style notes, test framework>
Test/lint commands: <commands>; run the ones relevant to your files.

Rules:
- Do NOT commit, push, or post anything to GitHub.
- Match the surrounding code style. No unrelated refactors.

Return exactly this, one block per thread:
THREAD: <id>
STATUS: fixed | partially-fixed | not-fixed
CHANGE: <one line>
REPLY_DRAFT: <1-2 sentence reply to the reviewer>
NOTES: <anything the orchestrator must know>
Then: FILES_CHANGED: <list>, TESTS: <command and pass/fail>.
```

## 7. Integrate

1. Read every subagent report and record each thread's status in `$DIR/plan.md`. For anything `not-fixed` or `partially-fixed`, bring it back to the user if it needs a different approach than the one approved; otherwise re-dispatch or fix it yourself.
2. Review the actual diffs, not just the reports. Confirm each one stayed inside its file list and matches the approved approach.
3. If worktrees were used, bring their changes into the PR branch (cherry-pick or apply the diff) and resolve any conflicts.
4. Run the **full** test and lint suite once. Fix failures before going on.

## 8. Publish gate (STOP)

Unless the user said to proceed automatically, show:
- a table: thread, what changed, any deviation from the approved plan (and why), the reply you'll post, resolve yes/no
- the combined diff stat, and the full diff if the user asks
- test results

Wait for explicit approval. Make any edits they ask for, then show the changed parts again.

## 9. Commit, push, reply, resolve

1. Commit (one commit, or one per group if the repo likes small commits). Message example: `Address review feedback on #<PR>`. Push.
2. Reply to each thread (comment id = first comment's `databaseId`):
   ```bash
   gh api repos/OWNER/REPO/pulls/PR/comments/COMMENT_ID/replies -f body='Fixed in <short-sha>: <what changed>.'
   ```
3. Resolve **only** threads that are fixed or done/outdated:
   ```bash
   gh api graphql -F id=THREAD_ID -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'
   ```
4. Questions and disagreements: reply, but leave unresolved. The reviewer decides.
5. Unclear items: leave untouched and list them for the user.
6. Mark each thread's final state (replied, resolved, left open) in `$DIR/plan.md`.

## 10. Report

End with: number of threads fixed and resolved, replied but left open, skipped (and why), the commit SHA(s), test status, and the path to `$DIR/plan.md`. Leave `$DIR` in place so a later run can resume from it.

## Guardrails

- Never write code or spawn subagents before the plan gate is passed, unless `auto` was given.
- Never write working files into the repo; everything goes in `/tmp/.pr-reviews/<PR>/`.
- Never force-push unless the user asks.
- Never resolve a thread you didn't actually address.
- Never let two agents edit the same file at the same time.
- Bot comments (linters, coverage bots) count as normal threads but are low priority; group them together.
- If more than ~30 threads, or a comment asks for a redesign, stop after triage and check scope with the user.