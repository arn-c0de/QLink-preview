# Features

Each row gives the scope of validation. See the [progress log](PROGRESS.md) for
dated development results; documentation updates do not imply new test passes.

- **Live (1 device):** observed working on one Quest 3 in a bounded session.
- **Offline:** passes automated PC tests and, for visual features, inspected PC renders; current headset behavior remains unconfirmed.
- **Planned:** not implemented yet.

## Streaming and runtime

| Feature | State |
| --- | --- |
| USB connection to the stock Quest Link receiver (no headset app) | Live (1 device) |
| Session handshake and stock Link runtime start | Live (1 device) |
| HEVC video, 4128 × 2208 side by side at 72 Hz | Live (1 device); one run of 120 s |
| Head tracking | Live (1 device) |
| Controllers (pose, trigger, face buttons) | Partly live; stick and grip mapping offline only |
| Optical hand tracking (joints, pinch, grip) | Live transport; interaction feel not yet confirmed |
| Full-resolution Vulkan renderer with in-process HEVC encoding | Offline (decodable stream, no headset run yet) |
| Vulkan as the default renderer, CPU as selectable fallback | Implemented; current default needs a follow-up headset run |
| Disconnect, reconnect and sleep recovery | Partial; one cable reconnect observed |
| Headset audio and haptics | Planned |
| OpenXR runtime for standard VR apps | Planned |

## Worlds

| Feature | State |
| --- | --- |
| [Station NADIR](NADIR.md): underground lab with 295 rooms on five levels, stairs, lifts, own power, failing lights, card doors, breach alarm and lockdown | Early; offscreen renders and tests, not played live |
| [Exclusion Zone](ZONE.md): 40 × 40 km of streamed lowland with towns, villages, radar array and underground | Offline desktop; not yet at full frame rate |
| Railway (60 km), metro (4.8 km) and eleven bus lines in the zone: timetable crews, switchable points, trains and buses players board and drive | Offline tests |
| Fifteen zone traders with places of their own, eighteen places of discovery and four first stories | Offline desktop |
| Ground in the zone that can be dug wherever it is earth; water fills trenches and dams part it | Offline tests |
| [QLife](QLIFE.md): one life simulation for every map, with a headless Fast Run that checks behaviour | Simulation tests; not played live. In the zone mostly on the 2D map; bodies near the player are optional |
| Island: terrain generated from a seed, sand-to-grass blending, photographic CC0 ground textures | Offline |
| Island beach, wet sand and surf that shoals, breaks, foams and runs up the shore | Offline |
| Underwater reef, kelp, fish, swimming and diving | Offline |
| Weather: cloud layers, storm cycle, rain and wet ground | Offline |
| Wind, gusts, shear and thermals that act on aircraft; rain on glazing | Offline |
| Rain, wind and thunder sound that follows the weather | Offline playback; first simple sounds |
| Airfield with hangars, bridges, avenues, hedgerows and a river landscape; every standing object is solid | Offline |
| Palms, plants and grass that bend under hands and bodies | Offline |
| Race circuit with a drivable car, opening doors and tyre marks | Offline |
| Shooting range with distance targets, moving targets, pickup supplies and shoot-through props | Offline |
| Two-storey, six-room training house with furnished rooms, stairs and fire escape | Offline |
| Hospital treatment room with selectable patient cases, a stocked cabinet, instrument trolley and outcome debrief | Offline desktop |
| Shuffled hostage and armed-suspect encounters, backup gunmen and saved score | Offline |
| Armed figures return fire around cover, reload, react to hits and drop weapons | Offline |
| NPC sight, hearing, alert levels, morale and reasoned cover | Offline; enabled by default in shared-sim shoothouse play, scenario-dependent elsewhere |
| Shoothouse captive release/engagement/panic/surrender, rare rifle opponents and 18-threat ASSAULT course | Targeted offline tests and PC GPU stills; broader range acceptance open |
| NPC attention and drawn-barrel shot alignment; shared player/NPC firearm stance and run carry | Targeted offline replay, pose tests and GPU stills |
| Squad commands, scripted civilians and a learned squad leader (reinforcement learning) | Offline; judged on a tactics bench |
| Sun shadows from the player, props and vehicles | Offline |
| Moonlit night, airfield ground lights and time of day in the weather panel | Offline |
| Longer view distance from aircraft with thinner haze and far land | Offline |
| Range and race ground materials, window sun patches and flashlight-lit rooms | Offline PC render reviews; headset review open |
| Arena with NPC bouts, swords and shields, armour, unarmed fighting and archery | Offline PC |
| Arena wars: 17 authored NPC battles up to 50 vs 50 (shield walls, pike blocks, archery, armour and skill matchups) | Offline PC; Vulkan renders |
| Market Crossroads: named residents with work, meals and rounds, stall service, missions with intruders | Offline PC; Vulkan renders |
| Market valley: mountains, a river and a modular timber bridge; blended meadow terrain, hedgerows, hillside woodland, wheel-rutted roads and cobblestone square; queued stall service, orchard delivery, packing bench and residents shopping/sleeping | Offline PC; Vulkan renders |
| Market buildings: joined timber frames, two-storey tavern, furnished walkable house interiors, hinged doors, parchment casements, shop shutters on stays and building damage | Offline PC; Vulkan renders |
| Thatched roofs (water reed and long straw) with 3D instanced stems, rain soaking, arrow lodging and spreading roof fire | Offline PC; GPU renders |
| Building daylight and fire light with moving door/window/shutter leaves, eye adaptation and per-pixel sunbeams | Offline PC; Vulkan and CPU paths |
| Roof runoff, eave drip lines and mirrored storm puddles with rain rings; rain washes away arena blood | Offline PC; GPU renders |
| Seasons and astronomical calendar sky (real sun, moon phases, sidereal stars, Milky Way and eclipses over Central Europe) | Offline PC; GPU renderers (CPU keeps earlier sky) |
| Battle on the south road: arena fight panel in the market, up to 200 NPCs a side | Offline PC |
| NPC formations: shield wall, testudo, spear wall, open order and wedge, holding blocks in contact, chosen by leaders or set per side | Offline PC; war bench and Vulkan renders |
| Battle morale: flank/rear fear, commander presence and falls, contagion, lulls, group rout, rally, pursuit and yielding | Offline PC; war and duel benches, GPU render |
| Hilt shove: push a close opponent back and off balance with the hilt (desktop R, shieldless NPC swordsmen) | Offline PC; not checked in the headset |
| Biomes with ten named start points, wooded trails, meadow, heath, river and marsh lake | Offline PC captures |
| No Man's Land with NPC trench squads, capture points, deformable ground and mortar impacts | Offline PC and Vulkan captures |

