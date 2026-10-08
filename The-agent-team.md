> Hand-written for the pre-release. v0.1.0 will generate or extend this page.

# The agent team

The team is one human maintainer and several kinds of AI agent. The Project board is the single place the work shows up, and every card carries an **Agent** field naming who owns it. SAFO does not run agents: the lead reads the routing answer, sets the card and hands out a brief. (Routing commands are planned; today the table on [Routing-and-limits](Routing-and-limits) is the rulebook.)

| Role | Who | Does | Does not |
|---|---|---|---|
| Lead | The Claude Code session the maintainer talks to | Plans, splits work into cards, sets the Agent field, writes briefs, reviews results, keeps the board current | Merge, or decide what only the maintainer can |
| Implementers | Claude subagents: Haiku for mechanical transcription, Sonnet when judgment is needed; sometimes Codex or the Copilot coding agent | Build one task from a complete brief | Choose their own scope |
| Task reviewers | A Sonnet subagent that did not write the code | Review every task for spec compliance and quality | Review their own work |
| Adversarial reviewer | OpenAI Codex | Tries to break security-sensitive code before it merges | Resume a thread across git worktrees; commit from inside its sandbox |
| Local model | A home Ollama server | Text in, text out: summaries, triage drafts, first drafts. Free | Security decisions, code that ships unreviewed, precise technical prose |
| Maintainer | A person | Decisions, hardware and bench work, every merge | |

## Defaults and why

- **Sonnet is the default** for implementation and review. Opus costs several times more of the plan's allowance, so it is used only with the maintainer's OK and the reason stated, and the lead never upgrades silently. See [Routing-and-limits](Routing-and-limits).
- **Haiku transcribes; it does not decide.** In this build Haiku implements each task from the plan's code. It copies exactly, bugs included, so every task still gets a Sonnet review and risky code gets an adversarial pass. See [The-review-loop](The-review-loop).
- **Codex** is used for research, plan writing, implementation from a complete plan, and the adversarial review. Its sandbox cannot commit inside a git worktree or open sockets, so the lead runs the full test suite and commits Codex's work.
- **Copilot coding agent** takes small, fully specified, single-repository issues. Every one of its pull requests goes through a Claude review before merge: of the first four, all needed fixes.
- **The local model is the cheapest agent.** Anything text-in, text-out goes to it first and a Claude model checks what will be applied. See [Local-LLM](Local-LLM).
- **The maintainer merges.** Agents open pull requests and report. CI green is the bar; a person decides. That gate never moves.

## A card's life

1. An issue exists, is on the board, and has the Agent field set.
2. A brief goes in as a comment: the task, the files, the acceptance test, what not to touch. A brief that needs the conversation it came from is not complete. Codex gets a self-contained prompt that reads its state from files.
3. The agent works on a branch and opens a draft pull request linking the card.
4. A result comment says what changed and how it was checked, using numbers from running the checks, not from memory.
5. A fresh reviewer from another agent or model reviews the diff and the claims.
6. CI is green, then the maintainer merges.

Two gotchas from the lessons: "no checks reported" on a pull request means look at `mergeable` first (a conflicting pull request gets no runs), and a stacked pull request must be retargeted to the default branch before merging once its base has merged. Back to [Home](Home).
