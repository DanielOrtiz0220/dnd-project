# Sunday combat • Build plan

**Draft 3 · December 28, 2026** · [DanielOrtiz0220/dnd-project](https://github.com/DanielOrtiz0220/dnd-project)

Run a fight on one ordinary laptop, let friends join from their browsers and keep physical dice at the table. Measure how quickly everyone can hand off a turn and how easily the DM can fix a mistake.

| Release | What the group can do | How to prove it |
| --- | --- | --- |
| **Phase 1 · Shared tracker** | Enter combat sheets, run initiative, manage HP, mark reactions and correct mistakes. | Run the six-turn rehearsal with one laptop, then with player browsers. Resume after a restart. |
| **Phase 2 · 3D battle simulator and AI creation** | Build a map, select actions and targets in 3D, resolve physical rolls, and create new playable content from a prompt during a fight. | Run the same encounter in 3D. Invent an item, equip it, resolve its effect, add a fourth combatant, undo a change and reload offline. |
| **After Phase 2** | Expand spell management, rest automation, time prompts and remote play based on what the table needs. | Pick one recurring delay and measure the improvement. |

### Technology decisions

**Svelte + vanilla Three.js is the confirmed Phase 2 stack.** Svelte handles the interface. A plain TypeScript module imports Three.js directly and draws the board. Both read the same view of the encounter sent by Go. No framework wrapper is needed.

| Area | Agreed approach |
| --- | --- |
| Host and rules | Go validates commands, resolves rolls and decides which information each browser can see. |
| Browser | Svelte and TypeScript for sheets, the DM dashboard and prompts. Vite builds the app. Load vanilla Three.js only when someone opens a 3D view. |
| Storage | SQLite on the host, numbered SQL migrations run by Goose and validated JSON for flexible definitions. |
| Creation | Phase 2 includes a DM prompt panel for items, characters, terrain, stats and effects. A host-side worker produces editable drafts. |

**Still to validate.** Start with a trusted LAN, optional guest devices, DM-only publishing, a flat board fallback and llama.cpp as the first headless model runner. Confirm the table's edition, house rules, host hardware, model and budget during rehearsal.

**Example roster.** Use **Luis, Jose and Daniel**, in that order, for sample sheets, screenshots, prompts, documentation, demos and test fixtures. Only scenarios requiring more than three combatants may add **Justin, Alex and Luka**, in that order. Use stable IDs internally. All stats and roles are fictional. The naming convention applies to examples, including AI-generated examples, and leaves real campaigns free to choose their own names.

## Phase 1 • A fight the DM can run alone

Start with a saved combat card and a manual HP adjustment. Deliver a usable tracker before adding a 3D scene or model dependency. Players can call out rolls, enter their own sheets from a guest browser or ask the DM to do it.

| Story | Acceptance test |
| --- | --- |
| **1A. As a player, I can enter my combat sheet once.** | Save name, class, level, HP, armor class (AC), initiative bonus, abilities, final save bonuses, feats as notes and favorite actions. Reopen without retyping. Leave unknown values blank. |
| **1B. As DM, I can start a practice battle.** | Pick the three saved sheets, choose who controls each one, enter initiative, break ties and see who is up and next. A practice copy resets without touching campaign data. |
| **1C. As DM, I can keep combat moving.** | Deal damage, heal, set HP, advance, reorder or skip a turn. Correct an earlier value without erasing later changes. Log who changed what. |
| **1D. As a player, I can mark a reaction outside my turn.** | The DM can correct the indicator. With the example rules it refreshes on that actor's next turn. Merely crossing a round boundary or sorting the roster changes nothing. |
| **1E. As a group, we can share a fight.** | One host starts locally and opts into LAN sharing. Guests use a temporary code and the DM grants control. A guest can rejoin. A disconnected player never prevents the DM from continuing. |

The **player** sees their own card, current and next turns, and permitted history. The **DM** sees all cards and NPC details in one roster with expandable notes, shortcuts for adjustments and a way to take over. Keep private AC, HP and notes out of guest responses, logs, errors and future 3D labels.

### The shared example

| Initiative | Actor | HP | AC | Values for this rehearsal |
| --- | --- | --- | --- | --- |
| 17 | Luis | 24 | 16 | Sword +5 to hit, 1d8 + 3 damage |
| 14 | Jose | 17 | 15 | Chain sweep, Dexterity save DC 13. Spear +4 to hit, 1d6 + 2 damage |
| 11 | Daniel | 18 | 14 | Dexterity save +2. Manual damage and healing |

Luis rolls **10**. The total **10 + 5 = 15** meets Jose's AC. A **6** on the d8 becomes **9 damage** and Jose drops to **8 HP**. Next, Daniel rolls **11** against Jose's sweep. His **+2** meets difficulty 13, so this particular action deals no damage. During Phase 1 the group resolves these rolls and records outcomes. During Phase 2 the app supplies the prompts and arithmetic.

Use the [2024 basic rules](https://www.dndbeyond.com/sources/dnd/br-2024/playing-the-game) for this fixture only. Confirm the table's edition before hard-coding any default. All classes can participate. A caster can use a manual effect and their existing spell tracker until resources are automated.

## Phase 2 • A 3D sandbox with an in-game creation tool

**First demonstration.** Use the practice encounter on page 3 of the playtest. Equip Luis with the crescent blade, move him from B4 to D4 and select Jose at E4. Daniel stays at B2. A roll of 10 hits, a 6 on the d8 deals 9 damage, and a 4 on the optional cold die brings Jose from 17 to **4 HP**. The charge is spent once. Refresh the browser and switch to the flat board. Both views must agree on position, HP and charges.

Build that turn with a fixed item definition first. Then create the same item from a prompt. This lets the rendering and AI contributors work independently and makes it possible to diagnose failures in either part.

### 2A. Map maker and shared 3D board

| Story | Acceptance test |
| --- | --- |
| **2A1. As DM, I can build a battle map quickly.** | Choose dimensions and square scale. Paint floor and blocked cells, place walls and props, add elevation, save a layout and reset a practice copy. Start with the 6 × 6 rehearsal. |
| **2A2. As a player, I can see and move my miniature.** | Pan, zoom, rotate within limits and reset to a top-down view. Click a destination or drag to a cell. A keyboard-accessible list and flat grid offer the same move. |
| **2A3. As DM, I can adjudicate exceptions.** | The server checks control, bounds, occupancy and known blockers. The DM can override with a logged reason. Leave cover, line of sight, diagonal cost and unusual movement to the group initially. |

#### How Svelte and Three.js work together

Keep three kinds of state separate. Go owns the battle. The browser holds its latest permitted snapshot plus local selections and drafts. Three.js owns the scene objects, camera and animation frames. A saved encounter contains no renderer objects and opens even on a device without 3D support.

```mermaid
flowchart TD
    Inputs["Roster action or board click"] --> Intent["Typed command with IDs and revision"]
    Intent --> Go{"Go validates the command"}
    Go -->|Accepted| Save["Commit state and history in SQLite"]
    Go -->|Stale or invalid| Reject["Clear preview and explain the conflict"]
    Save --> View["Refresh the permitted browser snapshot"]
    Reject --> View
    View --> UI["Svelte roster, controls and flat board"]
    View --> Scene["Three.js scene and effects"]
```

| Proposed module | Responsibility |
| --- | --- |
| `web/src/encounter/state.ts` | Hold the current server revision and plain typed data. Send commands, ignore older replies and reconcile pending actions. Keep local selection separate from saved state. |
| `web/src/board/BattleBoard.svelte` | Own the canvas, loading indicator, resize handling and flat fallback. Mount the renderer when needed and release it on teardown. |
| `web/src/board/three/scene.ts` | Create one renderer for the mounted board. Update objects by participant or placement ID. Keep camera movement local and redraw only when needed. |
| `web/src/board/three/picking.ts` | Resolve pointer hits to a participant or cell. Send the same selection or movement request as the HTML controls. |
| `web/src/board/three/assets.ts` | Load local models, build approved procedural shapes, cache reusable resources and release them when unused. |
| `ActionPanel.svelte` and `Creator.svelte` | Display roll prompts, edit drafts and ask for confirmation. Keep forms and keyboard navigation in HTML. |

**Example move.** Dragging Luis to D4 shows a temporary outline. The browser sends his participant ID, destination, command ID and expected revision. Go validates the move and returns the new state. If another move occupied D4, remove the outline and reveal the current placement. Rotating the camera never sends a command.

#### Rendering choices

- **Camera and targeting.** Use [OrthographicCamera](https://threejs.org/docs/pages/OrthographicCamera.html) for consistent square size and [OrbitControls](https://threejs.org/docs/pages/OrbitControls.html) for constrained rotation, zoom and pan. Use [Raycaster](https://threejs.org/docs/pages/Raycaster.html) against selectable pieces and terrain. Ignore decorative effects. Map each hit back to a stable ID or cell.
- **Drawing and performance.** Use [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html) with WebGL 2 and [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html) for repeated terrain. [Draw on demand](https://threejs.org/manual/pages/rendering-on-demand.html) after state changes, camera input or resize, and while an effect is running. Start slower laptops at pixel ratio 1 with shadows off.
- **Lifecycle.** Start a lazy import from the [Svelte mount hook](https://svelte.dev/docs/svelte/lifecycle-hooks). Return cleanup synchronously. Ignore late results after unmount. Stop scheduled frames, disconnect observers, remove listeners and [dispose of unused resources](https://threejs.org/manual/pages/how-to-dispose-of-objects.html). A shared texture stays alive until its last user releases it.
- **Recovery.** A missing model gets a labeled placeholder. If the graphics context fails, preserve the active turn and pending roll in the flat view. Rebuild from the latest snapshot on recovery. Never replay a command to restore an animation.

### 2B. Guided physical rolls

1. Luis selects a weapon and targets Jose. The server checks control and turn state. The screen asks for the raw d20. Enter only the kept face if the table rolled two dice.
2. Go reads the saved final attack bonus, applies it once and returns a personalized result. A miss skips damage. A hit prompts for the individual damage dice. A critical for the example sword prompts **2d8 + 3**.
3. Show the arithmetic before committing. One confirmation changes HP and records the result. Do not auto-advance. The DM can pause, cancel, take over or correct.
4. For a save, prompt the defender or DM. Use the declared success and failure effects. Support no effect, damage, healing or a manual ruling. Never infer that every successful save halves damage.
5. Let the DM grant an action directly with a name, dice count, die size, modifier, target, trigger and duration. The same editor handles a generated draft. An unsupported rule stays visible as a DM note.

### 2C. Create items, characters and terrain from a prompt

Add **Create** to the DM toolbar. It opens a side panel while everyone else keeps playing. Offer item, character, prop, terrain, action and effect templates plus free-form creation. Let the DM lock fields, change the model's proposal by hand or request a revision such as “keep the effect and make the blade wider.” No terminal interaction is needed at the table.

> Give Luis a translucent blue crescent blade with a brass grip. Once per encounter, let him spend a charge after a confirmed hit to deal 1d6 extra cold damage. Show a brief frost ring around the target. Keep his usual attack bonus.

| What the preview shows | How the application handles it |
| --- | --- |
| An original crescent blade in a rotatable preview | An approved profile and extrusion create the blade, with grip geometry, brass material, tint, scale and hand attachment. |
| Equipped by Luis, one charge per encounter | The validated definition references an owner, equipment slot, charge maximum and reset rule. No duplicate attack bonus. |
| After a hit, optionally add 1d6 cold damage | The effect definition requests a physical roll. Go applies the damage and consumes a charge together on confirmation. No charge spent on a miss, canceled draft or declined trigger. |
| Brief frost ring | A separate visual preset responds to the committed effect. Disabling animations never changes the damage. |

**Character example.** With Luis, Jose and Daniel already present, ask “Add Justin at F2 in bronze armor with a round shield. Give him 12 HP, AC 14 and a +4 spear attack for 1d6 + 2.” Preview the silhouette, one-cell footprint, stats, controller, actions and initiative placement. The DM supplies any missing choices before adding him. No silent changes to the active turn.

**Environment example.** “Place a cracked ice shrine across C3 and D3. On entry, ask for a Dexterity save against 13. Deal 1d6 cold on failure and nothing on success.” Show a translucent footprint and trigger area. Keep it passable for this exercise. Prevent the same movement command from firing the trigger twice. A novel mechanic can be saved as manual text until a contributor implements and tests it.

### 2D. Headless AI and 3D production

**First implementation.** Add one host-side Go worker behind a provider interface. It receives only the prompt, allowed effect vocabulary, relevant visible context and locked fields. It invokes a configured local [llama.cpp](https://github.com/ggml-org/llama.cpp) executable with a compatible licensed model. Its [single-turn runner](https://github.com/ggml-org/llama.cpp/blob/master/tools/completion/README.md) supports a JSON schema file. Use a small, tested [schema subset](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md). Benchmark the actual laptop before choosing a model or promising live speed.

- **Request.** The host assigns a job ID, requester, encounter revision, timeout and cancellation handle. Run a fixed executable with fixed options, pass prompt text as data and cap resource use. No user-supplied shell command, model-generated code, arbitrary file paths or external URLs.
- **Draft.** Require a version, kind, display name, optional stats, actions, effects, visual description, attachment or footprint, costs, reset policy and unresolved questions. Go checks ranges, dice, ownership, coordinates, available assets, effect duration and trigger loops. Show rejected or unsupported instructions clearly.
- **Review.** Show one editable stat card, a 3D preview, affected cells, and a comparison against the prior version. Let the DM approve, revise, save for later or discard. A failed or canceled job changes no combat state.
- **Publish.** Recheck the current target and board. If the space became occupied, ask for a new placement. Save the approved version, placement, resources and history atomically. Repeated delivery cannot create a second copy. Guests receive only approved data.
- **Recover.** Cache the approved definition and assets on the host by content hash. Reopening a fight never needs the model. Keep manual creation available after timeouts, network loss and missing model files. Undo a safe placement directly and compensate explicitly if later actions depend on it.

**What “brand-new 3D” means.** Use both paths inside the Phase 2 creation panel.

| Path | Delivered result | Tradeoff |
| --- | --- | --- |
| **Live procedural creation** | The model describes bounded outlines, dimensions, materials, approved parts and attachments. The Three.js module builds the blade with [ExtrudeGeometry](https://threejs.org/docs/pages/ExtrudeGeometry.html) and a round grip with [LatheGeometry](https://threejs.org/docs/pages/LatheGeometry.html). Characters combine modular bodies, equipment and effects. | Works without a dedicated mesh-generation GPU. Limited by the geometry vocabulary, available rigs and allowed complexity. |
| **Custom mesh job** | For a unique sculpture or more complex miniature, place a temporary model immediately. A separate job generates or imports a binary glTF model (GLB). Preview the replacement, approve it and retain the same actor ID, HP and abilities. | A new, detailed mesh may take longer and may need a paid provider or powerful machine. Rigging and animation require separate checks. Never block a turn. |

For the custom path, implement local GLB import and one optional generator adapter in Phase 2. Try [TRELLIS](https://github.com/microsoft/TRELLIS) on a suitable worker if available, or a separately approved [hosted text-to-3D service](https://docs.meshy.ai/en/api/v2/text-to-3d). [Meshy requires a paid API plan](https://docs.meshy.ai/en/api/pricing). Confirm budget and data sharing before enabling cloud jobs. Without either service, custom procedural objects and manual imports remain available. No paid account or dedicated graphics card is required to join a game.

**Asset workflow.** Use Blender for optional preparation and GLB as the exchange format for finished models. Store a versioned recipe for procedural objects. Use the same asset code for the DM preview and live board so dimensions, colors and attachment points match. Only the DM can see the preview until approval. On publication, the host sends a content ID and approved version. Each client loads the model through [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html) or builds the approved recipe. A visual replacement never changes the item's rules or grants another charge.

Bundle Three.js and its add-ons from the same pinned package through Vite. Serve assets and any decoders from the host so the board works without internet access. Check file size, geometry and texture budgets, scale, origin, material count, rights and external references before distributing assets. Run the [glTF Validator](https://github.com/KhronosGroup/glTF-Validator) and inspect performance. Use a small selection of [KayKit's CC0 dungeon assets](https://kaylousberg.com/game-assets/dungeon-remastered) for walls and floors so the group can spend time on its own designs.

## What to reuse from GitHub

The public repository was empty at the initial inspection. Reuse established rendering, model inference and testing tools. Keep table rules in the project. GitHub repository pages and source files were checked on December 28, 2026. Counts are rounded snapshots and refer to each linked project. Check compatibility separately from popularity. The search of D&D and virtual tabletop topics found no direct match at 10,000+ stars suitable for this stack.

### Repositories to adopt, evaluate or study

| Repository | Stars · license | Decision and specific use |
| --- | --- | --- |
| [Microsoft Playwright](https://github.com/microsoft/playwright) | 103.7k · Apache-2.0 | **Adopt for testing.** Run the DM and two guests in [isolated browser contexts](https://playwright.dev/docs/browser-contexts). Assert different visibility and one synchronized outcome. |
| [Three.js](https://github.com/mrdoob/three.js) | 123.2k · MIT | **Confirmed for Phase 2.** Import the core library and its camera controls and glTF loader directly in TypeScript. Use the same drawing code for the board and creation previews. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 141k · MIT | **Prototype first.** Headless inference with constrained JSON using local weights. Test cold and warm generation. Model licenses are separate. |
| [Tabler Icons](https://github.com/tabler/tabler-icons) | 23.1k · MIT | **Use selectively.** Import only the Svelte 5 icons needed for actions, reactions, camera reset and undo. Keep text labels. |
| [Ollama](https://github.com/ollama/ollama) | 191.7k · MIT | **Alternative local provider.** If startup costs dominate, compare a warm local service using its [structured output API](https://docs.ollama.com/capabilities/structured-outputs). Choose one local runner. |
| [OpenAI Codex](https://github.com/openai/codex) | 140.4k · Apache-2.0 | **Optional cloud-backed CLI.** [Noninteractive execution](https://developers.openai.com/codex/noninteractive/) can request a schema-constrained final result. Isolate tools and credentials. Verify connectivity, authorization and usage limits first. |
| [PocketBase](https://github.com/pocketbase/pocketbase) | 61.6k · MIT | **Study the source.** Adapt the [embedded UI build pattern](https://github.com/pocketbase/pocketbase/blob/master/ui/embed.go) and [update stream](https://github.com/pocketbase/pocketbase/blob/master/apis/realtime.go) if needed. Keep our own Go host and Goose history. |
| [Pascal Editor](https://github.com/pascalorg/editor) | 27k · MIT | **Study the workflow.** Humans and agents can edit and validate the same scene. Apply that principle to the map editor and the prompt panel. Its React renderer is excluded. |
| [Blender](https://github.com/blender/blender) | 24.5k · GPL-3.0 overall | **Offline asset preparation.** Inspect scale, simplify detailed models and prepare attachment points. No player install. Check rights for each asset. |

**Specialist references.** [TRELLIS](https://github.com/microsoft/TRELLIS) (14.7k, MIT for models and most code, separate submodule terms) can make textured 3D assets, but its documented minimum is an NVIDIA GPU with 16 GB of memory. Keep it optional. [boardgame.io](https://github.com/boardgameio/boardgame.io) (12.5k, MIT) is worth studying for discrete moves and reversible history. Go remains the rules authority.

**Tabletop precedent.** [Masterwork VTT](https://masterworkstudio.com/masterwork-vtt-project.html) describes a Three.js and Vite board with a model-import preview. Borrow the idea of checking scale and facing before placement. Our transport can stay simple until the multiplayer rehearsal shows a delay.

**Other agreed foundations.** [Go](https://github.com/golang/go) (138.7k, BSD-3-Clause), [TypeScript](https://github.com/microsoft/TypeScript) (112.2k, Apache-2.0), [Svelte](https://github.com/sveltejs/svelte) (90.5k, MIT), [Vite](https://github.com/vitejs/vite) (85.1k, MIT), [Goose](https://github.com/pressly/goose) (11.9k, MIT) and [SQLite's Git mirror](https://github.com/sqlite/sqlite) (11.5k, [public-domain deliverable](https://sqlite.org/copyright.html)). SQLite's main development takes place outside GitHub. Check notices at the exact release pinned, including model weights, art and fonts. Record imported assets and their permissions in a manifest.

## Architecture and storage

**Host.** One executable per tested operating system serves the [Vite-built Svelte UI](https://svelte.dev/docs/svelte/getting-started) using [Go embedding](https://pkg.go.dev/embed). Keep the database and imported assets in a writable local folder outside the binary. Only the Go process opens [SQLite](https://www.sqlite.org/whentouse.html). Use [Goose embedded migrations](https://github.com/pressly/goose#embedded-sql-migrations) from numbered SQL files. Test fresh installs, upgrades and restore from backup. Try the [modernc SQLite driver](https://pkg.go.dev/modernc.org/sqlite) in the host packaging test.

**Table.** Default to one laptop. On trusted private Wi-Fi, the DM can share the LAN address and temporary join code. Each guest receives a separate session with approved controls. The DM credential stays local. Avoid exposing the host directly to the internet. Test on the actual Wi-Fi with internet disabled. Use WebGL 2 as the board baseline because [WebGPU requires a secure context](https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API), which an ordinary HTTP LAN address generally lacks.

**Synchronization.** Start with HTTP commands, the caller's updated view immediately, and a revision check about once a second for other devices. If movement or reactions feel delayed, announce revisions with server-sent events and fetch the same filtered view. Never send animation frames through Go.

**Reliability.** Each command has an ID and expected revision. Authorize the caller, deduplicate matching retries, reject conflicting reuse and check for stale state. Apply changes, history and the result in one short transaction. Save unfinished rolls between steps. Never keep a transaction open while waiting for a die, model or network response. A changed target forces a fresh preview.

| Record | Responsibility |
| --- | --- |
| Table, session, membership | Rules profile, revision, host role, guest access and expiry. |
| Sheet version and action | Reusable stats and notes. Store the final attack bonus or save DC, dice, flat modifier and outcome fields. Freeze the used version for the encounter. |
| Actor | One individual with current HP, temporary HP and resources. Copies of a template have independent IDs and HP. Practice copies are disposable. |
| Encounter and participant | Mode, status, round, active participant, initiative, tie order and reaction use. Keep live HP between fights if the table opts in. |
| Pending action and command history | Source, target, step, captured inputs, raw dice, command ID, outcome, public summary, private values and correction reference. |
| Map, cell and placement | Dimensions, scale, terrain, blockers, cell coordinates, facing, footprint and approved visual reference. Persist the starting layout separately from the active scene. |
| Content version and equipped item | Item, character, prop or action definition, owning actor, grant duration, validation status, approved version and links to effects and assets. |
| Effect, resource and preparation | Trigger, condition, target, save, outcome, expiration, counters, tier, reset rule and chosen or always-prepared spells. Use a small supported vocabulary. |
| Generation job and asset | Creator, request revision, status, provider, private draft, warnings, approved version, content hash, recipe or GLB reference, source, rights, scale and preview. Keep host paths private. Retain raw prompts only by choice. |

Use relational fields for frequently changed or queried values. Use validated, versioned [JSON stored as text](https://www.sqlite.org/json1.html) for model drafts, optional homebrew, material recipes and captured action details. Never evaluate scripts supplied by a model or player. Keep campaigns, prompts, keys, downloaded weights and unlicensed art out of Git. Seed only original examples. Any official rules catalog needs a pinned [System Reference Document](https://www.dndbeyond.com/srd) and its attribution.

## Repository execution

1. **First commit.** Initialize the empty default branch with a README, contribution guide, data exclusions, design notes and an agreed code license. Record the names policy and the two release demonstrations. Keep this step separate from the first implementation review.
2. **Phase 1 pull requests.** Establish `cmd/table/`, `internal/store/`, `web/` and one migration. Save and reopen Luis's card as part of the three-person fixture. Add initiative and corrections, then practice copies, guest access and recovery. Package a host build.
3. **Phase 2 shared contract.** Commit the three-person encounter, the 6 × 6 layout, a sample blade recipe and filtered DM and player responses under `testdata/`. Agree on participant IDs, cells, rolls and revision checks. Prove one move and one attack through the flat view.
4. **Phase 2 board.** Mount the Three.js canvas in Svelte. Draw the board, pick targets, move Luis and test an occupied destination. Load one local GLB. Demonstrate that switching views keeps the pending roll intact.
5. **Phase 2 creation.** Connect the editable preview and procedural blade to the guided attack. Add the headless runner, validation, approval and optional mesh worker. Verify the same attack with both the fixture and a generated definition.
6. **Phase 2 release.** Run the printable rehearsal on two laptops with internet disconnected. Test the model provider separately. Verify that play continues through a missing model, a renderer failure and a reconnect before packaging the host build.

| Agent workstream | Owns | Review demonstration |
| --- | --- | --- |
| Rules and host | `internal/combat/`, `internal/httpapi/`, storage and migrations | The same attack through either interface produces one correct change. |
| Svelte and Three.js | Browser state, controls, `web/src/board/` and asset rendering | Select and move by pointer or keyboard. Switch views and reload without losing a turn. |
| Creation and assets | `internal/generation/`, content schema and asset validation | A prompt yields an editable, bounded proposal. A timeout never blocks a turn. |
| Integration and playtest | Browser scenarios, release packaging and `docs/` | Rehearse the printable script on real laptops. Review permissions, licensing and recovery. |

Agree on example inputs before parallel work. The host team owns the command format. The creation team owns the draft format. UI and rendering contributors can work from fixed examples until both services are ready. Each pull request should include one visible outcome, a test and a manual fallback. One maintainer reviews another's change. Rotate demos and invite non-coders to write encounters or observe delays. Ask Jason about priorities and what he would enjoy contributing before assigning roles.

## Release checks

- **Rules.** Test ties, attack rolls of 1 and 20, ordinary saves, impossible die faces, damage modifiers applied once, zero HP, capped healing and the reaction reset. Test a second copy of a sheet with independent HP.
- **Storage and clients.** Test a lost response, concurrent End Turn, stale target, canceled action, restart mid-roll, failed migration, restored backup and guest attempts to see private fields. Inspect network payloads as well as screens.
- **Practice encounter.** Use pages 3 and 4 of the worksheet. Confirm the same target by roster and pointer. Retry the blade effect, refresh and verify Jose has 4 HP and the blade has zero charges. Verify approval adds only one Justin. A disabled animation must have no effect on damage.
- **3D performance and recovery.** Rehearse on the slowest laptop with a 30 × 30 board, six approved actors and repeated scenery. Target at least 30 frames per second while orbiting and no continuous redraw when idle. Open and close the board ten times. Check for duplicate input, abandoned canvases or growing resource counts. Remove a model, simulate context loss during a pending roll and restore the board offline.
- **Build boundary.** Confirm the tracker can start without fetching the 3D bundle. Keep Three.js imports inside the rendering module. Run command and rule tests without a browser or graphics device.
- **Generation.** Test at least 20 prompts across kinds. Record cold and warm times, median and 95th percentile, rejection reasons and edits before approval. A proposed target is an editable draft in 10 seconds for a warm routine request. Compare against manual creation. Test malformed output, a blocked cell, canceled job, duplicate approval, unavailable service, huge model, missing texture and reload without inference.
- **Sunday.** Run the six-turn rehearsal on paper and with the tracker. Alternate the order next time. Record setup and per-turn time, including corrections. Targets are under five minutes to begin, 20% shorter median turns and zero unresolved errors. Repeat in 3D. Treat the timings as an initial estimate.

## Decisions after the rehearsal

1. Which edition, critical-hit rules, visibility defaults and house rules should govern the first live game? Which exception should remain manual?
2. Can players end turns and propose content? Who approves new effects, owns backups and decides when practice changes become permanent?
3. Which camera angle makes targeting easiest? Does the grid stay readable on the smallest screen, and which effects can we turn off to keep it responsive?
4. Which host should set the performance target? Can prompts ever leave that laptop? What cost and wait time are acceptable for detailed models?
5. Which part does each person want to own? Ask Jason which delay he wants to remove first.

**Later work.** Add spell pools by tier. Spend once when a slot-based cast is confirmed, even on a miss or successful save. Exempt canceled previews, cantrips and eligible free casts. The DM selects actors for a long rest, reviews changes, resets eligible resources and lets clerics keep or revise chosen spells while preserving always-prepared choices. Compare the group's rules with [spellcasting](https://www.dndbeyond.com/sources/dnd/br-2024/spells) and [class preparation](https://www.dndbeyond.com/sources/dnd/br-2024/character-classes). Consider optional pausable turn prompts and secure remote play as separate follow-ups.
