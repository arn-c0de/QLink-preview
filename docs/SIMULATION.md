# Simulation and health

The PC simulates the world, and the renderer and the stream show the result. The systems below have offline tests and reviews, but this page does not claim a completed live headset or multiplayer session.

## Shared simulation and multiplayer

The new fixed-tick simulation has an entity component system for players, NPCs, loose items and physical bodies. It connects existing health, firearm, animation, damage and vehicle systems to one game state. VR and desktop players use the same simulated entity kind; only their input source differs. The desktop console runs the new path by default, while the native Quest Link session still runs the older home path. The range cutover is incomplete, with some state shared between both implementations.

The game network is server-authoritative: clients send input, and the server sends bounded state updates and shot, hit and injury events. Remote entities are interpolated. Synthetic tests cover loss, reordering, duplicates and late joins; UDP has been tested on local loopback. These tests do not establish a live multi-PC or headset multiplayer session. The current endpoint trusts a LAN; it lacks a secure connection handshake, encryption and interest management. Damage geometry and persistent world edits are not yet replicated. The game network is independent of the Quest Link USB video and tracking link.

## Player health

Each posed player and range figure has its own health model:

- **Hits are traced, not rolled.** A projectile's path through the body decides which region and which internal organs it reaches, and whether it exits.
- **Consequences follow from injuries.** Fractures, bleeding rate, breathing, consciousness, movement, weapon grip and death are derived from the organs and regions that were hit.
- **Shared rendering.** Entry and exit wounds, blood on skin and clothing, and blood in the world all come from one injury state, on both the CPU and the GPU renderer.
- **Reactions.** Faces flinch, show pain and look at the wound. A standing figure presses on wounds it can reach and guards one it cannot. Unconscious and dead bodies become ragdolls with limb contact.
- **Clothing.** Each worn garment records entry and exit marks, blood and wetness (rain or water) separately.
- **Desktop HUD.** A health page shows a front/back hit map, the organs struck and the hit counts.

## Medical care and the Hospital

Circulation, blood loss, breathing, oxygenation and consciousness evolve on the same simulated patient. A casualty's condition can change during an examination or a procedure. The desktop care menu offers actions for the targeted body region and available kit, including dressings, splints, IV fluids, medication and surgical steps such as removing retained fragments and suturing.

The Hospital is a playable desktop treatment room with a couch, stocked cabinet, instrument trolley, IV stand and patient monitor. Players can hang an IV bag and attach ECG leads, a blood pressure cuff and a finger probe. The monitor shows readings from the patient's current condition. Cases include blood loss, chest injury, fractures and cardiac arrest. The debrief records the outcome, blood loss, fluids given, care timeline and mistakes flagged by the scenario.

Bag-mask ventilation and oxygen delivery use owned devices and finite cylinder
gas. Support remains an operator-held action and stops if the required reach,
hands or device ownership is lost. Ventilation, oxygen and medication act on the
same body; oxygen alone does not provide breaths. Naloxone and flumazenil have
class-specific effects, with possible recurrent depression after reversal wears
off. A separate CO2 compartment models retention during inadequate ventilation.

Each clinical wall display selects the patient at its assigned couch and uses
acquired observations. Two-minute monitor trends keep missing signals as gaps;
urgent patient findings, technical signal problems and assessment tasks are
shown separately. No capnograph or blood-gas assay is implemented by this work.
A searchable free stock counter issues medical supplies into real inventory and
accepts owned returns. Inventory cards describe item effects, use and supplies.

Offline tests cover bedside interactions, and a scripted bench compares untreated
cases, care and common mistakes within the game model. These are simplified
adult game models, without clinical validation. Current evidence covers targeted
offline tests and PC reviews; smooth ambulance driving under load remains open.

## Firearms and material damage

