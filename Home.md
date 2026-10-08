> Hand-written for the pre-release. v0.1.0 will generate or extend this page.

# Scrum Around and Find Out

SAFO (Scrum Around and Find Out) is built for one maintainer working evenings and weekends across a dozen repositories, with a team of AI agents. Agents multiply output. Without a lead, review gates and one place to see the work, they multiply unverified churn instead. SAFO is three things:

1. **A GitHub Project defined as code.** `board.yaml` describes the fields, options, iterations and views. An Action and a command line, `safo`, apply it and keep it current (`bootstrap`, `audit`, `sync`, `reconcile`, `status`). See [Board-as-code](Board-as-code).
2. **Agent routing.** `agents.yaml` says which agent gets which kind of work, from one maintainer's measurements: Claude Code (Sonnet, Haiku, Opus), OpenAI Codex, the GitHub Copilot coding agent and a local Ollama model. See [The-agent-team](The-agent-team), [Routing-and-limits](Routing-and-limits) and [Local-LLM](Local-LLM).
3. **A playbook and a lessons log.** Why the team is run this way, and what broke. See [The-review-loop](The-review-loop) and [Lessons-learned](Lessons-learned).

## Status (checked 2026-10-08)

SAFO is being built toward v0.1.0. Most of it does not exist yet.

| Piece | State |
|---|---|
| Scaffold, CI on git-your-ship-together, `scripts/apply-baseline.sh` | Built, merged on `main` |
| GraphQL client (T2) and `board.yaml` schema and validator (T3) | Built on branch `build/group2`, not merged |
| All five board modes, the Action, `safo route`, `safo usage`, `safo local run`, `safo hooks`, `agents-status` | Planned |

Every page here says what is built and what is planned. When a page describes a rule "the code enforces", check the status table first: until the branch merges and the later groups land, that is the design, not shipped behaviour. The [Roadmap](Roadmap) lists the pull-request groups.

## Pages

- [Board-as-code](Board-as-code): the `board.yaml` concept and the GitHub API quirks behind its rules.
- [The-agent-team](The-agent-team): roles and defaults.
- [Routing-and-limits](Routing-and-limits): the routing order, plan limits and when to use Opus.
- [The-review-loop](The-review-loop): implement, review, fix, and the adversarial pass.
- [Local-LLM](Local-LLM): what a local model is good and bad at.
- [Lessons-learned](Lessons-learned): dated entries.
- [Roadmap](Roadmap): v0.1.0 status.

Source and issues: [ChiefGyk3D/scrum-around-and-find-out](https://github.com/ChiefGyk3D/scrum-around-and-find-out). Licence: MIT.
