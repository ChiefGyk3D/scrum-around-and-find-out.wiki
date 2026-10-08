> Hand-written for the pre-release. v0.1.0 will generate or extend this page.

# Routing and limits

**Status (2026-10-08):** `agents.yaml`, `safo usage`, `safo route`, `safo outcome` and `safo local run` are planned (group 5). This page is the rulebook they will encode. Every number below is **one maintainer's measurement** from 2026-10-07, not a vendor claim and not a benchmark. Replace them with your own after a week of use.

## Why route at all

Agents differ in what they are good at, what they cost and how much room is left today. Choosing from feeling wastes the cheap ones and exhausts the scarce ones. SAFO turns the choice into data (the rules), measurement (what is left) and a record (what happened). It recommends and never dispatches: the lead reads the answer and sets the card.

## The routing order

First match wins.

| # | Kind of work | Goes to | Reviewed by |
|---|---|---|---|
| 1 | Text in, text out: summaries, triage, classification, first drafts, CI-log digests | The local model | A Claude model checks anything that will be applied |
| 2 | Mechanical code from a complete spec | Haiku; or Copilot for a small single-repository pull request when credits allow | Sonnet |
| 3 | Code from prose, every task review, ops runbooks | Sonnet | Another agent for risky work |
| 4 | Security-sensitive or risky code | Sonnet builds it | Codex attacks it before merge |
| 5 | Decisions and design | The lead and the maintainer | Opus only with the maintainer's OK |

Task shapes planned for `agents.yaml`: research (Codex, then Sonnet), plan-writing (Codex or Sonnet), integration-code (Sonnet, then Codex), well-specified-code (Codex, then Sonnet), small-mechanical-pr (Copilot, then Haiku, reviewed by Sonnet), security-sensitive-design (the lead, reviewed by Codex), security-sensitive-code, ops-runbook, adversarial-review (Codex) and decision, plus five local-model shapes.

## What the measurements say

- **Codex:** its adversarial review found a high-severity issue that green CI and Sonnet reviews missed, on each of two security-sensitive changes the same day. A plan it wrote (3,400 lines) still needed a preflight scan, which found 21 conflicts and 19 defects. Its sandbox could not commit inside a git worktree or open sockets.
- **Haiku:** transcribes exactly, the plan's own bugs included. A redirect that carried the auth token to another host shipped in the plan's code and was caught in review.
- **Copilot:** 4 of 4 pull requests needed fixes, one a functional bug its own test hid. Forty sessions had run by 7 October.
- **Local model:** free and fast, good for triage drafts, unreliable on precise prose and on filing facts from structured data. See [Local-LLM](Local-LLM).

## Plan limits and how they are measured

Each tool meters differently, so the only honest way to plan a batch is to read the number the tool itself reports. `safo usage` (planned) will do this from local files only, read-only, and send nothing about your sessions anywhere.

| Agent | Meter | What it gives |
|---|---|---|
| Codex | `~/.codex/sessions/**/*.jsonl`, the `token_count` rows | Plan type, the 5-hour window (`primary`) and the weekly window (`secondary`) as percent used with a reset time |
| Claude Code | `~/.claude/projects/**/*.jsonl`, subagent transcripts included | Messages and tokens per model family, de-duplicated by message id |
| Copilot | `gh agent-task list`; billing only if the token may read it | Sessions this month; exact usage otherwise reported as unknown |
| Local model | A read-only probe of the Ollama API (`/api/tags`, `/api/ps`) | Reachable or not, and which models are loaded |

Codex's companion plugin records only jobs started with `--background`, so it under-reports; the session files are the source of truth. A Codex window whose reset time has passed is reported as unknown, not as stale usage.

Data points, measured 2026-10-07 (Codex on a Plus plan):

- Six research and plan jobs used 29% of the 5-hour window and 10% of the weekly one.
- Later that day, after about 27M input tokens across research, a 3,400-line plan, a review and one implementation task, Codex stood at 14% of its weekly and 56% of its 5-hour window.
- One burst of adversarial-review jobs took the 5-hour window to 78%. That window is Codex's binding constraint, so its jobs are spaced.
- Copilot's quota turned out to be 7,000 credits a month, not the 300 premium requests first assumed. The burn was about 400 a day early in the month (2,427 used six days in).

The planned thresholds: Codex above 80% of its 5-hour window routes to Sonnet; Copilot above 70% of its month routes to Haiku. Unknown headroom never blocks.

## When to use Opus

Rarely, and only with the maintainer's OK and the reason stated first. Two cases qualify: a Sonnet agent failed twice on the same judgment problem, or a whole-branch design review of something risky. Opus burns the plan's allowance several times faster than Sonnet, so it is never an automatic upgrade. If the maintainer is not there to ask, the answer is Sonnet plus a Codex adversarial pass.

## Deciding to switch

Read the limits before a batch, not during it. Multiply the number of jobs by the cost per job you measured. If the 5-hour window cannot hold the batch, split it across agents rather than waiting for the reset, unless the work is research that can sleep. If a weekly window is nearly spent, keep the expensive tier for what only it can do. Write the measured numbers into [Lessons-learned](Lessons-learned) with the date. Back to [Home](Home).
