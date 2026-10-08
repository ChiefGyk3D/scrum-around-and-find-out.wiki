> Hand-written for the pre-release. v0.1.0 will generate or extend this page.

# Roadmap

v0.1.0 ships when `bootstrap`, `audit` and `reconcile` are proven against the real suite board. The build is split into seven pull-request groups, each a set of tasks committed one at a time on a branch. The maintainer merges every group. Status checked 2026-10-08.

| Group | Branch in the plan | Tasks | What it holds | Status |
|---|---|---|---|---|
| 1 | `build/baseline` | T1a to T1c | Python scaffold and network guard, CI callers and repository files, `scripts/apply-baseline.sh` | **Merged on `main`** |
| 2 | `build/core` (built on `build/group2`) | T2 to T4 | GraphQL client, `board.yaml` schema and validator, `audit` mode | T2 and T3 **built on `build/group2`, not merged**; T4 (audit) planned |
| 3 | `build/modes` | T5 to T7 | `bootstrap`, `reconcile`, `sync` and `status` modes | Planned |
| 4 | `build/action-cli` | T8 to T9b | The Action (`action.yml`), credentials, the `gh auth token` command line, `agents-status` | Planned |
| 5 | `build/routing` | T9c to T9g | `agents.yaml`, `safo usage`, `safo route`, the outcomes log, `safo local run` | Planned |
| 6 | `build/docs` | T10a to T10c | Documentation in `docs/`, the privacy test, wiki publishing through GYST's existing wiki workflow | Planned |
| 7 | `build/dogfood` | T11 | Audit the real suite board and this project's own board | Planned |

After group 7 comes T12: the git-your-ship-together hand-off (its `project-sync.yml` becomes a thin wrapper around the Action) and the release, with signed tags.

`safo hooks` is also planned for v0.1.0. It is not yet in the written plan or the design spec, so no group is assigned to it.

## Where the numbers stand

The plan was validated task by task in a scratch repository before the build started, so its test counts are targets, not results. The amended plan builds from a baseline of 161 collected tests (160 passed, 1 skipped), which is where the branch stood after T3 (last recorded gate: 160 passed). It expects to finish at 513 passed. Nothing past T3 has been built or run.

## How a group is built

Each task is implemented from the plan, reviewed, and fixed until the review is clean. See [The-review-loop](The-review-loop) for how that went for T1 to T3, including how many fix rounds each needed. Back to [Home](Home).