- **Data-driven firearms.** The P9 pistol has a slide, a magazine and loose cartridges that can be loaded one by one. Accessories (flashlight, red dot sight) mount to it. An M4-style carbine has 30-round magazines and a safe/semi/auto selector. PC handling is tested offline; current VR handling needs a live repeat.
- **Counted ammunition.** Packs, loose stacks and magazines exchange finite rounds through the shared inventory. Offline replays cover hand loading, insertion and retained or dropped magazine ejection.
- **Training house.** Six furnished rooms across two storeys deal hostage holds and armed-suspect scenarios in varied order. Captive holders distinguish release, engagement, panic execution and surrender. Free gunmen can carry rifles, and ASSAULT fills the backup posts for 18 threats. The run tracks room clears, errors and a saved result. Targeted tests and GPU stills cover these paths; broader range-suite failures remain open.
- **Shared firearm posture.** Players and NPCs use the same shoulder, cheek-weld and staggered idle stance helpers, plus authored run carry. Course gunmen raise and swing their weapons over time, and ordinary shots follow the drawn barrel.
- **Materials decide the outcome.** Every shootable object declares a material. Bullets leave holes, lead splashes, craters or paint scrapes depending on what they hit.
- **Shoot-through panels.** Thin walls, booth dividers and roofs erode from both faces into ragged holes that later bullets pass through. Penetration stops at a finite depth (for example, a 9 mm round through about 0.3 m of pine).
- **Fracture.** Timber members break after a group of hits and drop whatever they were holding.
- **Ricochets and fragments.** Grazing bullets ricochet by material, flatter and slower, with an audible whine. Bullets can break up into fragments that wound.
- **Debug view.** The desktop console can draw every bullet trace as a line.

## NPC behaviour

NPCs can be given awareness: a sight cone that depends on light and smoke obscuration, hearing of shots and steps, alert levels, a last-known position for each threat, stress and morale. Armed NPCs choose cover by reasoning about it, fire in bursts and give suppressive fire at the last place they saw an operator. Squads take commands, and civilians follow scripts. A squad leader policy trained by reinforcement learning is judged on a fixed tactics bench before it is accepted. In melee battles, formations hold together in contact (flat-roofed testudo, spear wall, shield wall, wedge, crescent) and a battle morale model tracks flank and rear fear, commander presence and falls, contagion, lulls, group rout, rally, pursuit and yielding when caught. These are offline game models, not claims about real tactics. Normal desktop
shoothouse play through the shared simulation now enables perception, cover and
fire control by default. Other scenarios and the learned squad policy retain
their own opt-in settings. Course NPCs track visible operators and retain a short
last-seen cover belief. Broader range acceptance is still open.

## Equipment condition

The inventory reports garment, helmet and hearing-protection condition as Intact,
Damaged or Broken with a percentage. Damage survives taking an item off and
putting it back on. Broken ear defenders remain equipped without providing
protection, and sound exposure uses the protection present at sound arrival.
Current checks are synthetic tests and offline inventory UI captures.

## Buildings and materials

Housewright builds rooms, wall bays, slabs, doors and windows from modular plans.
It generates the hospital shell, tavern and seven market buildings with geometry
comparison checks. Timber and masonry styles share the existing damage and
structural owners; a timber store and stone storehouse are placed in the market.
Targeted blast tests and GPU reviews show wall breaches and standing remnants.

Gypsum, glass, ceramic and plastics have material-specific damage responses.
Plasterboard tears between studs. PVC, glass-fibre composite and bitumen have
separate fire behaviour, including burning drops and airborne hydrogen chloride
that affects simulated breathing. These are bounded game models. Player-driven
construction with a placement grid and sockets remains planned, and this work
does not establish every-building collapse, saved construction or replication.

## Rockets, guns and ballistics

Unguided rockets fly as 6-DOF bodies with a thrust curve, propellant burn, spin, Mach-dependent aerodynamics and wind, fired from helicopter pods, ground vehicles and jet pods. Helicopters can carry mounted rotary guns with recoil on the carrier. A ballistics simulator checks bullets, shells and bombs against reference projectiles. Since 2026-12-23 bullets, shot and fragments fly through wind and air density with drag that depends on their speed, within 0.4 % of the reference in speed and fall to 500 m. Each of these has a fixed scenario bench.

## Vehicles

