> Generated from docs/home.md at e3c9ddb. Edit the repository file, not the wiki.

# Scrum Around and Find Out

A GitHub Project defined as code, an Action that applies it and keeps it current, and a playbook for running a
small team of AI agents (Claude, Codex, Copilot) under one human maintainer, with the lessons that shaped it.

## Read in this order

- [Journey](Journey): a worked path from an issue to a merge.
- [Design principles](Design-principles): confidentiality, integrity and availability guide every change.
- [Why](Why): the problem, and the idea that the board is the one place work is visible.
- [Roles](Roles) and [Routing](Routing): who does what, and which agent a task goes to (routing is generated from `agents.yaml`).
- [Personas](Personas): the four roles (implementer, reviewer, adversarial reviewer, transcriber) and six packs defined in the Department of Internal Arguments, how SAFO relates to them, and how to install and update them.
- [Agent profiles](Profiles): how to brief each agent, with every claim tied to a pointer at a measurement (the loader, the evidence check and the rendering into `examples/harness/` are built).
- [Usage, routing and outcomes](Usage): measure what each agent has left, get a recommendation, and keep a log of how it went.
- [Spend report](Spend-report): `safo spend`, the weekly weighted token-spend report and stored baseline every token-savings change is measured by.
- [Audit chain](Audit-chain) shows how to record events, verify a checkpoint and export verified records.
- [Port ledger](Port-ledger): one row per SAFO item with its port decision for the portable edition: ported, port as configurable, deferred (with its blocking issue), proposed, or not ported and why.
- [safo-pace](Pace): `safo-pace`, the weekly pace routing mode, its thresholds and what each mode does to routing.
- [Multi-pool pace](Multipool-pace): provider-qualified usage readers (Claude, Codex, Antigravity), unified class markers, and 5h/weekly multi-pool balancing.
- [Pace guard](Pace-guard): advisory dispatch warnings based on weekly pace.
- [Pace routing guard](Pace-route): how weekly pace affects dispatch routing and guard checks.
- [Digest](Digest): `safo-digest`, run an allow-listed command, save the full output privately and print a small capped digest.
- [Impacted tests](Impacted-tests): `scripts/impacted-tests.py`, which changed files map to which tests for a targeted run, and when it says run the full suite. CI stays the judge.
- [safo-ship](Ship): the tested merge watcher: pins the head, waits for `CI green` and every required check, checks review threads, merges that commit; `--queue` takes several PRs one at a time with head-lag retry, update-branch and named stops (exit codes 8 and 9).
- [safo merge](Merge): the lead's head-pinned merge for development repos: a per-repo `stage` in agents.yaml (unlisted is production and refuses), then the pin, the named gate on that commit, review threads and mergeability, squash with `--match-head-commit`, read back; `--wait` is bounded.
- [safo-threads](Threads): list the open review threads of a pull request and reply to and resolve them from a strict dispositions file.
- [safo-protect-threads](Protect-threads): turns on required conversation resolution on a default branch with one GraphQL field, dry run first, read back after.
- [No hidden work](No-hidden-work): the hard rule: an issue and a board card before any work starts, and how it is enforced.
- [Threat model before build](Threat-model): an AI-facing issue names its threat model, or says why none applies, and how the file itself is checked.
- [SAFO threat model](Safo-threat-model): the threat model of SAFO as a whole: assets, actors, trust boundaries, 25 ranked risks, a mitigation and a verification for each, and what SAFO does not guarantee.
- [Untrusted model paths](Untrusted-model-paths): every path that sends text to a model, with its inputs, outputs, privileges, guards and open gaps.
- [Model output validation](Model-output-validation): the shared fail-closed rules applied before model text is parsed or displayed.
- [Agent sandbox policy](Agent-sandbox-policy): sandbox mode, network, secrets and external-write rules per agent role.
- [MCP confinement](Mcp-confinement) shows how to launch an offline MCP server with a dedicated data directory.
- [System policy](System-policy) explains how to check which policy file takes precedence and when SAFO refuses a lookup.
- [Untrusted-data canaries](Untrusted-data-canaries): the data block, per-call canary and counts-only events log for text that reaches a model.
- [Gemini](Gemini): the free-only provider for public material, and the approval gate on every paid call.
- [Decode-to-execution guard flow design](Decode-guard-flow): the proposed flow-based replacement for the decode-and-sink heuristic, with architecture choices, measurement gates, adversarial tests, and a staged rollout.
- [Guard command capture](Guard-capture): the off-by-default, redacted, local-only stage-0 command corpus and its count and wipe commands.
- [Guard-fix gate](Guard-fix-gate): the CI check that a guard change brings a companion test and corpus case and that a corpus cannot shrink, plus the sanitized replay fixture.
- [Gemini keys](Gemini-keys): enrolling, rotating, backing up and revoking the security keys that sign paid approvals.
- [Gemini enrollment](Gemini-enrollment): the maintainer runbook: enroll hardware keys, test a second device, make a release key, build the root-owned signer lines, rotate and revoke; plus a read-only preflight.
- [Gemini passkeys](Gemini-passkeys): the opt-in passkey tier: real ES256 and EdDSA verification (optional `safo[passkeys]` extra); enrollment and approval wiring not built.
- [Gemini broker](Gemini-broker): the design of the privileged broker that will hold the paid key, the approval records and the spend ledger, with image generation as the first case. Design only.
- [Gemini broker threat model](Gemini-broker-threat-model): assets, actors, ranked risks, mitigations and verifications for that design.
- [SubQ overflow](Overflow-subq): optional, off-by-default public-only SubQ overflow client with dev-only credentials and a locked microdollar budget ledger.
- [The Action](Action): what it trusts from its caller: the trusted events, the bound revision the board file is read from, and what is and is not guaranteed.
- [safo hooks](Hooks): how Claude Code is made to hold the lead to `agents.yaml`, and what the guard cannot prove.
- [safo-agy-hook](Antigravity-hooks): the fail-closed Antigravity CLI hook shim and envelope adapter for SAFO guards.
- [safo-review-gate](Review-gate) checks local Daybreak receipts before a pull request opens.
- [safo-rmguard](Rmguard): the Bash hook that blocks wildcard and parent deletes in shared dev directories.
- [safo-pool-guard](Pool-guard): the PreToolUse hook that denies a worker launch aimed at a pool clearly hotter than a cooler worker pool.
- [safo-idle-check](Idle-check): the Stop hook that blocks the end of a turn while workers are under the floor and ready work exists.
- [Idle policy](Idle-policy): the `safo ready` source, idle rule, debounce and owner-controlled block rollout.
- [Approval broker](Approval-broker): proposed root-owned approval boundary.
- [Approval broker skeleton](Approval-broker-skeleton): refusal-only socket activation.
- [Key approval](Key-approval): approval for gated model tiers.
- [Key approval rollout](Key-approval-apply): applying the policy.
- [Key management](Wiki-key-management): enrolling, revoking and recovering hardware keys.
- [Key approval recovery](Key-approval-recovery): lost keys and recovery.
- [Changelog](CHANGELOG): changes by release.
- [safo-shared-venv](Shared-venv): one read-only, hash-locked venv per lockfile shared by every agent, built once under a lock, with its trust boundary.
- [safo-claude-run](Claude-run): client-neutral headless Claude Code (`claude -p`) worker runner with fixed classes, brief and pace checks, worktree checks, allowlisted env, and ledger.
- [safo-codex-run repository checks](Codex-run): what the wrapper checks in a worktree before codex starts, and the residual risk it does not close.
- [safo-agy-run](Agy-run): headless Antigravity workers on the Gemini and 3P Sonnet quota pools, for any lead, with fixed classes and the same checks as codex-run.
- [Key approval UX](Key-approval-ux): `safo-key-ux`, single-step YubiKey approval UX with firmware 5.8 CTAP 2.3 preference and `<5.8` FIDO2 fallback.
- [Podman isolation](Podman-isolation): `safo-podman-check` and Tier-2 rootless Podman worker isolation for untrusted and high-risk runs.
- [Tier-2 Podman worker isolation threat model](Podman-threat-model): living OWASP Threat Dragon v2 threat model (`P01`-`P14`) with CIA, STRIDE, MITRE ATT&CK, and MITRE ATLAS traceability.
- [Tier-2 Podman Stage 2 architecture](Podman-stage2-architecture): implementation specification for Phases 2B-2D (hardened OCI image, host auth/egress broker, opt-in runner wiring, and rollback contract).
- [The orchestrator](Orchestrator): the lead is a project manager and never waits; the 2026-10-25 incident and the monitor-agent brief.
- [Dispatch guard exemptions](Exemptions): owner-signed exemptions for known guard false positives, one rule and scope each, 30 days at most.
- [Sprint plan](Sprint-plan): plan sprint work with board metadata.
- [Protection audit](Protection-audit): `safo protection --all` audits every board repository's default branch against the standard.
- [Git on an untrusted checkout](Git-hardening): how the safegit module runs git on a fork head or agent worktree without starting anything the repository names.
- [Branch-protection baseline](Branch-protection-baseline): the standard (CI green, strict, conversation resolution), the BASIC gate, secret scanning, and the owner-run rollout plan.
- [Look before instructing](Look-before-instructing): prior art, then the vendor's docs page, then the live system; never a click path from memory.
- [Done means verified](Done-means-verified): "done" needs an observation this turn through the user's path, plus the destructive-step checklist.
- [Access planning](Access-planning): plan the whole job, ask once for the union of scopes, no broader fallback, drop write scopes at the end.
- [Act, then report](Act-then-report): a known fix inside approval is done this turn; the four reasons to ask; reports open with the result.
- [Where unfixed security findings live](Security-findings): a safe summary in public, the detail in a local ignored path or a draft advisory.
- [Handoff](Handoff): how work moves from a card to a merged pull request without losing the thread.
- [The review loop](Review-loop): the implement, review, fix and adversarial cycle, with what the build showed.
- [Multi-framework review](Multi-framework-review)
- [Claude Code plugins](Plugins): set up the Codex and Ollama plugins, and where each one fits.
- [Prerequisites](Prerequisites): the tools, plugins, packs and accounts SAFO leans on, with verified minimum versions, and `safo doctor` to check them.
- [Local memory](Mem) covers storing, finding and checking notes by trust zone with `safo-mem`.
- [Local LLM](Local-llm): what a local model is good and bad at, and the guard that keeps it from evicting a resident model.
- [Local drafts](Local-draft): `safo-draft`, local-first drafts of issues, pull requests and comments, checked in code before filing, and short digests of CI logs and board drift.
- [Coding model benchmark design](Model-benchmark): a proposed coding model evaluation and task inventory.
- [Local LLM evaluation](Local-eval): how well the local models do on the work SAFO routes to them, scored by code only, and the routing table.
- [Testing model clients](Testing-model-clients): test model clients against hostile replies without a real model or external network access.
- [Brief scan](Brief-scan): `safo-brief-scan`, a standalone check that scans a brief or report for credentials and private data before it leaves the machine.
- [Instruction scan](Instruction-scan): `safo-instruction-scan`, a report-only scan of agent instruction files in an untrusted checkout, run before an agent loads them.
- [safo-remerge](Remerge): merge `origin/main` into a branch, keep both sides of changelog, home and README list conflicts, hand anything else to an agent.
- [Runner-first](Runner-first): `safo-runner-check`, which keeps heavy work on a public repo for the runner and prints the ra-remote command.
- [Heavy-work offload](Heavy-offload): `safo-suite`, run a heavy command for a worktree on a configured target (the runner today, a pool later), optional, with one explicit local fallback.
- [Pre-clone check](Precheck): a git-bouncer wrapper that clones only the commit it attested and refuses on anything but a clean pass, off by default.
- [Shared GitHub API budget and card edits](Ratebudget): `ghw`, `safo-ratebudget` and `safo-card`: one budget view for every session, one REST call per card edit.
- [Write surface](Write-surface): `safo write-surface` lists the client write tools SAFO can read as one path, old, new shape and the ones reported unsupported.
- [safo-cards](Cards): sets Kind, Epic and Effort (with Area and Priority defaults) on cards from a table at issue creation, REST only, read back after every write.
- [Kind for open cards and a reconcile write cap](Board-kind): `safo kind` writes Kind from rules and an approved map; `reconcile --max-writes` stops cleanly.
- [The idea gate and cross-project line](File): `safo-file` matches an idea against the tracked repos, `gh repo list` and memory, requires one answer, and counts cross-project issues.
- [Limits](Limits): reading each tool's real usage and deciding when to switch.
- [Board](Board) and the [board.yaml reference](Board-yaml): the project as code.
- [Approval issues](Approvals): how a gate or change approval is read and what it must say.
- [agents-status](Agents-status): one read-only view of what every agent is doing.
- [activity](Activity): what Codex, the plan windows, the spend ledger, the local model and Copilot review are doing, read only.
- [Lessons](Lessons): what went wrong, the evidence, and the rule the code enforces now.
- [Measurements](Measurements): dated, aggregated first-month measurements and current collection capabilities.
- [Adoption](Adoption): create an App, write a `board.yaml`, run it.
- [Privacy check](Privacy): what the public files are scanned for, and how to add your own private terms safely.

The source of these pages is the `docs/` directory of the repository. The wiki is a generated mirror: edit the
files, not the wiki.

- Model approval key listings enrollment and revocation are available with `safo approve keys list` `safo approve keys add` and `safo approve keys revoke` and `safo approve keys remove`; see [usage](Usage).
