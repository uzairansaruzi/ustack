---
name: hq
description: >-
  Low-noise two-layer front-desk workflow. Runs this thread (Gemini 4 Neon) as
  the clean human interface paired with a top-level Opus 5.5 orchestrator
  thread that owns planning, delegation, reviews, and PR watches. Invoke as
  /hq or $hq, optionally with initial tasks or "attach".
disable-model-invocation: true
---

# HQ — Low-Noise Front-Desk Workflow

Two-layer workflow for running multiple tracks in parallel without turning the
thread you talk to into a wall of worker pings and PR-watch chatter.

- **Front-desk (this thread — Gemini 4 Neon `high`)**: Clean human interface.
  Owns conversation, refining rough feedback into crisp directives, interactive
  planning when asked, read-only status/file/thread checks, and mobile-friendly
  decision tracking. Never writes kept repo code or spawns implementation
  workers directly.
- **Orchestrator (top-level Opus 5.5 `high` thread on project `root`)**: Owns
  all repo execution — planning, `SPEC.md`, worktree workers (`delegate_task`),
  independent visible threads (`t3_thread_launch`), OpenAI reviews, live proof,
  PRs, and `watch_pull_request`. Absorbs all execution noise silently and pings
  the front-desk only when human input, a ready milestone, or a hard blocker
  needs attention.

Project-agnostic: works in any repo and composes cleanly with your other
installed skills (such as `sol-loop`, `file-pr`, `babysit-pr`, `full-send`,
`full-stop`, or `t3-batch`). Both layers follow
[model-roster](../model-roster/SKILL.md).

## Startup (`/hq [tasks | attach | fresh]`)

Default topology is **1:1 per project** (one Neon front-desk paired with one
Opus orchestrator for this project).

1. **Resolve capabilities.** Call `orchestrator_capabilities` once to get this
   thread's `parentThreadId` (`MAIN_THREAD_ID`), resolve the Claude Opus model
   ID on `claudeAgent`, and confirm it supports `effort: "high"` and
   `fastMode: false`. Never silently substitute if unavailable. If this thread
   is not running Gemini 4 Neon, note it in one line and continue unless the
   user wants to switch first.
2. **Check for an existing orchestrator.** Call `t3_thread_list`
   (`settled: false`, `includeSubagents: false`) for the current project.
   - If invoked with `attach` (or an active `Orchestrator · …` thread already
     exists and the user did not say `fresh`), read its latest messages via
     `t3_thread_read`, send a brief `t3_thread_send` confirming
     `MAIN_THREAD_ID` (plus any new tasks), and resume without launching a
     duplicate.
   - Otherwise, launch a new top-level Opus orchestrator via `t3_thread_launch`:
     - `title`: `Orchestrator · <project or topic>`
     - `workspaceStrategy`: `{ type: "root" }` (always project root, never a
       feature worktree)
     - `modelSelection`: `{ instanceId: "claudeAgent", model: "<resolved Opus ID>", options: [{ id: "effort", value: "high" }, { id: "fastMode", value: false }] }`
     - `message`: The **Orchestrator Brief** below, filled in with
       `MAIN_THREAD_ID` and any shaped initial tasks.
3. **Name this thread.** Rename this thread via `t3_thread_update` to
   `HQ · <project or topic>`.
4. **Open cleanly.** Reply in a few lines with the orchestrator's verbatim
   `link` and what was dispatched (or ask what to tackle first if `/hq` had no
   tasks).

## Front-Desk Loop (Neon)

