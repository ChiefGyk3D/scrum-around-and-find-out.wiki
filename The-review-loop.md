> Hand-written for the pre-release. v0.1.0 will generate or extend this page.

# The review loop

Agents produce output quickly; the loop is what makes it trustworthy. Every task goes through the same cycle, and this page uses the first three tasks of the SAFO build as the worked example, because they happened.

## The cycle

1. **Implement.** A task is built from a complete brief. In this build Haiku implements from the plan's pre-verified code.
2. **Task review.** A Sonnet reviewer that did not write the code checks two things separately: does it match the spec, and is the quality sound. Findings are rated blocking or minor.
3. **Fix rounds.** The lead decides which findings are fixed now and which are parked, with the reason and the cost if the ruling is wrong. A scoped re-review checks each fix round. **The cap is five fix rounds**, and from round four the fix goes to a fresh Sonnet agent rather than the same implementer.
4. **Adversarial pass.** Before merge, security-sensitive code is attacked by Codex, which is told to try to break it, not to approve it. This is a second reviewer of a different kind, run even when CI and the Sonnet review are green.
5. **CI green, then the maintainer merges.**

## What the build showed

| Task | What it was | Fix rounds | What the reviews found |
|---|---|---|---|
| T1a | Scaffold and network guard | 2 | The guard missed `connect_ex`, `sendto`, `sendmsg` and name lookups; the committed plan file itself failed the project's formatter check |
| T1c | `scripts/apply-baseline.sh` | 1, plus a scoped re-review | The script changes repository security settings, so it had to fail closed on `gh` errors and on a failed allow-list fetch |
| T2 | GraphQL client | 4, with a Sonnet re-review and four Codex rounds | See below |
| T3 | `board.yaml` validator | 2, with two re-reviews | Duplicate keys accepted, deep nesting raised `RecursionError`, anchors and aliases not refused, 14 validations that survived deletion of the check |

T1b needed no fix rounds.

### Why the adversarial pass exists: T2

T2 is the token-handling client every mode uses. It was transcribed from the plan.

- The **Sonnet review** found a blocking defect in the plan's own code: the HTTP layer followed redirects and carried the `Authorization` header to the redirect host (reproduced). Fixed in round 1; the client now refuses all redirects.
- The Sonnet re-review said the fix was clean. The **Codex adversarial review** then found a high-severity bug Sonnet had missed: mutations were retried after ambiguous failures (a timeout or a 5xx), so a mutation the server had already committed would be replayed and create duplicate objects. Reproduced.
- Fix round 2 made mutations retry only when the server provably did not process them. Codex's next pass found that an in-body `RATE_LIMITED` error was still retried when the response carried partial data.
- Fix round 3 stopped retrying in-body errors. Codex's next pass found two more: a malformed or null mutation response raised the wrong error type, and `INSUFFICIENT_SCOPES` with partial data dropped that data.
- Fix round 4, by a fresh Sonnet agent, replaced the piecemeal rules with one: after a mutation is sent, anything but a clean success is an **unknown outcome**, reported with everything the server said, never replayed. A table-driven test covers every branch (34 of 41 rows failed against the previous commit). Codex's fourth pass approved with no material findings (our own full gate: 117 passed).

The ledger's own conclusion: the plan's client carried a redirect token leak and three mutation-replay paths, and byte-exact transcription is not a review. That is why the plan, not just the code, is part of what is reviewed.

### The same pattern elsewhere

On 2026-10-07 two other security-sensitive changes outside SAFO were reviewed by Sonnet and then attacked by Codex. On each, Codex found a high-severity issue the Sonnet reviews missed: a loopback guard bypassed through a CDATA section, and credential-bearing login URLs that would reach scan artifacts. Codex's adversarial review of a shared-workflow change found three more real issues. The rule that came out of it: anything security-relevant gets a Codex adversarial review before merge, even when CI and the Sonnet review are green.

## Why a cap and a fresh agent

A reviewer finding a new problem each round is a signal. This is our reading of T2, not a measured rule: it took four rounds because each fix patched the symptoms of one case instead of the classification underneath. Round four, from a fresh agent with the whole picture, fixed the class. The cap forces the question "is the structure wrong?" before the work keeps cycling.

## The costs

Adversarial review is not free: Codex's 5-hour window is the binding limit, so its jobs are spaced (see [Routing-and-limits](Routing-and-limits)). It is used where the cost of a miss is high: token handling, mutation semantics, credential flow, security tooling. Everything else gets the Sonnet review and CI. Back to [Home](Home).
