# Roadmap

> **Last updated:** 2026-12-28

This is the order of work. The Exclusion Zone comes first and the VR link comes last. No step has a delivery date; what is built and what is missing is listed under [milestones](MILESTONES.md#progress-by-gate).

| Step | Work | State |
| --- | --- | --- |
| 1 | **Zone and assets.** Build the [Exclusion Zone](ZONE.md), create its assets and make them work: doors open, vehicles drive, devices and tools can be used | In progress |
| 2 | **Base systems in worlds of their own.** Medical care, combat, vehicles, water, destruction, animals, trade and NPC life are each built and tested in a separate world | In progress |
| 3 | **First merge in the zone.** Bring these systems together on the zone map for the first time, in one simulation | Next; some systems already run there |
| 4 | **Optimise, improve, fix.** Performance and frame rate, better graphics, and repairs to the systems once they run side by side | Planned as a phase of its own; single improvements happen all the time |
| 5 | **VR link.** Optimise headset rendering, then finish the runtime milestones below | After step 4 |

```mermaid
flowchart LR
    A[1 Zone and assets] --> C[3 First merge in the zone]
    B[2 Base systems in own worlds] --> C
    C --> D[4 Optimise, improve, fix]
    D --> E[5 VR link]
```

## VR link milestones

The VR link already works on the project's Quest 3. Its graphics are not optimised yet, so large maps lag in the headset. That is why it follows after the zone and the optimisation phase. The earlier target dates are withdrawn.

| Milestone | Goal | State |
| --- | --- | --- |
| M0 | Native feasibility: handshake, tracking, video in headset | Done on one Quest 3 |
| M1 | Stable session, reconnect and sleep recovery | Partial |
| M2 | Complete controller and hand input | Partial |
| M3 | Full-resolution GPU rendering and encoding in the headset, fluid on large maps | Partial (offline) |
| M4 | Long-running host service | Groundwork |
| M5 | OpenXR runtime alpha (standard VR apps) | Planned |
| M6 | Headset audio and haptics | Planned |
| M7 | Launching games, returning to home | Planned |
| M8 | Performance benchmark on documented hardware | Planned |
| M9 | Packaging and public beta | Planned |

Help is welcome for sound design (ambience, weather, water, footsteps, interface) and for 3D models and textures; see the [contribution notes](../CONTRIBUTING.md).

In parallel, the world track is moving gameplay from the older home code into one shared simulation. The desktop console enables the new path by default; the native headset path still uses the older one. The multiplayer codec and server pass synthetic and loopback checks, while live crossplay remains open.

## Vision: a sandbox engine and online open world

The steps above are the way there. The overarching goal: **qlink** is being built as a **sandbox engine** whose currently developed modules will all come together into **one unified construct** — a single simulation for everything together, set in an **online-playable open world** that people can enter from VR or from a normal PC desktop, alone or together.

- **Modular build-up into one whole.** Today's separate scenes and domain modules (health and medicine, melee and firearms, NPC everyday life and battle tactics, vehicles, aircraft, voxel earth, fire and indoor air, weather, water, architecture and material damage) are building blocks of one engine, designed to operate side by side in the same simulation rather than stay isolated demos.
- **One simulation for everything together.** Bodies with organs and injuries, medical care, materials that break, vehicles that deform, digging and soil, fires and airflow, water, weather, foliage and NPCs are being connected through one authoritative simulation. The target is for interactions to change shared simulated state with declared models and limits; the complete integration remains open.
- **Online-playable open world.** The target is a persistent, contiguous open world that streams regions and player constructions and can be played online with others. Existing islands, markets, ranges, hospitals, arenas and race circuits are separate authored scenes today; contiguous streaming and public online play remain planned work.
- **One world, two ways in.** Players enter through VR or a desktop view; all simulation and rendering stays on the PC. VR and desktop players target the same places, bodies, physics and health system, with VR frames delivered to the stock Quest Link receiver over USB.
- **Your own space as the entrance.** You start in a personal home with your own avatar. From there, portals lead to worlds, activities and, once the OpenXR runtime exists, to Steam and other VR games. You return to the same home afterwards.
- **Multiplayer.** The same server-side simulation owns shared physics, hits and injuries. Synthetic replication and local UDP loopback work; an integrated live VR/desktop session, secure access and interest management remain to be built.
- **Creators.** The target includes freely sculptable figures and versioned creation/sharing of avatars, objects, places and game rules, with provenance, compatibility and bounded execution. These are planned extensions of the current tools.

### Expanded engine and living-world milestones (2026-12-07)

The long-term direction is a Ready Player One-like shared world: persistent identity, embodied interaction, creative freedom and consequences produced by interacting systems. This is a product direction, not a promise of film-equivalent hardware or unlimited physics. The [full milestone definitions](MILESTONES.md) cover every area below, including dependencies, existing foundations and measurable exit criteria.

| Track | Planned outcome | Acceptance focus |
| --- | --- | --- |
| S1–S7 — Ships and fluids | Connected sea/river/ground/compartment fluids; hull dynamics, powered/sailing/rowing propulsion, walkable decks, cargo/ropes/anchors, electrical and fluid circuits, flooding/fire/damage control, navigation and crew | A loaded voyage with weather, a breach, damage control and return or sinking; persistent/replicated occupants, cargo, machinery and water |
| H1 — Human customization | Detailed body, face, skin, hair, voice, clothing and equipment edits | Anatomy, hit volumes, IK, animation and garment fit remain consistent; usable player/NPC figures |
| C1 — Sculptable mesh figures | Freely sculpt and remesh imported meshes, primitives and assemblies; custom rigs and nonhuman bodies | Edit history, UV/weight/attachment remapping, save/load, assignment and replicated appearance |
| D1 — Destructible buildings | Every structural part responds to material damage and load-bearing integrity, separating and collapsing into physical components | Every-world/editor coverage, redundant support, overload cascade, rubble collision/navigation, persistence/replication and inspected collapse renders |
| CA1 — Combined arms | Infantry, ground/armoured vehicles, aircraft, artillery and later ships in configurable objective-based modes | Mixed-force AI and player roles, logistics, evacuation, destruction, mission outcomes and shared network state |
| OW1 — One large open world | Combine existing worlds and systems into a continuous landscape with roads, waterways and airspace | Coverage, coordinates, streaming, uninterrupted travel/state, durable saves and shared online operation |
| LW1 — Persistent living world | Progression and consequences continue across absence, restart and updates | Reconcile active and absent regions; retain acknowledged changes and history |
| SOC1 — Society and NPC agency | Durable memories, relationships, knowledge, jobs and personal/group goals | Remember, converse, cooperate and replan through real simulated actions |
| EC1 — Connected economy | Finite production, processing, transport, consumption, trade, wages and repair | Trace goods and money; shortages and recovery alter actual availability |
| U1 — Universal interaction and making | Grasp, use, attach, build, disassemble and repair functional parts | Construct and operate mechanisms, vehicles and structures using shared physical contracts |
| ECO1 — Ecosystems and life cycles | Habitats, food webs, reproduction, growth, ageing, seasons and regeneration | Resource-limited multi-season populations and effects of harvesting/disturbance |
| ON1 — Social online world | Identity, friends/groups, spatial voice, shared activities and access permissions | Authenticated shared sessions, ownership, revocation and reconnect |
| CR1 — Creator platform | Author, test, version, package and share figures, objects, places and rules | Dependencies, provenance, compatible updates/rollback and bounded custom execution |
| ST1 — Emergent stories | Tasks and remembered consequences arise from discovery, incidents, shortages and rebuilding | Actual world-state causes, alternative resolutions and durable outcomes |
| OP1 — Scale and operation | Measured capacity, long-running servers, diagnostics, recovery, backups and updates | Declared world/population budgets without state loss or visible quality reductions |
| VR1 — Embodied interaction | Hands, full-body movement, contact, clothing, speech, spatial audio and supported haptics | Shared carry/build/rescue tasks with tracking recovery and measured headset comfort/latency/cadence |

The zone is the place where these tracks first meet. OW1 inventory/coordinate work and LW1/OP1 contracts do not depend on the unfinished PCVR runtime. Connect a bounded NPC–production–transport–trade loop, then grow ecological, social, creator and story integration. Naval combined arms needs S7, building-collapse acceptance needs D1, and headset/public-online claims need their respective evidence.

The integrated proof is a storm damaging a bridge, deliveries stopping, stocks/prices and NPC plans changing, players arranging alternate transport and repairs, and the recovered state surviving server restart and reconnect. [Complete acceptance scenario](MILESTONES.md#integrated-proof-of-the-vision)

### World stages

These are the earlier world-stage outline, retained for context. They have no dates; local OW1 and living-world work can advance before the runtime is complete, while headset and standard-app acceptance retain their runtime dependencies. The detailed gates above define the expanded scope.

| Stage | Outcome | State |
| --- | --- | --- |
| W0 | PC-rendered home in the stock Link receiver and a desktop view of the world | Working experimentally on one headset; desktop offline |
| W1 | Full cutover: one simulation owns people, weapons, wounds, vehicles and course rules | In progress; desktop flag path active, headset path unchanged |
| W2 | VR and desktop clients join one authoritative game session | Replication tested synthetically and on local UDP loopback; integrated live session open |
| W3 | Secure, bounded multiplayer with connection recovery and interest management | Planned |
| W4 | Persistent contiguous regions, chunk streaming and shared construction | Design only |
| W5 | Portal library and versioned place/content packages | Planned; standard app launch needs M5 and M7 |
| W6 | Creator ecosystem with attribution, permissions and content review | Vision |

### Ground rules for the shared world

- **Privacy first.** Share only the minimum pose and action state a room needs. Raw headset diagnostics and device identifiers never leave the PC by default.
- **Safety before public rooms.** Muting, blocking, personal space, comfort options and return-to-home exist before any room opens to the public.
- **Measured scale.** Region size, active entities and player counts come from load tests. Loaded regions use authoritative simulation; absent regions follow declared advancement and reconciliation rules. Optimization preserves existing effects, visibility and visual quality.
- **Offline still works.** The personal home and solo play never depend on an online service.
