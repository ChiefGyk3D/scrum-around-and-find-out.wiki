> Hand-written for the pre-release. v0.1.0 will generate or extend this page.

# Board-as-code

**Status (2026-10-08):** the `board.yaml` schema and validator are built on branch `build/group2` and not merged. The modes that apply the file (`bootstrap`, `audit`, `sync`, `reconcile`, `status`) and the Action are planned.

## The idea

A GitHub Project is where the maintainer answers three questions: what is being worked on, by which agent, and what is waiting on a person. That only works if the board is **complete** (every open issue and pull request of every listed repository is on it), **current** (Done means closed or merged, with the date) and **cheap to keep that way** (nobody drags cards). `board.yaml` describes the board once; the tools make the live project match it and keep it matching.

The design rule that shapes everything: **create what is missing, never edit what exists.** Editing an existing single-select field through the API wipes the values on every item, for reasons in the quirks section below.

## What the file holds

```yaml
version: 1
project: {owner: Example-Org, owner_type: organization, number: 1, title: Example board}
repositories:
  - {owner: Example-Org, name: app, default_area: App}
fields:
  - name: Status
    type: single_select
    options:
      - {name: Backlog, color: GRAY, description: "Not scheduled"}
      - {name: In progress, color: YELLOW, description: ""}
      - {name: Done, color: GREEN, description: ""}
  - {name: Sprint, type: iteration, start: 2026-10-06, duration_days: 14, count: 12}
  - {name: Done on, type: date}
views:
  - {name: Board, layout: board, filter: "-status:Done"}
rules:
  status: {opened: Backlog, closed: Done, merged: Done}
  done_date_field: Done on
ui_only:
  - "Roadmap: Date fields = Start date / Target date; Zoom = Quarter"
```

| Section | Meaning |
|---|---|
| `project` | The owner login, `organization` or `user`, the project number (leave it out and `bootstrap` creates the project) and a title |
| `repositories` | Every repository whose issues and pull requests belong on the board. It may belong to a different account than the project. `default_area` and optional `area_rules` choose an item's Area |
| `fields` | `single_select` (with `options`: name, colour, description), `iteration` (`start`, `duration_days`, `count`), `date`, `text`, `number`. Built-in fields are not listed |
| `views` | `{name, layout, filter}`, layout `board`, `table` or `roadmap` |
| `rules` | Which Status an item gets when an issue opens, reopens, closes or merges; `done_date_field`; `new_item_defaults`; `add_closed_days` |
| `agents` | For `agents-status`: the Agent field, which statuses mean working and which mean waiting |
| `ui_only` | Sentences for settings no API can set. `bootstrap` prints them as a checklist and `audit` repeats them |

## The modes (all planned)

| Mode | Trigger | Does |
|---|---|---|
| `bootstrap` | manual | Creates missing fields, the options of new fields, iterations and views. Refuses to change an existing field's options and prints the UI step that does it safely |
| `audit` | schedule, manual | Compares the live board and every listed repository's open work with the file. Exit 0 clean, 1 drift, 2 cannot tell |
| `sync` | issue events | Adds one item, sets Status by the rules, Area by repository, and Done on when closed |
| `reconcile` | schedule, manual | Adds every missing open issue and pull request, flips closed or merged items to Done with the date, fills missing Area. Idempotent |
| `status` | manual | Posts a project status update from a Markdown file |

A colour or description that differs from the file is a note in `audit`, never drift, because the tools cannot change an existing option anyway.

## The file is a trust boundary

Every mode starts by loading `board.yaml`, so the loader (built, on `build/group2`) fails closed. It refuses duplicate keys, anchors, aliases, merge keys, nesting deeper than 64 levels and files over 1 MiB, and every error names the offending key. It also refuses option names YAML would turn into something else (`No`, `yes`, `on` become booleans) rather than guessing. Only PyYAML's `safe_load` machinery is used, with hash-pinned installs.

## Why the API quirks matter

Each of these cost real time, and each is a rule in the design. The dates and evidence are on [Lessons-learned](Lessons-learned).

- **Wiping field values.** `updateProjectV2Field` with `singleSelectOptions` on an existing field replaces every option with a new id. Items store the old option id, so every item's value for that field is gone. The GraphQL client on `build/group2` refuses any document containing `updateProjectV2Field`; `bootstrap` (planned) only creates fields that are missing.
- **`$endCursor`.** `gh api --paginate` finds the next page only if the query declares a variable named `$endCursor` and passes it as `after:`. Without it you silently get one page. The client follows `pageInfo.endCursor` itself and stops if GitHub repeats a cursor.
- **View filters.** `createProjectV2View` takes no filter. A view is created with its layout, then `updateProjectV2View(viewId, filter)` sets the filter in a second call.
- **UI-only settings.** A Roadmap's date fields and zoom, a view's grouping, and the project's built-in workflows (item closed, pull request merged) cannot be set by any API. They live in `ui_only` so a person is told, not left to remember.
- **Fresh items lag in listings.** After `addProjectV2ItemById`, set fields by the returned item node id, and verify the add by the item's identity, not by looking in a listing. `items.totalCount` is supporting evidence only.
- **Cross-owner repositories.** A personal-account repository cannot be linked to an organization project, but its issues can still be added by node id. `reconcile` covers it without linking.
- **Credentials.** An App installation token can write an organization's projects, not a user's. A user-owned board needs a fine-grained personal token or a run from the owner's own `gh` login. The Action refuses the mismatch before any request.

The full field reference (every key, default and refusal) is in `docs/board-yaml.md` on branch `build/group2`; it moves to `main` with group 2. Back to [Home](Home).
