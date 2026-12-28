# Sunday combat

A local D&D combat tracker for a table that likes rolling physical dice. The goal is to spend less time looking up bonuses, correcting HP and figuring out who goes next.

**Project status** — Planning and initial setup. The first implementation tasks are open. There is no runnable build yet.

[Build plan · Draft 3](docs/sunday-combat-plan.md) · [Contributing](CONTRIBUTING.md) · [Open Phase 1 issues](https://github.com/DanielOrtiz0220/dnd-project/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+%22Phase+1%22)

## What we're building

**Phase 1 — Shared tracker.** The DM runs a fight from one laptop. Players can join over local Wi-Fi from a browser. Enter a combat sheet once, track initiative, HP and reactions, and fix mistakes without losing the history. Practice encounters leave the campaign roster untouched.

**Phase 2 — 3D battle simulator.** Build a map, move miniatures, select a target and enter physical rolls. A DM can prompt an AI model for an item, character or hazard, review its 3D preview and effects, then approve it for play. The flat view remains usable during a graphics or model failure.

| Part | Technology |
| --- | --- |
| Host and combat rules | Go |
| Browser interface | Svelte, TypeScript and Vite |
| Persistence | SQLite, Goose SQL migrations and validated JSON |
| Phase 2 rendering | Vanilla Three.js in a separate TypeScript module |

## Phase 1 tasks

The first three tasks can start in parallel. Pick one, assign yourself or leave a comment, and check the [contribution guide](CONTRIBUTING.md) before opening a pull request. Each issue includes acceptance criteria and a way to verify the work.

| Task | Depends on |
| --- | --- |
| [#1 Go host and health check](https://github.com/DanielOrtiz0220/dnd-project/issues/1) | **Start here** |
| [#2 Svelte roster and card editor](https://github.com/DanielOrtiz0220/dnd-project/issues/2) | **Start here** |
| [#3 Mill Ambush test data](https://github.com/DanielOrtiz0220/dnd-project/issues/3) | **Start here** |
| [#4 SQLite and Goose migrations](https://github.com/DanielOrtiz0220/dnd-project/issues/4) | [#1](https://github.com/DanielOrtiz0220/dnd-project/issues/1) |
| [#5 Initiative and reactions](https://github.com/DanielOrtiz0220/dnd-project/issues/5) | [#1](https://github.com/DanielOrtiz0220/dnd-project/issues/1), [#3](https://github.com/DanielOrtiz0220/dnd-project/issues/3) |
| [#6 Save and reopen combat cards](https://github.com/DanielOrtiz0220/dnd-project/issues/6) | [#2](https://github.com/DanielOrtiz0220/dnd-project/issues/2), [#3](https://github.com/DanielOrtiz0220/dnd-project/issues/3), [#4](https://github.com/DanielOrtiz0220/dnd-project/issues/4) |
| [#7 Start and resume a practice fight](https://github.com/DanielOrtiz0220/dnd-project/issues/7) | [#5](https://github.com/DanielOrtiz0220/dnd-project/issues/5), [#6](https://github.com/DanielOrtiz0220/dnd-project/issues/6) |
| [#8 HP adjustments and correction history](https://github.com/DanielOrtiz0220/dnd-project/issues/8) | [#7](https://github.com/DanielOrtiz0220/dnd-project/issues/7) |
| [#9 LAN access and character permissions](https://github.com/DanielOrtiz0220/dnd-project/issues/9) | [#7](https://github.com/DanielOrtiz0220/dnd-project/issues/7) |
| [#10 Shared updates and reconnects](https://github.com/DanielOrtiz0220/dnd-project/issues/10) | [#8](https://github.com/DanielOrtiz0220/dnd-project/issues/8), [#9](https://github.com/DanielOrtiz0220/dnd-project/issues/9) |
| [#11 Browser tests and CI](https://github.com/DanielOrtiz0220/dnd-project/issues/11) | [#10](https://github.com/DanielOrtiz0220/dnd-project/issues/10) |
| [#12 Offline build, backup and recovery](https://github.com/DanielOrtiz0220/dnd-project/issues/12) | [#10](https://github.com/DanielOrtiz0220/dnd-project/issues/10) |
| [#13 Sunday playtest and results](https://github.com/DanielOrtiz0220/dnd-project/issues/13) | [#11](https://github.com/DanielOrtiz0220/dnd-project/issues/11), [#12](https://github.com/DanielOrtiz0220/dnd-project/issues/12) |

## Six-turn rehearsal

Use **The Mill Ambush** as a shared test. Start with full HP and the initiative order below. The DM enters final adjustments in Phase 1. All values are fictional.

| Actor | Initiative | HP | AC | Actions |
| --- | ---: | ---: | ---: | --- |
| Luis | 17 | 24 | 16 | Sword +5 to hit, 1d8 + 3 |
| Jose | 14 | 17 | 15 | Chain sweep DC 13, spear +4 to hit, 1d6 + 2 |
| Daniel | 11 | 18 | 14 | Dexterity save +2, manual damage and healing |

| Round | Actor | What happens |
| --- | --- | --- |
| 1 | Luis | Deal 9 damage to Jose. Jose has 8 HP. |
| 1 | Jose | Daniel saves against Chain sweep with 11 + 2. No damage. |
| 1 | Daniel | Deal 3 damage to Jose. Jose has 5 HP and spends a reaction. |
| 2 | Luis | Miss with 7 + 5. Jose's reaction is still spent. |
| 2 | Jose | Refresh the reaction and deal 5 damage to Luis. Luis has 19 HP. |
| 2 | Daniel | Heal Luis for 2, then correct that heal to 4 total. |

**Expected after a restart** — Luis begins round 3 with 23 HP. Jose has 5 HP, Daniel has 18 HP and the correction remains visible.

Compare the same six turns on paper and in the app. Record setup separately. Our proposed targets are under five minutes to start, 20% shorter median turns and zero unresolved errors.

## Public repository

Use original sample data. Keep private campaign files, credentials, join codes and downloaded models out of Git. The maintainers still need to choose a code license.
