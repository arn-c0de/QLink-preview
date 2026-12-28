# QLife

[Project overview](../README.md) · [Website page](https://arn-c0de.de/projects/qlink/qlife/) · [Exclusion Zone](ZONE.md) · [Station NADIR](NADIR.md)

QLife is QLink's modular life simulation: daily routines, knowledge of danger and survival. It is used in all worlds, the Exclusion Zone included, instead of a separate script per scene or level. The goal is for it to simulate the life of the whole open world in the background.

**Status, 2026-12-24:** tested in simulation, not yet played live.

## The idea

QLife does not belong to any particular level: a map only says what its rooms and ground are for, and who lives there. People have jobs that follow from what a room is for, so a new or moved room takes part by itself. They get hungry and tired and want company. They learn about danger from what they see and hear, tell others, and decide by role and nerve what to do.

## In the Exclusion Zone

The same system carries a whole landscape of 40 × 40 km. In the zone, people, animals and mutants travel, search buildings, trade, fight, get hurt, die or leave; factions hold ground and take it from each other, and civilians live in the ring outside the fences. Modules add what a world needs, such as factions, trade, fights, trains or anomalies. Today this runs as a rule simulation on the 2D map. A first, optional step gives people outdoors near the player a body that follows the simulated life; people indoors, animals and mutants have none yet.

![QLife on the 2D map of the Exclusion Zone](../media/images/zone-life-all.jpg)
<br><sub>People and animals on their way after almost five simulated days, coloured by faction. 2D map view of 2026-12-28 UTC without camps, faction ground and events, not an engine render.</sub>

## The goal: the whole open world

QLink is being built towards one large, connected world that can be played online. QLife is meant to run in the background of that whole world and simulate everything that lives in it, not only what a player happens to be looking at. People should keep their lives while nobody is near, and what happens to them should have consequences.

This is the direction, not the current state: today the maps are separate and a round starts fresh. One piece of the foundation exists. A person is simulated either abstractly, moved along the ways of the map without a body, or embodied, with a body in the world. Needs, jobs, knowledge and decisions are the same for both.

| Step, still open | What it should do |
| --- | --- |
| Continuity | The same person, with health and knowledge, moves between body and abstract simulation and back |
| Changing ways | A closed passage changes the route, for people with and without a body |
| Consequences | Deliveries, shortages and incidents change what people do; news reaches only those who saw or heard it |
| Persistence | People and what happened to them survive saving, restarting and travel between regions |
| Scale | Many people across a large world at a cost the computer can carry, without giving up graphics |

## Roles

| Role | Ordinary day | When there is danger |
| --- | --- | --- |
| Scientist | Bench work, tests, observation, paperwork | Flees, raises the alarm, warns others |
| Class D (NADIR only) | Cleaning and tests under guard, locked up at night | Flees, hides, tries to escape |
| Soldier | Guard posts and patrol rounds in pairs | Armed: holds the danger in, raises the alarm, rescues |
| Technician | Maintenance and cleaning | Flees, warns, raises the alarm |
| Medic | Treating patients, paperwork | Rescues the fallen first |
| Worker | Works outdoors | Flees, warns, raises the alarm |
| Civilian | Walks, stands about, takes it easy | Flees, hides |
| Resident | Keeps the day their own world already gives them | Flees, hides |

News of a danger travels by sight, noise through the next door, word of mouth, radio and, once somebody raises the alarm, the public address. A player can raise the alarm too, which has not been tried in live play yet. A rescuer carries a fallen person to the infirmary; if a heart stops, someone nearby starts chest compressions. After a quiet minute the alarm ends and cleaners take up the rooms where something happened.

## Where it runs today

| Map | Who lives there |
| --- | --- |
| Exclusion Zone (2D map) | Factions, settlers, civilians, animals and mutants: several hundred alive at once |
| Station NADIR (underground lab) | 43: 14 scientists, 12 Class D, 10 soldiers, 5 technicians, 2 medics |
| Airfield | 6 workers, 4 soldiers |
| Biomes | 4 workers, 2 civilians |
| Island | 5 civilians |
| Race track | 4 workers |
| Observatory, studio | 4 and 3 civilians |
| Market and village | Residents keep their own day; QLife takes over while there is something to fear |
| New maps | 4 civilians, on open ground measured 30 m around the start |

### Example: a round on Station NADIR

NADIR is the first map with a large population, and so where most of the testing happens. A round starts as a cleaning round (06:30), morning shift (08:00), test series (10:00), lunch (12:30) or night watch (02:00).

## How it is built

| Part | What it holds |
| --- | --- |
| Map | Rooms with a use, joined by doors, passages, stairs and lifts |
| Survey | A map measured from any world's ground and walls |
| Data | Jobs, roles, population per map and start scenarios, reloaded live |
| Life | Needs, jobs, knowledge and decisions with seeded randomness |
| Simulation | Bodies, walking, doors and card readers, injuries and dangers |

## Fast Run

The Fast Run steps a world with the same update as the game, on a virtual clock and without drawing figures or scenery. It records the people, soldiers and creatures, replays them on a 2D map and checks fixed rules: standing in a wall, below the floor, jumping, stuck, fleeing the wrong way, no alarm, rescue, getting up and returning fire. A rule that was never put to the test counts as not tested.

![Paths of people moving through corridors on level B2](../media/images/qlife-trails-b2.svg)
<br><sub>An example from one map: plotted from one recorded run on Station NADIR (cleaning round, 120 simulated seconds, a danger injected after 15 s), recorded 2026-12-12 UTC. Not an engine render.</sub>

### First results, 2026-12-13

| Run on Station NADIR, headless on a Ryzen 7 250 (16 threads) | Simulated time / real time |
| --- | ---: |
| One run, 60 host frames per second | 2.38 |
| One run, 30 host frames per second | 3.25 |
| Six runs at once, combined | about 7 |

- Eight seeds of 120 s with an injected danger: the alarm came 5.8 to 51.3 s after the first sighting (median 10.7 s), and none of 26 flights ran towards the danger.
- Three of those runs had one person stuck each. A repeat still found three; the causes were found and addressed, which a new batch has not confirmed yet.
- The same seed in two separate processes gave 400 identical frames and identical events.
- Planning everyone's way was brought from 5.75 to 1.46 ms per simulation step, with identical results.
- Rescue and getting up have not been put to the test in a recorded run yet.

## Still open

- Live play, a rendered review and QLife's total frame cost on busy maps.
- No conversations and no cleaning motions yet. At a job a person stands or sits with busy hands; how it looks has not been reviewed.
- Rooms inside buildings on measured maps, and places to take the injured there.
- Moving village residents' everyday life into QLife.
- The open world itself and the steps towards it listed above.