- **Rigid-body car.** The race car can be driven with tracked hands or the keyboard. It has opening doors and seats for passengers.
- **Crash deformation.** An elastoplastic deformation lattice gives crumple zones that absorb the impact energy. Every drawn part keeps its dent.
- **Wheels and tyres.** Tyres can be crushed or punctured and rims can bend. A damaged tyre shakes the suspension and loses grip.
- **Tyre marks.** Sliding tyres lay rubber, scuff and earth marks on the ground.
- **Shared-sim migration.** The new simulation also models car collisions with walls, people and other cars, with seats and door anchors read from the vehicle model. These slices are offline and are still being connected to the full game path.

## Water, weather and nature

- **Surf.** A nonlinear shallow-water simulation shoals swell into breaking bores that flood and drain the beach, leaving foam, spray and drying wet sand.
- **Underwater.** Reefs with seagrass, rigid corals, kelp that bends around bodies, and fish that flee. Players can swim and dive.
- **Weather, runoff and puddles.** Three cloud layers, seasons, a storm and clearing cycle, cloud shadows, depth-tested rain and wet ground. Rain collects on tiled roofs, thatch and awnings, runs off eaves in drip lines and feeds ground fluid puddles drawn with mirrored reflections and capillary rain rings; rain washes away ground blood in the arena.
- **Calendar sky.** An authoritative simulation clock drives real sun and moon paths over Central Europe (50° N, 10° E), seasonal day length, moon phases, sidereal stars, Milky Way and real-date solar and lunar eclipses.
- **Wood fires, indoor air and building light.** Hearths simulate every log as an individual rigid body that dries, ignites, chars inwards and crumbles into embers as its collider shrinks. Each building has a buoyant air grid carrying heat, soot, oxygen and carbon monoxide; doors, parchment casements, shop shutters and fireplace flue dampers act as moving or porous walls, while walking people, swinging leaves, vehicles and held objects stir indoor and outdoor air and spilled smoke continues outdoors as buoyant plumes. Voxelised building enclosures drive shadowed hearth fire light, moving-leaf indoor daylight, eye adaptation and per-pixel sunbeams. Thatched roofs can also ignite and burn.
- **Voxel earth.** A true 3D voxel volume (0.125 m voxels in 2 m chunks) models soil horizons (sod, topsoil, subsoil, clay, gravel, weathered rock) under setts paving and packed gravel roads. Soil physics simulates deferred settling with sleeping regions, slumping, thrown clods, rain infiltration, drainage and drying, traffic packing, rigid ground cutouts and walkable tunnel floors. Market farm beds are dug over in the simulation, and desktop players can dig with drawn and swung spade, shovel, pickaxe and hoe models (VR digging and inventory pickup are still open).
- **Aircraft.** Three original aircraft share one strip-based aerodynamic model and the authoritative simulation. Wind, gusts, shear and thermals change how they fly. They are tested in a virtual wind tunnel and on a fixed scenario bench across weather and flight phases. Numbers are invented and plausibly scaled, not taken from real aircraft.
- **Aircraft structure.** The fighter, the Cessna-class plane, the helicopter and the hatchback carry an internal structure of members, skin panels and systems such as tanks and engines. Rounds pass through it layer by layer and leave entry and exit holes, dents and streaks. Flight loads, overload and fatigue, internal fires and explosions, and crash contact can tear parts away; fragments fly off with jagged edges. Fixed benches measure overload, crash break-up and explosions.
- **Flight models from the 3D models.** Lift, drag, roll and sideslip are measured from each aircraft's drawn shape, so changing the model changes how it flies.
- **Crew physiology.** Pilots need oxygen at altitude. Hypoxia and g-force build up into tunnel vision, grey-out and blackout. Helmets have a hinged visor; the helicopter helmet adds night-vision goggles with tube gain and a battery.
- **Foliage contact.** Palm fronds, each individual leaflet, plants and grass respond to heads, hands and fingertips at measured contact sizes.

## Sound

Engine, jet, tyre, wind, rain, thunder, roof drips, footstep, firearm, building leaf (doors, casements, shutters, dampers) and digging sounds play on the PC. Sound Lab catalogs and reviews the designs; some shot and handling sounds are resynthesized from measured recordings. Headset audio is not implemented yet.
