# QLink — Sandbox & Simulation Engine + Linux PCVR for Quest 3 (project preview)
<br>

## Videos

| Race Track Test & Soft-Body Damage | Bullet Penetration & Dynamic Surface | Early Build: Shoothouse Run |
| :---: | :---: | :---: |
| [![Race Track](https://img.youtube.com/vi/eQ5rVYOXnUo/mqdefault.jpg)](https://www.youtube.com/watch?v=eQ5rVYOXnUo) | [![Bullet Penetration](https://img.youtube.com/vi/fvKUhI66D1c/mqdefault.jpg)](https://www.youtube.com/watch?v=fvKUhI66D1c) | [![Shoothouse](https://img.youtube.com/vi/1Sw6SI0MJxI/mqdefault.jpg)](https://www.youtube.com/watch?v=1Sw6SI0MJxI) |

**qlink** is an independent project building a **sandbox engine** for desktop PC and VR, alongside a wired Linux PCVR implementation for the Meta Quest 3. Today, individual modules — characters, medical simulation, combat, NPC everyday life and tactics, vehicles, aircraft, voxel earth, weather, indoor air and fire, modular architecture and material damage — are developed and tested step by step. The long-term goal is for all of these modules to converge into **one unified construct**: a single simulation for everything together, set in an **online-playable open world** (see the [roadmap and vision](docs/ROADMAP.md#vision-a-sandbox-engine-and-online-open-world)).

- **One sandbox engine, built modularly.** Systems are developed across focused scenes today so they can later work together inside one shared simulation and one persistent, contiguous open world playable online (planned; built-in worlds are currently separate offline scenes).
- **No Quest Link PC app.** For VR, qlink runs on Linux without Meta's Quest Link (Oculus) PC software. The PC renders the world, avatar/IK and final frames and streams them over USB directly to the stock Quest Link receiver — nothing is installed on the headset, and no custom Quest app is involved.
- **The PC world is the Link home.** The headset shows a PC-rendered world in place of the usual Link home, and the desktop can play the same world in 2D. A shared simulation is being integrated; the headset path has not switched to it yet.
- **Goal: replace the Link app completely.** A future OpenXR runtime is meant to let Steam and other VR games start through qlink, and return to the home afterwards (see the [roadmap](docs/ROADMAP.md)). This is planned, not available yet.

This repository is a **public preview**. It shows progress through renders, videos and short write-ups. The source code, internal research notes and protocol documentation are not published here.

> Status: experimental research, not a product. It has been tested on one Quest 3 with one PC (RTX 3080, Linux). Not affiliated with or endorsed by Meta.

> [!IMPORTANT]
> **Very early development version.** qlink is under active development. Work is focused on making the full path run reliably and on improving it step by step. Many parts are incomplete, and things change quickly.
>
> **Renders are updated regularly**, so this repository shows how the project progresses over time. See the [progress log](docs/PROGRESS.md).
>
> **Test versions and contributors:** there are no public builds yet. Later, test versions and collaboration will be offered **by invitation**. If you are interested, open a [tester interest](../../issues/new?template=tester-interest.yml) or [offer to help](../../issues/new?template=offer-help.yml) issue. **3D artists and sound designers** can already join: pick your asset areas and [request access](https://arn-c0de.de/qlink/#contribute). Contributors are credited in the [Hall of Fame](HALL_OF_FAME.md).
>
> **Ideas and feedback are welcome** through [issues](../../issues/new/choose) and [Discussions](../../discussions). See [CONTRIBUTING.md](CONTRIBUTING.md).

![Birches shading a trail in the Biomes world](media/images/biomes-birch-grove.jpg)

## Expanded world vision

The planned destination is a persistent living world for desktop and VR: existing scenes joined into one large landscape, complete ship/fluid simulation, fully customizable humans, freely sculptable mesh figures, military combined-arms modes and buildings that break into components and collapse through structural integrity. Society with NPC memory, finite supply-chain economies, functional construction/repair, ecosystems, social spaces and creator publishing connect these systems into lasting consequences.

These are planned milestones, not completed features or dated release promises. Acceptance includes durable state, measured scale and reliable operation, plus separately validated embodied VR and public multiplayer. See the [complete milestone scope and acceptance](docs/MILESTONES.md) and the [roadmap](docs/ROADMAP.md#expanded-engine-and-living-world-milestones-2026-12-07).

## Highlights

- **Native USB streaming to the stock Link receiver.** On one Quest 3, the Linux host completed the session handshake and started the stock Link runtime. It streamed a PC-rendered world as 4128 × 2208 side-by-side HEVC at 72 Hz while receiving head, controller and optical-hand tracking. One bounded run displayed frames for 120 s.
- **The PC does all the rendering.** Vulkan is the current default and draws at full headset resolution with in-process HEVC encoding; its current headset appearance and cadence still need a live repeat. A multithreaded CPU renderer remains available as fallback.
- **Own engine and worlds.** Built-in worlds include an airfield, an island with shallow-water surf, an underwater reef, weather and grass and palms you can touch. There is also a race circuit with a drivable car and a shooting range with a two-storey, six-room training house.
- **Full-body avatars.** Anatomical characters with 49 joints, all ten fingers animated, faces with expressions, clothing layers, and IK driven by head and hand tracking.
- **Patient care and medical simulation.** Injuries affect bleeding, circulation, breathing and consciousness. In the desktop Hospital, players can examine a casualty, apply dressings and splints, give IV fluids or medication, and use surgical instruments. The monitor reads the simulated patient through attachable sensors, and each case ends with an outcome and a care timeline. [Medical simulation and bedside cases](docs/SIMULATION.md#medical-care-and-the-hospital)
- **Aircraft and weather.** Three test aircraft (a Cessna-class light plane, a delta-canard twin-jet fighter and a utility helicopter) fly in an airfield world with dynamic weather: wind, gusts, rain on the glass, wing vapour and a clear-sky-to-thunderstorm cycle with rain, wind and thunder sound. Aircraft use original, unbranded models and invented, plausibly scaled numbers. Offline PC and desktop only.
- **Aircraft damage and crew.** Aircraft and a car have an internal structure: hits, overload, fires, explosions and crashes break it apart part by part. Pilots wear flight gear with oxygen and night vision, and can black out from altitude or g-force. Offline only.
- **NPC tactics.** Opt-in NPC sight, hearing, alert levels, morale and cover, squad commands and a squad leader trained by reinforcement learning. Offline only.
- **Three new PC worlds.** Arena stages melee and archery bouts, Biomes connects meadows and woodland with trails, and No Man's Land runs a trench battle with NPC squads and simulated mortar impacts.
- **Market town, fires, indoor air and arena wars.** Market Crossroads is lived in by named residents who trade, eat, rest and patrol, with a furnished two-storey tavern, walkable house interiors, joined timber-frame buildings, thatched roofs, hinged doors, window casements and shop shutters. Hearths burn individual logs in building air grids that carry smoke, O₂ and CO, stirred by people, swinging leaves and vehicles, while window and door leaves drive indoor daylight, eye adaptation and per-pixel sunbeams. It lies in a blended mountain valley with a river, timber bridge, mirrored storm puddles from roof runoff and a south road hosting battles of up to 200 NPCs a side. Arena wars (17 authored battles up to 50 against 50) add contact-holding formations and battle morale with flank fear, commander presence, rout, rally and yielding. Offline PC only.
- **Voxel earth and astronomical sky.** A true 3D voxel earth models soil horizons (sod, topsoil, subsoil, clay, gravel, rock) under paved setts and gravel roads, with dug-over farm beds, settling, thrown clods, infiltration and drainage, traffic compaction, tunnel floors, and desktop digging tools (spade, shovel, pickaxe, hoe) with procedural sounds. A calendar sky drives the real sun, moon phases, sidereal stars, Milky Way, seasons and eclipses over Central Europe on both GPU renderers. Offline PC only.
- **Physical simulation.** Firearm mechanics, material damage (bullet holes, shoot-through walls, breaking timber, ricochets and fragments), vehicle dynamics and crash deformation, shallow-water surf, foliage contact and ragdolls.
- **Tooling.** A desktop console and world editor, a character studio, plus Animation Lab, Sound Lab, Crash Lab and a scripted clip maker.

## Simulation and multiplayer progress

The project now has a fixed-tick Rust simulation with an entity component system, rigid-body physics and shared rules for players, NPCs, items, weapons, injuries and vehicles. The desktop console enables the new simulation path by default. Its shooting-range integration is still being completed: some course and player state remains in the older home code. The native headset session still uses that older path. [Simulation details](docs/SIMULATION.md) and the [architecture](docs/ARCHITECTURE.md) show the current split.

A server-authoritative game network can replicate VR and desktop player inputs and simulation state. It has passed synthetic packet-loss tests and local UDP loopback tests. There has been no validated live multiplayer session between PCs or with a headset. Secure connections, interest management and a persistent shared world are future work. The game network is separate from the Quest Link USB connection.

## Already in the PC game

These features run in the PC build or have passed offline PC tests and render reviews. Their appearance and controls in the current headset build still need separate validation.

- **Places to explore:** a generated island with beach, surf, underwater reef, swimming, rain, clouds, grass and touch-reactive plants; a race circuit; and a shooting range with targets, a shooting house and a two-storey, six-room training house.
- **Training-house encounters:** shuffled hostage and armed-suspect scenarios, backup gunmen, cover-aware return fire, wound reactions, dropped weapons, room progression and a saved score. The house has stairs, furnished rooms and a fire-escape route.
- **Weapons and interaction.** A P9 pistol and M4-style carbine with magazines and fire controls, loose cartridges, pickup and inventory, a P9 flashlight and red-dot sight, muzzle light, recoil and shot view shake.
- **Physical consequences:** material-dependent bullet marks, shoot-through plywood, falling timber, ricochets and fragments; organ injuries, bleeding, fractures and visible wounds; car crashes that bend panels and damage tyres; sliding tyre marks.
- **Players and presentation:** full-body IK, animated fingers, facial expressions, clothing with protection and wet or damaged appearance, held-weapon animation, sun shadows and PC-side footsteps and weapon/vehicle sounds.
- **PC tools:** the desktop console and world editor, a categorized Asset Viewer, Character Studio, Animation Lab, Weapon Lab, Sound Lab, Cloth Lab, Crash Lab and scripted scene export.

The [feature inventory](docs/FEATURES.md) separates offline, live and planned status for each area.

## Gallery

The gallery shows offline PC renders updated through December 5. The four dry Biomes landscapes and the market storm-puddle view come from the desktop OpenGL viewport. The rainy trail, Market Crossroads, the tavern, room smoke, voxel earth, the arena battles and the other game scenes use Vulkan on an RTX 3080. The Asset Lab renders below show each vehicle in isolation.

### Market Crossroads

A timber-framed market town at a crossroads, lived in by named residents with their own work, meals, rest and rounds. Missions set the day: an everyday market, a harvest delivery, an evening at the forest lodge, or an armed stranger reaching the east watch, the farm road or the timber road. All views come from the shared simulation running the mission.

| Market square | East watch |
| --- | --- |
| ![Timber-framed stalls around the tree in the market square](media/images/market-stalls.jpg) | ![A guard and an intruder outside the eastern hall](media/images/watch-fight.jpg) |
| **Market day from above** | **Residents** |
| ![The square with its stalls and residents crossing it, the road north behind](media/images/market-square.jpg) | ![Town watch, merchant, woodcutter and farmhand standing on the cart road](media/images/market-residents.jpg) |
| **The merchant greets a customer** | **Afternoon shift at the produce stall** |
| ![The merchant raises a hand behind bread and jugs](media/images/market-merchant-greeting.jpg) | ![The farmhand serves fruit and jugs after walking over from the barn](media/images/market-afternoon-produce.jpg) |

When a visitor steps up, the merchant greets them and shows his goods, then returns to waiting once they leave. In the afternoon the farmhand walks from the barn to the produce stall and takes over the counter. Customers at a counter are now served in arrival order, and residents on their way to work stop once a day to buy something and put it in their bag.

The town now lies in a valley about 700 m across, ringed by forested mountains with rock and snow on the peaks. A river comes down from a gorge in the north-east and passes the east watch, where the east road crosses it on a timber trestle bridge built from a modular kit (bay, trestle and abutment pieces). On the south road a muster field hosts battles of up to 200 NPCs a side, set up with the arena's fight panel.

| Valley and river from above | Timber bridge on the east road |
| --- | --- |
| ![The river runs past the crossroads town and under the timber bridge, mountains behind](media/images/market-valley-river.jpg) | ![The east cart road leads onto the timber trestle bridge over the river](media/images/market-timber-bridge.jpg) |

The market buildings were rebuilt with joined timber frames, photographic textures, a complete two-storey tavern, furnished walkable upper storeys, water-reed and long-straw thatched roofs (with 3D instanced stems and roof fire spread), hinged doors, parchment window casements and shop shutters on solid stays. Hearths burn individual shrinking logs inside per-building buoyant air grids that simulate smoke, oxygen, carbon monoxide and fireplace flue dampers; shutting a window or door changes both the airflow and the indoor daylight, alongside eye adaptation and per-pixel sunbeams. Roof runoff feeds mirrored storm puddles across the cobblestone square, an orchard delivery adds merchant balance scales and a fruit packing bench, and a 3D voxel earth lets the farm beds and meadow be genuinely dug with layered horizons, settling spoil, clods, drainage and digging tools.

| Market tavern taproom at night | Hearth smoke with flue damper shut |
| --- | --- |
| ![Two-storey tavern taproom lit by its hearth fire and candle, with flagstones, casks, stew and a resident](media/images/market-tavern-night.jpg) | ![Simulated wood smoke filling a house room when the fireplace flue damper is shut](media/images/market-room-smoke.jpg) |
| **Timber-frame houses and propped shutters** | **Storm puddles and thatched reed roof** |
| ![Joined timber-frame street houses on cobblestones with propped shop shutters and glowing hearths inside](media/images/market-shutters-hearth.jpg) | ![Rain streaks, mirrored puddles with drop rings and a thatched reed house on the market square](media/images/market-storm-puddles.jpg) |
| **Dug pit and spoil heap in voxel earth** | **Thatched farmstead and dug-over beds** |
| ![A dug pit with exposed soil and heaped spoil beside tilled farm beds and meadow wildflowers](media/images/market-voxel-earth-pit.jpg) | ![Outlying thatched farmstead and barn beside dug-over voxel-earth beds, meadow and snowy mountains](media/images/market-valley-meadow.jpg) |

### Arena

Two NPCs fight a longsword bout driven by the shared simulation. The side camera shows the fighters closing distance and raising their swords.

| Closing distance | High guard |
| --- | --- |
| ![Two NPCs facing each other with longswords in the sand arena](media/images/arena-npc-approach.jpg) | ![The fighter in blue raises a longsword above his head](media/images/arena-npc-overhead-guard.jpg) |

The arena also stages whole battles: 17 authored wars, most 50 against 50, in four groups (mixed wars, one weapon a side, matchups, and armour or skill). Every fighter is a simulated NPC with its own weapon, armour and morale; the player joins South's front rank in a red tunic. The views below were taken 6 to 10 s after the start, as the lines meet.

| Shield wall (30 vs 30, mail) | Great shield wall (50 vs 50) |
| --- | --- |
| ![Two shield walls meet, longswords in the second line and archers on the flanks](media/images/arena-war-shield-wall.jpg) | ![A hundred shield bearers in mail locked across the sand](media/images/arena-war-great-shield-wall.jpg) |
| **Pikes against shields (38 vs 50)** | **Push of pike (40 vs 40)** |
| ![A red pike block levels its shafts into a bigger blue shield wall](media/images/arena-war-pikes-against-shields.jpg) | ![Two pike walls in gambesons push into each other](media/images/arena-war-push-of-pike.jpg) |
| **Archery battle (50 vs 50)** | **Pitched battle (50 vs 50)** |
| ![Longbowmen in two lines loosing across the arena](media/images/arena-war-archery-battle.jpg) | ![Shields, longswords and archers of both sides mixed in the centre](media/images/arena-war-pitched-battle.jpg) |

NPC groups can now march in formation: besides the shield wall there are the testudo with a roof of shields against arrows, a two-rank spear wall, open order and the wedge. Leaders pick one from their group's weapons, or each side's drill is set for the round. Formations now hold together in contact (the testudo keeps its flat shield roof and flank shields on contact, crescents send rear arcs in, and standing walls press out of standoffs). A new battle morale system models flank and rear fear, commander presence and falls, contagion, breathers in group fights, rout, rally, pursuit and yielding when caught, so offline war-bench battles now decide mostly by rout rather than to the last man.

| Testudo walking in | Spear wall |
| --- | --- |
| ![A red testudo walks in with its shields roofed while blue archers wait](media/images/arena-formation-testudo.jpg) | ![Two staggered ranks in gambesons level their spears](media/images/arena-formation-spear-wall.jpg) |

### Biomes

Trails link open meadow, broadleaf and conifer woods, heath, a river and a marsh lake. The map offers ten named starting points.

| Lake and forest overview | Meadow trail |
| --- | --- |
| ![Aerial view across the Biomes lake and forests](media/images/biomes-overview.jpg) | ![Dirt trail through a flowering meadow](media/images/biomes-meadow-trail.jpg) |
| **Woodland edge** | **Birch grove** |
| ![Trail entering dense woodland](media/images/biomes-woodland-trail.jpg) | ![Path beside a grove of white-barked birches](media/images/biomes-birch-grove.jpg) |

After one scripted walk, footprints press into the rain-soaked woodland trail. The two Vulkan views show the same trail from standing height and up close.

| Woodland trail in the rain | Footprints in the mud |
| --- | --- |
| ![Rain falling on a muddy woodland trail with puddles and footprints](media/images/biomes-woodland-rain.jpg) | ![Close view of a line of footprints pressed into the wet trail](media/images/biomes-mud-footprints.jpg) |

### No Man's Land

One simulated mortar impact seen from 35 m away. The flash gives way to thrown earth and a lingering dust column.

| Flash at 0.10 s | Thrown earth at 0.63 s | Dust at 2.53 s |
| --- | --- | --- |
| ![Mortar impact flash across No Man's Land](media/images/no-mans-land-mortar-flash.jpg) | ![Earth thrown up from the same impact](media/images/no-mans-land-mortar-earth.jpg) | ![Dust column over the impact site](media/images/no-mans-land-mortar-dust.jpg) |

### Vehicles

| | |
| --- | --- |
| ![Fighter cockpit](media/images/vehicle-fighter-cockpit.jpg) | ![Fighter from the front](media/images/vehicle-fighter-seat.jpg) |
| Delta-canard fighter: pilot in flight suit, helmet and oxygen mask, hands on stick and throttle | Fighter cockpit with the canopy open |
| ![Helicopter cockpit](media/images/vehicle-heli-cockpit.jpg) | ![Helicopter with pilot](media/images/vehicle-heli-pilot.jpg) |
| Helicopter pilot with modular helmet, night-vision goggles and mask on cyclic and collective | Utility helicopter with its pilot at the airfield |
| ![Fighter on the apron](media/images/vehicle-fighter-apron.jpg) | ![Helicopter stores](media/images/vehicle-heli-stores.jpg) |
| Fighter on the apron with its pilot | Helicopter stores carrier: seven-tube rocket pod with a six-barrel gun below it |
| ![Cessna cabin](media/images/vehicle-cessna-cabin.jpg) | ![Cessna panel](media/images/vehicle-cessna-panel.jpg) |
| Cessna-class plane: seated pilot at the panel | Powered glass cockpit in the Asset Lab, with the primary flight display above three standby instruments |
| ![Car on the circuit](media/images/vehicle-car-track.jpg) | ![Airfield overview](media/images/airfield-overview.jpg) |
| Drivable hatchback at the circuit's finish line | Airfield with runway, apron and hangars |

| Fighter | Cessna-class plane | Helicopter | Hatchback |
| :---: | :---: | :---: | :---: |
| ![Fighter model](media/images/vehicle-fighter-model.jpg) | ![Cessna model](media/images/vehicle-cessna-model.jpg) | ![Helicopter model](media/images/vehicle-helicopter-model.jpg) | ![Hatchback model](media/images/vehicle-hatchback-model.jpg) |

The bottom row shows the vehicle models in the Asset Lab. All vehicles are original, unbranded models.

### Ambulance

The drivable ambulance in the Hospital scene has a walk-in patient compartment. Its shelves hold the same usable supplies as the treatment room, and the portable monitor connects to a patient on the docked stretcher.

| Front | Rear |
| --- | --- |
| ![Ambulance front and cab roof](media/images/ambulance-front.jpg) | ![Ambulance rear doors and step](media/images/ambulance-rear.jpg) |

| Patient compartment | Medical supplies |
| --- | --- |
| ![Stretcher and attendant bench inside the ambulance](media/images/ambulance-compartment.jpg) | ![Medical stock and portable monitor on the ambulance worktop](media/images/ambulance-supplies.jpg) |

### Outfits

| Operator | Civilian | Jet pilot | Helicopter pilot |
| :---: | :---: | :---: | :---: |
| ![Operator](media/images/outfit-operator.jpg) | ![Civilian](media/images/outfit-civilian.jpg) | ![Jet pilot](media/images/outfit-jet-pilot.jpg) | ![Helicopter pilot](media/images/outfit-heli-pilot.jpg) |
| Camouflage uniform, plate carrier, combat helmet | Dark shirt and jeans | Flight suit, helmet and oxygen mask | Modular helmet with night-vision goggles and oxygen mask |

| | |
| --- | --- |
| ![Jet pilot helmet](media/images/outfit-jet-pilot-head.jpg) | ![Helicopter pilot helmet](media/images/outfit-heli-pilot-head.jpg) |
| Jet helmet with visor and oxygen mask | Helicopter helmet with night-vision goggles |

All four outfits are shown on the same GPU-skinned avatar at the shooting range.

### Island world

| | |
| --- | --- |
| ![Island overview](media/images/island-overview.jpg) | ![Palms and grass](media/images/island-palms.jpg) |
| Island with sea and surf from above | Palms, plants and grass that react to touch |
| ![Beach](media/images/island-beach.jpg) | ![Grass and beach](media/images/island-shore-grass.jpg) |
| Beach, palm shade and shoreline | Grass slope down to the beach |

**Ocean video:** [surf and water motion over 4 s](media/videos/island-ocean.mp4) · [beach view](media/videos/island-beach.mp4)

### Shooting range and race circuit

| | |
| --- | --- |
| ![Range lane](media/images/range-lane.jpg) | ![Range counter](media/images/range-counter.jpg) |
| Range lanes with distance boards and targets | Shooting counter with pistol and magazines |
| ![Shoothouse](media/images/range-shoothouse.jpg) | ![Range overview](media/images/range-overview.jpg) |
| Shoothouse and two-storey training house | The whole range from above |
| ![Race start line](media/images/race-start-line.jpg) | ![Race hillcrest](media/images/race-hillcrest.jpg) |
| Race circuit start line | Circuit hillcrest |

### Characters

| | |
| --- | --- |
| ![Face](media/images/character-face.jpg) | ![GPU-skinned crowd](media/images/gpu-skinned-crowd.jpg) |
| Anatomical face with eyes, teeth and expression rig | A grid of 128 GPU-skinned avatars |

### Animation

| Clip | Video |
| --- | --- |
| Pistol reload: magazine change and slide rack | [pistol-reload.mp4](media/videos/pistol-reload.mp4) |
| Pistol draw and aim, full body | [pistol-draw-aim.mp4](media/videos/pistol-draw-aim.mp4) |
| Walk cycle with foot locking | [walk-cycle.mp4](media/videos/walk-cycle.mp4) |

Clips are rig-independent `.qlanim` files. They are edited in Animation Lab and can be recorded from the wearer's PC-solved pose in VR.

## Read more

- [Features](docs/FEATURES.md): what exists today, and how far each part is validated
- [Simulation and health](docs/SIMULATION.md): the shared simulation, multiplayer boundary, health, damage, vehicles, water and physics
- [Architecture](docs/ARCHITECTURE.md): how the pieces fit together at a high level
- [Progress log](docs/PROGRESS.md): development timeline
- [Roadmap](docs/ROADMAP.md): where the project is heading

## Principles

- **Clean-room.** Behaviour is observed and documented independently. No proprietary runtime code, drivers, SDK headers or assets are copied or redistributed.
- **No circumvention.** No bypassing of authentication, entitlement, DRM or encryption, and no collection of credentials or account data.
- **Evidence first.** A capability is claimed only after a dated test under stated conditions. Offline and synthetic results are labelled as such.

---

*Preview updated 2026-12-05.*