## Characters

| Feature | State |
| --- | --- |
| Anatomical avatar, 49 joints, all ten fingers animated | Offline |
| Full-body IK from head and hand tracking | Live input; appearance still under review |
| Faces: blinks, gaze, expressions, hit reactions | Offline |
| Clothing layers with wet and damage appearance | Offline (early proxies) |
| Inventory information cards and Intact/Damaged/Broken equipment condition with retained damage | Offline tests and rendered UI fixtures |
| Hearing protection evaluated at sound arrival; broken ear defenders provide no protection | Synthetic audio/equipment tests |
| Taking worn garments off and putting them on from the inventory | Offline desktop path |
| Pilot flight gear: suit, helmet with hinged visor, oxygen mask and hose; modular helicopter helmet with night-vision goggles and face shield | Offline; headset hand use tested offline only |
| Garment protection that reduces projectile energy and weakens after hits | Offline |
| Wound reactions, reachable wound pressure and guarding of unreachable wounds | Offline |
| First aid with carried bandages for a reachable bleeding body region | Offline desktop path; no VR bandage action or mesh |
| Character editor on the player's own body: build, 60 face shapes, 32 hairstyles, 12 beards, make-up, camouflage, tattoos, voice and clothes; the build changes strength, sprint and endurance | Offline tests and PC renders; headset not checked |
| Character studio: any mesh or object can become a character | Offline |
| Animation clips, Animation Lab editor, VR motion recording | Offline (VR recording path tested synthetically) |
| Full-detail GPU-skinned crowds and injured bodies | Offline render and performance reviews |

## Simulation

