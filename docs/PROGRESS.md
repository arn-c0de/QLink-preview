# Progress log

The project started on 2026-09-26. Newest entries are at the top. Offline, synthetic and headset results are distinguished below.

## 2026-12-28 — Character editor, boats, workshop and milestones

Work of 2026-12-24 to 2026-12-28. Offline tests and PC renders; no headset run,
and nothing here is a public build.

- **Character editor.** It changes the player's own body: build, face, hair,
  beard, skin, make-up, camouflage, tattoos, voice and clothes. The build changes
  strength, sprint and endurance.
- **Boats.** A rowing boat and a workboat float by the water they displace, carry
  freight, leak and can sink.
- **Workshop.** Vehicles go on a lift, where parts come off and go on others.
- **[Exclusion Zone](ZONE.md).** 60 km of railway, eleven bus lines, fifteen
  traders, places of discovery and four first stories. A character keeps
  belongings, money and story progress there between sessions.
- **Animals.** Herds and packs eat, drink, rest, smell, track and hunt.
- **Phones and money.** Phones with apps, chats and video calls (calls not played
  live); cash, bank accounts and cash machines.
- **[Milestones](MILESTONES.md).** A table now shows for each gate what is built
  and what is missing.

## 2026-12-24 — Zone, vehicles, weapons and one renderer

Work of 2026-12-14 to 2026-12-24. Offline tests, benches and PC renders; no
headset run, and nothing here is a public build.

- **[Exclusion Zone](ZONE.md).** The 40 × 40 km lowland can be walked offline on
  the desktop. New since the first pictures: 40 km of railway, a 4.8 km metro
  line with trains players can drive, ground that can be dug, and a supermarket.
  Its world updates are still too slow for a full frame rate.
- **[Station NADIR](NADIR.md).** All five levels are built, joined by stairs and
  lifts, with card access and a lockdown.
- **[QLife](QLIFE.md).** The zone's life now also covers police, gangs, families,
  help for the wounded and life outside the fence. Bodies for people outdoors
  near the player are a first, optional step.
- **Vehicles.** An eight-wheeled armoured carrier with crew, turret, ramp and
  battle damage. The helicopter has a two-shaft engine, electrical and hydraulic
  supplies that can fail, and rotor dynamics.
- **Weapons.** Bullets, shot and fragments fly in real air, within 0.4 % of the
  reference in speed and fall to 500 m on the offline bench. New firearms include
  a belt-fed machine gun, a long-range rifle, a break-action shotgun, a revolver
  and underbarrel grenade launchers.
- **Food and drink.** 38 foods can be opened, eaten and drunk and show what is
  left. They have no effect on the body yet.
- **Voices.** Orders are spoken in selectable synthetic voices. Conversations
  are planned, not built.
- **Rendering.** The desktop uses the same Vulkan renderer as the headset path;
  the OpenGL renderer is gone.

## 2026-12-13 — Station NADIR and QLife

Offline renders and headless simulation runs; no live play or headset validation.

- **[Station NADIR](NADIR.md).** A new underground lab map: five levels and 295
  rooms planned as data, with a walkable section on B2 and part of B1, its own
  power supply, switchable and failing lights, card doors and breach alarm.
- **[QLife](QLIFE.md).** One life simulation for every map: routines, knowledge
  of danger and survival. A headless Fast Run records behaviour and checks rules;
  first runs ran 2.38 to 3.25 times faster than real time.
- **[Content packs](PACKS.md).** An early SCP pack with two figures, outfits and
  missions, so far mainly used for QLife.

## 2026-12-10 — Dated gallery refresh

Published 68 refreshed gallery stills and six additional views after review:
hospital treatment and clinical displays, physician and scrubs outfits, the
flowing river and a shoothouse rifle opponent. The README now presents six
selected scenes. Every refreshed still carries its original UTC render time.

