---
name: model-roster
description: >-
  Behavioral spec and delegation rules for choosing and orchestrating Claude
  (Opus, Fable), OpenAI (Astra, Sol), and Gemini (Neon) across T3 Code threads.
  Load when delegating work, deciding between Opus and Fable, running or
  weighing OpenAI reviews, or starting codebase work from a non-Claude model.
---

# Model Roster

## Hard rules

- **Claude writes all kept code.** Send every piece of mergeable production or
  application code to Opus or Fable. Non-Claude models (Neon, Astra, Sol) do not
  write kept repo code directly — delegate kept code to Claude, or route through
  the Opus orchestrator when running `/hq`. Throwaway scripts, quick one-offs,
  and scratch tools that will not live in the codebase are fine for any model.
- **OpenAI handles specialist work and throwaway code.** Keep Astra and Sol off
  load-bearing codebase code. Use them for code review (such as `sol-loop`),
  deep research and debugging dives, 3D modeling, computer use, visual checks,
  and quick throwaway scripts.
- **Resolve models from the live catalog.** Call `orchestrator_capabilities` once
  per thread before delegating or launching. Pick concrete IDs from the live
  catalog rather than hardcoding stale versions. If a requested provider, model,
  or option is unavailable, report it and stop — never silently substitute.
- **Reasoning cap.** Leave `max`, `ultra`, and `ultrathink` off unless the user
  explicitly asks for them. Defaults: Opus `high` (`fastMode: false`), Fable
  `medium` or `high` (`fastMode: false`), Astra and Sol `high` or `xhigh`, Neon
  `high`.

## The taste step function

Taste and product intuition drop off sharply between Claude and OpenAI. Keep
work that needs judgement, architecture, UI feel, or product sense on Claude.
Send bounded, verifiable specialist tasks to OpenAI on a short leash.

### Claude Opus 5.5 (`claudeAgent`, `high`, `fastMode: false`)
Default owner for kept coding, everyday UI, architecture, PRs, and
orchestration. Opus is smart, fast, and carries Claude-tier taste across
backend, frontend, native UI, features, system assembly, and planning.

Once a visual basis or design direction is set, Opus handles all ongoing UI
additions and refinements cleanly. Do not treat Opus as backend-only or reach
for Fable on routine UI work.

**How to use it:** Default coding, UI, and orchestrator delegate. Escalate to
Fable only for the narrow creative edge cases below.

### Claude Fable 5.2 (`claudeAgent`, `medium` or `high`, `fastMode: false`)
Reserved for narrow intuition edge cases: blank-slate visual/creative direction
with no existing basis, animation and matching motion/reaction feel, video and
motion direction, or rare first-swing taste calls where nailing the intuition
matters more than turnaround time. Also a strong BS detector against reviewer
bloat.

It can skim tedious logistics if dropped in ungrounded. It reads video well via
spliced frames and contact sheets, but cannot listen to audio by ear.

**How to use it:** Start at `medium`, or bump to `high` for high-stakes
creative swings. Give crisp intent and constraints up front, let it set the
creative basis or solve the edge case, then hand ongoing execution back to
Opus. Have Neon check audio by ear when an audio mix matters.

### GPT-6.2 Astra (`codex`, `high` or `xhigh`)
A Rottweiler specialist for narrow, hard, verifiable problems: deep research
and debugging dives in unfamiliar code, 3D modeling, computer use, visual
checks, adversarial review, and throwaway prototypes.

It lacks Claude-level taste and has two failure modes: when building, it can
stop halfway unless pushed; when critiquing, it bloats specs and asks for
defensive tests.

**How to use it:** Keep it on a short leash with explicit done conditions.
Inspect ground truth directly, and reject half-baked work with a fresh
`delegate_task` listing numbered defects until it hits 100%. Keep it off kept
codebase code.

### GPT-6.2 Sol (`codex`, `high` or `xhigh`)
Rottweiler reviewer and bulk sweeper (`sol-loop`, parallel audits, high-volume
checks). Cheap and fast to fan out in parallel.

It shares Astra's tendency to over-scope, nitpick, or demand redundant tests if
treated as orders.

**How to use it:** Fan out Sol freely for reviews and sweeps, but require *"how
would a real user hit this?"* on every finding and reject defensive or redundant
test bloat. Treat findings as input, never orders — a Claude model decides what
is worth changing and writes every fix.

### Gemini 4 Neon (`antigravity`, `high`)
Clean human front-desk (see [hq](../hq/SKILL.md)) for conversation, prompt
shaping, read-only status checks, and low-noise escalation triage. Also useful
for native video and audio playback checks when listening by ear helps.

Its main trap is being too agreeable under review pressure — when Astra or Sol
pushes for extra tests, guards, or larger specs, Neon tends to accept and bloat
the work.

**How to use it:** In `/hq`, stay strictly front-desk and hand all repo
execution to the Opus orchestrator. Outside `/hq`, delegate kept code to Opus
from turn 1 rather than editing kept repo files directly. Apply a strict
skepticism gate to every OpenAI review suggestion and keep only changes tied to
a concrete failure a real user will hit.

## T3 Code target shapes

Use the exact `providerInstanceId` / `instanceId` and model IDs returned by
`orchestrator_capabilities`:

- **`delegate_task`**: `target: { providerInstanceId, model, options: { ... } }`
  - Claude example: `{ providerInstanceId: "claudeAgent", model: "<resolved Opus ID>", options: { effort: "high", fastMode: false } }`
  - Codex example: `{ providerInstanceId: "codex", model: "<resolved Sol/Astra ID>", options: { reasoningEffort: "high" } }`
- **`t3_thread_launch`**: `modelSelection: { instanceId, model, options: [{ id, value }, ...] }`
  - Claude example: `{ instanceId: "claudeAgent", model: "<resolved Opus ID>", options: [{ id: "effort", value: "high" }, { id: "fastMode", value: false }] }`

## Orchestration patterns

- **Contract before fan-out.** Write one shared `SPEC.md` (interfaces,
  coordinates, anchors, done conditions) before spawning parallel workers whose
  outputs must fit together.
- **Reject early, reject specifically.** When an OpenAI specialist returns
  half-baked work, start a fresh `delegate_task` with numbered ground-truth
  defects instead of patching around a weak base.
- **Verify ground truth.** Inspect rendered UI, simulator/device screenshots,
  live previews, or real playback directly rather than trusting a worker's
  self-report.