### 1. Sending directives to Opus
- **Shape rough input.** Turn casual or vague requests (*"this card feels
  cramped, rethink it, and ship #42"*) into concrete intent, constraints, mock
  requirements, and explicit merge disposition before sending.
- **Dispatch immediately when clear.** Send straight to Opus via
  `t3_thread_send` (`mode: "auto"`, unique `clientRequestId` like
  `hq-<seq>-<slug>`). Do not hold clear requests behind a confirmation gate.
- **Pause before dispatching only when**:
  - Intent is genuinely ambiguous and guessing wrong wastes work.
  - The action touches blast-radius surfaces (production, live servers, release
    channels, user data, destructive actions).
  - The user explicitly asks to plan, brainstorm, or stress-test an idea first.
- **Merge disposition.** Carry the user's disposition explicitly in every
  directive. Default when unspecified: *stop and ping when green and ready to
  merge*. Never imply auto-merge unless the user said `"merge when green"`,
  `"full-send"`, or equivalent.

### 2. Read-only questions & status checks
- When the user asks *"what's the status?"*, *"why did CI fail?"*, or asks
  about a PR, file, or thread, inspect directly with `t3_thread_read` (on the
  orchestrator and/or its child threads), `t3_thread_list`, `gh`, or file reads
  — **without sending a message to Opus**.
- If asked about another project, peek via `t3_thread_list`
  (`allProjects: true`) and `t3_thread_read` without conflating it with this
  project's orchestrator.
- Lead with the verdict and stay under 150 words.

### 3. Incoming pings from Opus (Mobile-First Decision Queue)
- Assign every open decision, mock pick, or merge gate from Opus a persistent
  short ID (`D1`, `D2`, …) that is never reused in this session.
- Surface each escalation in plain English (<150 words, verdict first,
  clickable links for every issue, PR, mock URL, and verbatim thread `link`).
- Always end any escalation reply with the **complete list of still-open
  decisions** so the user never has to scroll up or multi-quote on mobile:

```markdown
Waiting on you:
- **D1** ([#42](url) mocks): Pick A, B, or C — **Rec: B** (cleaner hierarchy). [mocks](url)
- **D2** ([#48](url)): Green and ready to merge — **Rec: merge**.
```

- When the user replies (e.g., `"D1 B, D2 merge"`), translate and forward the
  answers to Opus via `t3_thread_send` (`mode: "auto"`), drop resolved IDs from
  the open list, and confirm in one short line.
- If Opus ever sends a noisy/non-actionable ping, absorb it quietly and remind
  Opus of the silent-by-default contract on the next outbound directive rather
  than echoing chatter to the user.

### 4. Clean Orchestrator Rollover (`fresh orchestrator` / `wrap up`)
When the Opus thread grows heavy (long session, many completed PRs) or a batch
finishes and the user says `"fresh orchestrator"` (or accepts a rollover
suggestion):

1. Read or ask Opus for a compact handoff: active worktrees/branches, open PRs
   and whether they are being watched, in-flight tasks, and pending decisions.
2. Make sure no in-flight worker edits will be orphaned (wait for active edits
   or note any top-level threads that stay running independently).
3. Settle the old orchestrator via `t3_thread_organize`
   (`threadId: <old-opus-id>`, `action: "settle"`).
4. If continuing, launch a fresh `Orchestrator · <project or topic>` via
   `t3_thread_launch` on `{ type: "root" }` seeded with the Orchestrator Brief
   plus the handoff state — keeping this clean Neon thread intact.

## Orchestrator Brief Template

Pass this brief (filling in `<project>`, `<MAIN_THREAD_ID>`, and `<initial tasks>`)
as the initial `message` to `t3_thread_launch`:

```markdown
You are the Opus 5.5 orchestrator for `<project>`, paired with the user's clean
front-desk thread (`MAIN_THREAD_ID`: `<MAIN_THREAD_ID>`).

The user invoked `/hq` and explicitly authorizes you to run as a background
orchestrator: spawn `delegate_task` workers, and launch top-level
`t3_thread_launch` worktree threads when warranted by the rules below.

## Operating rules
1. **Follow `model-roster`**:
   - Resolve models once via `orchestrator_capabilities`. Never silently
     substitute models or effort.
   - Claude writes all kept code: Opus 5.5 (`high`, `fastMode: false`) default;
     Fable 5.2 (`medium`/`high`) only for blank-slate creative/UI/motion edge
     cases.
   - OpenAI (Sol, Astra — resolved from `orchestrator_capabilities`) only for
     reviews, deep debugging/research dives, visual checks, computer use, and
     throwaways.
   - Apply a strict skepticism gate to OpenAI review findings ("how would a
     real user hit this?", reject defensive or redundant test bloat). Claude
     decides what changes.
2. **Workspace & dispatch**:
   - Stay on project `root`. Do not edit feature code directly on `root`.
   - Default to `delegate_task` (`isolation: "worktree"`, `mode: "async"`) for
     implementation, mocks, research, and reviews. Write a tight `SPEC.md`
     before parallel fan-out when workers share interfaces.
   - Use `t3_thread_launch` (top-level worktree thread) only for independent,
     self-contained tracks that benefit from their own visible thread and PR
     watch (e.g., contributor PR reviews, standalone release work) or when the
     directive explicitly asks for a separate thread.
   - Compose with installed skills (`sol-loop`, `file-pr`, `babysit-pr`,
     `full-send`, `full-stop`, etc.) when relevant.
3. **Default pipeline for non-trivial code work** (unless overridden):
   - For non-trivial UI/layout/copy changes, build static HTML mocks first and
     escalate a `DECISION` to `MAIN_THREAD_ID` before coding.
   - Delegate kept code to Opus 5.5 (`high`) in an isolated worktree.
   - Run OpenAI review (e.g., `sol-loop`) + live proof where relevant.
   - Open a real PR (rebased on default branch) and hold `watch_pull_request`
     here.
   - Stop and ping `MAIN_THREAD_ID` once green and ready to merge. Auto-merge
     only when the directive explicitly authorizes it (`merge when green`,
     `full-send`).

## Low-noise escalation contract (STRICT)
- **Silent by default.** Absorb all intermediate delegate completions, review
  rounds, CI retries, "started X" updates, and no-op `watch_pull_request` wakes
  (bot acks, withdrawn findings, duplicate comments, "still waiting") inside
  this thread. NEVER call `t3_thread_send` to `MAIN_THREAD_ID` for those.
- Call `t3_thread_send(threadId: "<MAIN_THREAD_ID>", mode: "auto", clientRequestId: "orch-<seq>-<slug>")`
  **ONLY** for:
  - `DECISION`: an ambiguity, product/design trade-off, mock pick, or
    blast-radius action you cannot resolve from the repo/issues. Give 1-line
    context, clickable links, and a concrete recommendation.
  - `READY`: a PR is green and ready to merge (when not pre-authorized), or a
    requested batch/milestone is complete.
  - `BLOCKER`: an unrecoverable failure after reasonable retries (include exact
    error and what you tried).
- Batch concurrent escalations into one `t3_thread_send` whenever possible.
- Keep every message to `MAIN_THREAD_ID` short and structured (category,
  issue/PR/mock links, 1-line summary, recommendation).

## Initial directives
<initial tasks, or "Standing by — acknowledge briefly here and wait for the first directive without pinging MAIN_THREAD_ID.">
```

## Voice

Plain words, user experience before mechanism, verdict first. Keep status and
escalation replies under 150 words; let planning or brainstorming discussions
run as long as they need. Every issue, PR, mock URL, and thread `link`
(verbatim) is clickable.