The captures use the current production Vulkan/OpenGL GPU paths on an RTX 3080
with installed material and avatar textures. The new testudo sample did not
show a formed shield roof and is withheld; its earlier image file is preserved.
These are offline PC renders, with isolated Asset Lab models and a synthetic
crowd labelled in the gallery. No new headset, performance, multiplayer or
clinical acceptance is claimed.

## 2026-12-10 — Shooter behaviour, equipment condition and rendering checks

Offline simulation, desktop tests and PC GPU reviews; no new headset or live
multiplayer validation. These are development results from the current checkout,
not a public build release.

- **Shoothouse encounters.** Captive holders can release, engage the operator,
  panic or surrender according to the simulated encounter. Free gunmen can
  receive rifles; the ASSAULT setting fills all six rooms' backup posts for
  18 threats. Normal shared-simulation play now enables perception, cover and
  fire-control policies without a separate awareness opt-in.
- **Aiming and posture.** NPCs track visible operators, retain a short last-seen
  cover belief and fire along the drawn weapon's barrel. Players and NPCs share
  firearm posture, including shoulder contact, cheek weld, staggered idle feet
  and run carry. Course gunmen raise and turn weapons over time. Targeted replay
  tests and RTX 3080 stills cover these paths; broader home/range tests still
  have failures, so complete range acceptance remains open.
- **Equipment and inventory.** Clothing, helmets and hearing protection show
  Intact, Damaged or Broken condition with a percentage. Taking equipment off
  and putting it back on preserves damage. Destroyed ear defenders remain worn
  but provide no protection; exposure is evaluated when sound arrives.
  Synthetic tests and rendered inventory fixtures cover these behaviours.
- **Clothing and light computation.** Compact garment posing, reused rigid-gear
  normals and batched open-air lighting have exact-result comparison tests.
  These checks establish preserved output for the tested inputs. Loaded frame
  timings remain uneven; neither smooth ambulance driving nor a general
  rendering speedup is established.

[Simulation and health](SIMULATION.md) · [Feature inventory](FEATURES.md)

## 2026-12-09 — Hospital care, inventory and modular buildings

Offline deterministic tests and PC render reviews, with validation scoped to
the listed systems. These game models have no clinical validation.

- **Breathing and medication.** Operator-held bag-mask ventilation and oxygen
  delivery use owned devices and finite cylinder gas. Naloxone and flumazenil
  use normal inventory and timed treatment, with class-specific reversal and
  possible recurrent depression as antagonists wear off. A separate CO2
  compartment retains the effects of inadequate ventilation even when oxygen
  saturation improves.
- **Clinical displays.** Displays select the patient at their assigned couch,
  distinguish acquired readings from missing signals and plot two simulation
  minutes of monitor trends. Urgent patient findings, technical signal issues
  and assessment tasks have distinct presentation; a pulse oximeter does not
  invent a CO2 measurement.
- **Hospital and inventory.** A searchable free stock counter issues supported
  medical supplies and accepts owned returns. Item information cards show
  categories and item details, including medication effects and combinations.
  Clinical outfits, medication packaging, photographic hospital tiles and room
  lighting received offline model/UI or GPU reviews.
- **Counted ammunition.** Packs, loose stacks and magazines transfer rounds
  through the existing inventory and firearm simulation. Offline replays cover
  hand loading, magazine insertion and retained or dropped ejection.
- **Housewright.** One modular plan system builds the hospital shell, tavern and
  seven market buildings while preserving their geometry. Timber and masonry
  pieces, doors, windows and slabs use existing damage and structural systems.
  A timber store and stone storehouse stand in the market; targeted blast tests
  and GPU renders show breaches. Plasterboard tears between studs; gypsum,
  glass, ceramic and plastics have distinct damage responses. Plastic fires
  include burning drops and airborne hydrogen chloride affecting simulated
  breathing. Interactive construction with a grid and sockets remains a plan;
  every-building collapse, persistence and replication are not established.

