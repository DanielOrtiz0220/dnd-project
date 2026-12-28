# Contributing to Sunday combat

Start with the [Phase 1 task list](README.md#phase-1-tasks) and the [build plan](docs/sunday-combat-plan.md). The first release is a shared tracker that the DM can run alone. Keep changes small enough to demonstrate in one turn.

## Pick a task

1. Check the issue’s prerequisites, assignees and linked pull requests. Pick an unclaimed issue with its prerequisites met.
2. Assign yourself if you can. Otherwise leave a comment saying which part you want to take. If you want to pair, say so in the issue.
3. Before changing a shared JSON field, command or database record, post an example in the issue so the other contributors can build against it.
4. If you are blocked, describe what you tried and link the dependency. A screenshot, sample input or failing test is useful.

You can also contribute by timing the [six-turn rehearsal](README.md#six-turn-rehearsal), checking keyboard navigation or writing down a house rule that needs a manual override.

## Work on a branch

Clone the repository once. If you work from a fork, use its clone URL.

```sh
git clone https://github.com/DanielOrtiz0220/dnd-project.git
cd dnd-project
```

Update your local main branch before starting a change. Substitute your issue number and a short description for the example branch name.

```sh
git switch main
git pull --ff-only
git switch -c issue-3/mill-ambush
```

Use the setup commands documented by the relevant implementation task as they land. If you introduce a tool, include its version and a reproducible command for the next contributor.

## Keep changes compatible

| Area | Working agreement |
| --- | --- |
| Go host | Go decides permissions and outcomes. Keep the combat rules testable without a browser or database. Make retries safe. |
| Storage | Use numbered Goose SQL migrations. Coordinate the next number before merging. Add a new migration for changes to a schema already in use. Test both install and upgrade. |
| Web | Use Svelte, TypeScript and Vite. Keep manual controls and keyboard access available to the DM. Phase 2 adds vanilla Three.js behind a separate rendering module. |
| Examples | Use Luis, Jose and Daniel, in order. Only add Justin, Alex and Luka, in that order, when an example requires more than three actors. Use fictional stats and stable IDs. |
| Testing | Check the normal case, a mistake and recovery. Tell reviewers which checks you ran and which still need a second device or another person. |

## Protect the table

This is a public repository. Use original examples in fixtures, screenshots, tests and public reports. Keep real character sheets, campaign notes, private maps, database files, join codes, credentials and model downloads out of Git. Check staged files even when an ignore rule exists.

Record the source and permission terms for any third-party material before adding it. The maintainers still need to choose a project code license. Discuss new dependencies and any service that sends prompts off the host before integrating it.

## Open a pull request

Target `main` and keep the change focused on one issue. Link the issue with `Closes #N` when the PR completes it. Use `Refs #N` for partial work. A useful description answers four questions.

- What can the DM or player do now?
- How can another contributor reproduce it from a clean checkout?
- Which checks passed, and what still needs verification?
- How does the table recover if the operation fails?

Include a screenshot for visible changes or a sample request and response for an API change. Ask another maintainer to review and, where practical, repeat the demo. Rotate who demonstrates the work and bring unresolved gameplay decisions to the group.