| Feature | State |
| --- | --- |
| Fixed-tick entity simulation with players, NPCs, items and rigid bodies | Offline; deterministic replay and scale tests |
| Range migration from the older home code into the shared simulation | Partial; desktop enables it by default, headset still uses the older path |
| Server-authoritative replication for VR and desktop player inputs | Synthetic packet-loss and local UDP loopback tests only |
| Live VR/desktop multiplayer between machines | Planned; no validated session |
| Secure multiplayer connection and proximity-based updates | Planned |
| Persistent contiguous world with shared construction | Planned |
| P9 pistol: slide, magazines, loose cartridges, pickup, recoil and ejected cases | Offline; some controller actions observed, current headset repeat open |
| M4-style carbine: 30-round magazines, safe/semi/auto selector and authored mounts | Offline; live VR handling open |
| P9 red-dot sight and flashlight with mount and light controls | Offline PC render and interaction tests |
| Material damage: bullet holes, shoot-through walls, breaking timber, ricochets, fragments | Offline |
| Melee with simulated weapon contact, guards, parries, stamina and hit reactions | Offline PC |
| Archery with individual arrows, nocking, drawing and NPC archers | Offline PC |
| Player health: traced organ hits, fractures, bleeding, breathing, consciousness, grip, death | Offline |
| Medical care with wound examination, dressings, splints, IV fluids, medication and staged surgery | Offline desktop |
| Bedside patient monitor with individually attachable sensors and live simulated readings | Offline desktop |
| Operator-held bag-mask ventilation, finite oxygen supplies and class-specific sedation reversal | Offline deterministic adult game model; no clinical validation |
| CO2 retention and patient-bound clinical displays with acquired readings, two-minute trends and distinct signal warnings | Offline simulation tests and PC GPU reviews |
| Searchable hospital stock counter with inventory issue and return | Offline desktop tests and UI review |
| Counted ammunition packs/stacks, hand loading and retained or dropped magazine ejection | Offline inventory and firearm replays |
| Housewright modular hospital/market plans, timber/masonry styles and material-specific wall damage | Offline geometry checks, blast tests and GPU reviews; interactive construction planned |
| Plastic fires with burning drops and airborne irritant exposure | Offline model/replay tests and bounded PC GPU reviews |
| Injury rendering on CPU and GPU: entry/exit wounds, blood on skin and clothing, ragdolls | Offline |
| Car driving, seats, opening doors, tyre marks and crash deformation | Offline PC path |
| Crushed or punctured tyres and bent rims affect rolling | Offline |
| Aircraft: Cessna-class plane, delta-canard twin-jet fighter, utility helicopter; boarding, cockpit switches, displays, gear, brakes and crashes | Offline desktop path; headset boarding of the fighter is not done |
| Flight model measured from each aircraft's 3D model, checked in a virtual wind tunnel and a weather-by-phase scenario bench | Offline; results describe the project's model, not real aircraft |
| Aircraft and car structure: layered hit damage, holes and dents, internal fires and explosions, overload, fatigue and crash break-up | Offline; fighter, Cessna-class plane, helicopter and hatchback |
| Fighter armament stations and loadouts; helicopter hover and position hold; clickable engine and oxygen controls | Offline desktop path |
| Altitude hypoxia and g-force blackout with tunnel vision and grey-out | Offline |
| Night-vision goggles with tube gain and battery | Offline desktop and GPU render path |
| 6-DOF unguided rockets, mounted rotary guns and a ballistics simulator, each with a scenario bench | Offline |
| Bullets, shot and fragments in real air: drag by speed, wind, air density and flight time | Offline bench; within 0.4 % of the reference to 500 m |
| More firearms: belt-fed machine gun with barrel heat and barrel change, long-range rifle, break-action shotgun, revolver, underbarrel grenade launchers | Offline tests |
| Eight-wheeled armoured carrier with crew, turret, ramp, troops and battle damage | Offline tests |
| Helicopter engine, electrical and hydraulic supplies that can fail, and rotor dynamics | Offline tests |
| Rowing boat and workboat: float by displaced water, trim, heel, leak and swamp; oars, or diesel, screw and rudder | Offline tests; NPCs do not use them yet |
| Vehicle workshop: lifts, exchangeable parts and tuning that changes how a vehicle drives | Offline desktop |
| Animals that eat, drink, rest, smell, track and hunt in herds and packs | Offline tests |
| Phones with apps, messages, group chats, pictures and video calls | Offline; video calls not played live |
| Cash in three currencies, bank accounts and cash machines | Offline desktop |
| Characters keep story progress, clothes, weapons, belongings and money between sessions | Zone only; health and position are not kept |
| Food and drink: 38 foods opened, eaten and drunk, showing what is left | Offline desktop; no effect on the body yet, no VR gesture |
| Wood fires and indoor air: individual rigid-body burning/crumbling logs, buoyant building air grids, room smoke, O₂/CO breathing, NPC smoke obscuration, flue dampers, air stirring and outdoor plumes | Offline PC; Vulkan renders and live-play bench |
| Voxel earth: 3D layered soil horizons, setts/gravel covers, dug-over beds, settling, thrown clods, drainage, traffic packing, tunnel floors and desktop digging tools (spade, shovel, pickaxe, hoe) | Offline desktop path; not yet inventory items, no VR digging |
| Experimental Vulkan compute ground-fluid flow (opt-in, off by default) | Offline PC |
| PC sound: engine, tyres, wind, rain, drips, footsteps, shots, handling, doors, casements, shutters, dampers and digging | Offline playback and Sound Lab reviews; headset audio open |

See [Simulation and health](SIMULATION.md) for details.

## Tools

| Tool | Purpose |
| --- | --- |
| Desktop console | Joins the same world as the headset, provides desktop players and debug views |
| World editor | Places objects, sculpts surfaces, saves worlds as editable JSON |
| Character studio | Builds and inspects characters and outfits |
| Animation Lab | Edits, cleans up and records animation clips |
| Sound Lab | Catalogues, renders and reviews every generated sound |
| Crash Lab | Sweeps crash speeds, angles and obstacles for vehicle damage |
| Clip maker | Renders scripted scenes to MP4 from a JSON timeline |
| Asset Viewer | Browses people, worlds, weapons, accessories, clothing, props and vehicles from the content catalogs |
| Weapon Lab | Reviews authored weapons, grips and handling clips |
| Flight Lab | Wind tunnel and flight, crash, overload, damage and rocket scenario benches |
| Live-play bench | Plays the whole desktop console with a bot and records frame times |
| Cloth Lab | Reviews garment layers and fit |