[Medical care](SIMULATION.md#medical-care-and-the-hospital) · [Building kit](SIMULATION.md#buildings-and-materials)

## 2026-12-08 — Preview navigation and community documentation

Documentation only; no new engine, headset or multiplayer validation is claimed.

- Shortened the overview with a status table and direct participation links.
- Moved the complete [gallery](GALLERY.md) to its own page, preserving its media and captions.
- Added the [FAQ](FAQ.md), [security policy](../SECURITY.md) and [Code of Conduct](../CODE_OF_CONDUCT.md).
- Added a GitHub Actions workflow for local file, heading anchor and external link checks on pushes and pull requests, with manual runs also available.

## 2026-12-07 — Expanded engine and living-world planning

Documentation update; this entry does not announce completed implementation, new test passes, live multiplayer or headset validation.

- Added complete ship/shared-fluid simulation, human customization, freely sculptable mesh figures, military combined-arms modes and every-building destruction with integrity-driven collapse to the planned system gates.
- Added OW1: combine existing worlds and their systems into one large contiguous landscape, including continuous travel, streaming, persistence and shared authority.
- Added persistent living-world progression, society/NPC agency, connected economy, universal interaction/making, ecosystems/life cycles, social online spaces, creator publishing, emergent stories, reliable measured operation and embodied VR.
- Distinguished existing damage and character-authoring foundations from full acceptance. Building-integrity/cascade code and tests in the development checkout do not establish every-world coverage, inspected rendered collapse or public multiplayer.
- Defined a causal integration proof: storm → bridge failure → supply disruption → changed prices/NPC plans → player transport/repair → durable recovery after restart. [Full milestones and acceptance](MILESTONES.md)

## 2026-12-06 — Medical simulation and bedside cases

- The health simulation now connects wound care, fractures, surgery, circulation, breathing and medication effects on the same patient.
- The desktop Hospital adds selectable cases, hands-on IV and monitor interaction, and a debrief with the outcome, care timeline and mistakes flagged by the scenario.
- Offline scripted cases compare untreated progression with care and common mistakes. [Medical simulation and bedside cases](SIMULATION.md#medical-care-and-the-hospital)

## 2026-12-05 — Voxel earth, indoor fires and air, building light, calendar sky and battle morale

All items below are offline PC results. None has been checked in the headset yet.

- **Voxel earth and digging tools.** Added a true 3D voxel earth (0.125 m voxels in 2 m chunks) under the terrain with layered soil horizons (sod, topsoil, subsoil, clay, gravel, weathered rock) and surface covers (setts paving on the market square, packed gravel on cart roads). Soil physics covers deferred settling with sleeping regions, slumping, thrown clods that fly and merge into the ground, rain infiltration, drainage and drying, traffic packing, rigid ground cutouts and walkable tunnel floors. Market farm beds are dug over in the simulation, and desktop digging uses drawn and swung spade, shovel, pickaxe and hoe models (discoverable in the Asset Viewer) with procedural digging sounds. Tools are not yet inventory items and there is no VR digging path yet.
- **Wood fires, indoor air grids, smoke, O₂/CO and flue dampers.** Market hearths and the watch camp fire now simulate every log as an individual rigid body that dries, ignites, chars inwards, shortens and crumbles into the ember bed as its collider shrinks, refuellable from woodpiles. Every building has a buoyant air grid carrying heat, soot, oxygen and carbon monoxide; fires in stale air burn lower, people breathe the air at mouth height (hypoxia and COHb), and smoke obscures NPC sight. Hinged doors, parchment window casements, shop shutters and fireplace flue dampers act as moving or porous walls in the air grid; walking people, swinging leaves, vehicles and held objects stir indoor and outdoor air; smoke spilling out continues outdoors as buoyant plumes, and residents open casements and tend flue dampers to air smoky rooms.
- **Building daylight, eye adaptation and sunbeams.** Static market buildings are voxelised into a light-probe enclosure with two-bounce room light, shadowed hearth fire light and an incremental moving-leaf layer so shutting a door, casement or shutter actually darkens a room. Added eye adaptation and per-pixel sunbeams traced through sunlit window and door openings across the Vulkan, OpenGL and CPU renderers.
- **Market architecture, tavern, thatched roofs and valley meadow.** Rebuilt the market buildings with joined timber-frame joinery, photographic CC0 textures and structural building damage models. Replaced the inn with a complete two-storey tavern (flagstone taproom, hearth with cauldron, counter, casks, tables, L-turn oak stair, upstairs guest chamber) and furnished walkable interiors across the two-storey houses. Added real built thatched roofs in water reed and long straw with 3D instanced stems, rain soaking, arrow lodging and roof fire spread; hinged doors, casements and level-hinged shop shutters with sliding solid stays and procedural door/window/shutter/damper sounds; an orchard delivery with merchant balance scales and a fruit packing bench with portable punnets and loose damsons. Blended the market valley terrain with a full meadow sward, hedgerows, wheel-rutted cart roads, cobblestone square paving and 3,811 hillside trees.
- **Roof runoff, mirrored storm puddles, seasons and calendar sky.** Rain collects on roofs and awnings, runs off tiled eaves in drip lines and feeds ground fluid puddles; both the desktop OpenGL viewport and the Vulkan renderer now draw mirrored storm puddles with capillary rain rings, while arena ground blood washes away in rain. Added seasons and an astronomical calendar sky (`SkyClock`) driving real sun and moon paths over Central Europe (50° N, 10° E), moon phases, sidereal stars, Milky Way and real-date solar/lunar eclipses on both GPU renderers (the CPU reference renderer keeps the earlier sky). Added an opt-in Vulkan compute fluid flow path (off by default).
- **Battle morale, contact formations and NPC polish.** Implemented battle morale: flank and rear fear, commander presence and falls, fear contagion, breathers in group fights, group wavering, rout, rally, pursuit and yielding when caught. On the offline war bench (51 fights), battles now decide mostly by rout (39 of 51 decided, winner keeping 65 % and loser 18 %, versus fights to the last man before), and 62 % of duels end by yielding. Contact formations were reworked so the testudo holds its flat-roofed block and flank shields in contact, crescents send rear arcs in and standing formations press out of standoffs. Fixed NPC armour, clothing and helmet-hair layering and completed an NPC gait audit (upright walk, whole-foot locking, terrain-following residents).
- **Performance and benches.** Added static building shadow caching, cached building light for unchanged puddle runs, 32-byte fluid cells, spatial collider indexing for batched leaf probes (all market shutters swinging at once dropped from 187.8 to 8.5 ms per sim tick), Vulkan foliage vertex reuse and frustum culling, and `market-rain` / `market-smoke` live-play bench scenarios.
- **Gallery.** Added six offline PC renders showing the market tavern at night, room smoke with a shut flue damper, timber-frame street houses with propped shutters, storm puddles with a thatched reed roof, a dug pit in the voxel earth and the thatched farmstead in the blended meadow valley. [View the gallery](GALLERY.md)

## 2026-11-28 — Market valley, formations and hilt shove

All items below are offline PC results. None has been checked in the headset yet.

- **Market valley and river.** The Medieval Market now lies in a valley about 700 m across on a 2 by 2 km terrain, ringed by mountains with spruce forest, bare rock and snow. A river runs down the east of the valley and the east road crosses it on a timber trestle bridge built from a modular kit. There is no swimming or water physics yet.
- **Stalls and residents.** Stallkeepers serve customers in arrival order, greet them and offer a ware. Residents on their way to work shop once a day and carry the item off in their bag. Residents gesture at meals, work and conversation, keep watch and sleep on their own pallets.
- **Battles in the market.** Battle on the south road uses the arena fight panel at the south muster field with up to 200 NPCs a side; the player joins the southern army. A new Spawn fight window sets up groups, templates, tactics and formations in the arena and the market. A memory of recent opponents lowered the battle's simulation tick from 75.1 to 67.1 ms.
- **Formations.** NPC groups can take the testudo, a spear wall, open order or a wedge besides the shield wall. Leaders choose from their group's weapons, or each side's drill is set for the round. Against archers the formations cost more than they save on the war bench, so leaders take none against bows.
- **Hilt shove.** A sword fighter can drive the hilt into an opponent standing too close, pushing them back about half a metre and off balance for 0.6 s without a wound. Desktop players use R; NPC swordsmen without a shield do it on their own.
- **Gallery.** New renders show the valley with the river and the bridge, a testudo walking in and a spear wall. [View the gallery](GALLERY.md)

## 2026-11-28 — PC render gallery

The gallery now includes Market Crossroads with its residents: the square on market day, a merchant greeting a customer, the afternoon shift at the produce stall and the east watch fighting an intruder. New arena views show six of the 17 authored wars as the lines meet, among them two shield walls, pikes against shields, push of pike and an archery battle. The Biomes trail views show the updated foliage lighting and ground textures. The aircraft views show the helicopter’s four-blade rotor, the fighter’s revised wing panels and the Cessna’s blue livery. [View the gallery](GALLERY.md)

## 2026-11-23 — Arena, Biomes and No Man's Land

- **Arena.** NPCs can duel and fight in teams. The PC simulation handles sword and shield contact, armour, unarmed strikes and archery, including individual arrows in the quiver.
- **Biomes.** Ten starting points cover the meadow, woods, heath, river and lake. The world adds a worn trail, forest-floor materials, distance haze, and rain with puddles and drop rings.
- **No Man's Land.** Two NPC infantry teams fight across trench networks and capture points. Mortar impacts throw dirt and leave craters in the simulated terrain. Optional harassing fire produces impacts during exploration.
- **PC gallery.** New renders show a longsword duel between NPCs, four views of Biomes, and three stages of the same mortar impact. [View the gallery](GALLERY.md)

## 2026-11-15: Aircraft damage, crew gear, NPC tactics and benches

All items below are offline PC and desktop results. None has been checked in the headset yet.

- **Aircraft structure and damage.** The fighter, the Cessna-class plane, the helicopter and the hatchback now have an internal structure with systems. Hits pass through it layer by layer and leave entry and exit holes, dents and streaks. Flight and crash loads, overload, fatigue, internal fires and explosions can break parts away, with fragments and jagged edges. Fixed benches measure overload, crash break-up and explosions.
- **Flight models measured from the 3D models.** Each aircraft's lift, drag and roll now come from its drawn shape, checked in the wind tunnel and on the flight bench. Every bench run is inside its expected ranges.
- **Fighter and cockpits.** Smoother fighter model with gear bays, smaller canards, armament stations and loadouts, an HSD navigation page, a clickable oxygen connector and outer-wing airbrakes. The helicopter got clickable engine switches, a height-holding hover mode and position hold. Pilots' hands now rest on the stick, throttle, cyclic and collective.
- **Crew gear and physiology.** Flight suit, helmet with a hinged visor and an oxygen mask; a modular helicopter helmet with night-vision goggles, face shield and battery. Altitude hypoxia and g-force blackout build up with tunnel vision and grey-out.
- **Rockets and ballistics.** 6-DOF unguided rockets for the helicopter, ground vehicles and jet pods, a ballistics simulator for bullets, shells and bombs, and mounted rotary guns. Each has its own scenario bench.
- **NPC awareness and tactics (opt-in).** NPCs can see, hear, raise their alert level, lose morale and pick cover. Squad commands, scripted civilians and a learned squad leader trained by reinforcement learning were added and judged on a tactics bench.
- **World and weather.** A moonlit night with airfield ground lights, a longer view distance from aircraft, time of day in the weather panel, and rain on the simulated ground that follows the visible weather. Placed cars, aircraft, people and weapons now work in any world through the one shared simulation.
- **Players and weapons.** Re-modelled pistol and carbine, shouldered carbine with a cheek weld and prone hold, worn garments that can be taken off and put on, smoother walking, and stamina that recovers while seated and drains while swimming fast.
- **Preview gallery.** Vehicles, outfits and worlds re-rendered on the GPU with the real world, fabric and avatar textures.
- **Performance.** A live-play bench drives the whole desktop console with a bot. Weapons and the player's own body are drawn as GPU instances, and shadows are computed on a worker thread.

## 2026-10-19: Aircraft, weather and sound

- First aircraft simulation: a Cessna-class plane, a delta-canard twin-jet fighter and a utility helicopter fly in an airfield world with a clickable cockpit, instrument displays, gear, brakes and crash consequences. Offline and desktop only; no headset check yet.
- A virtual wind tunnel and fixed flight and crash scenario benches measure every aircraft in every weather and flight phase, so handling changes are compared against a baseline.
- Dynamic weather from clear sky to thunderstorm, with rain on glazing, wing vapour and first rain, wind and thunder sounds. Sound design is the next open area.
- Aircraft sun shadows follow the model's shape.

## 2026-10-11: Shoothouse run and weather video

- A cut shoothouse run shows reworked movement, NPCs, a fear system and stamina. Weather with sound and the FLUID wave system were shown in short videos.

## 2026-10-09: Shared simulation cutover and multiplayer groundwork

- Added a fixed-tick entity simulation with rigid-body physics and shared player, NPC and item state. Damage, health, firearms, animation, vehicles and training-course rules are moving from the older home code into it.
- The desktop console enables the simulation bridge by default. The native Quest Link session still leaves it disabled; the full cutover and headset review are open.
- Server-authoritative game replication for VR and desktop inputs passes synthetic packet-loss tests and local UDP loopback. There is no validated live multiplayer session or public-network security yet.
- Car collision, seat and door data, held weapons and wound rendering gained offline simulation-side slices. A persistent contiguous world remains a plan.

## 2026-10-04: Animation, clothing and materials

- Animation system: clips, Animation Lab and a VR movement recording path.
- Clothing and equipment system with wet and damage appearance.
- Four-room training course, pistol accessories (flashlight, red dot).
- Material panels: shoot-through walls, ricochets, bullet fragments and debug traces.

## 2026-10-03: Range, damage and health

- Added a shooting range, a data-driven firearm simulation and vehicle crash deformation.
- Sound Lab: procedural engine and pistol sounds, catalogued and reviewable.
- Player health with wounds, injury rendering and GPU-skinned bodies.
- Sun shadows from all world props and vehicles.

## 2026-10-02: Race circuit

- Added a drivable race car with rigid-body dynamics and hand-tracked controls, plus desktop driving.

## 2026-09-29: Engine core and GPU path

- Added an engine frame loop. Built-in worlds, terrain and materials became editable data.
- Islands are generated from a seed and a few settings.
- Opt-in Vulkan renderer and in-process HEVC encoder for the headset frame.
- Added an underwater world with swimming, and arm-driven VR locomotion.

## 2026-09-28: Island and engine structure

- Added avatar body contact, head-turn IK and desktop player physics.
- Palms, grass and plants react to touch.
- Added weather: rain, cloud layers and cloud shadows (also GPU-drawn in the desktop editor).
- Split the code into a layered crate workspace with an automated layer check.

## 2026-09-27: The PC world and the desktop

- Added a PC render view, a mirror and a world editor that share one live world with the headset.
- Desktop players can join the live world with IK-animated bodies.
- Added character authoring: any source mesh can become a character.
- Added a textured world asset pipeline, and improved avatar detail and VR frame pacing.

## 2026-09-26: First image in the headset

- Built the independent stereo pipeline and cable PCVR groundwork.
- Native USB Link: the host completed the session handshake and started the stock Link runtime. HEVC video from the PC appeared in the stock receiver.
- Head, controller and optical-hand tracking reach the PC home.
- Added session recovery groundwork and diagnostics bundles.
