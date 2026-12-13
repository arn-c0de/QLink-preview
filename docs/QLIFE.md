# QLife

[Project overview](../README.md) · [Station NADIR](NADIR.md) · [Website page](https://arn-c0de.de/projects/qlink/qlife/)

QLife is QLink's life simulation: daily routines, knowledge of danger and survival for the people of any map, instead of a separate script per scene.

**Status, 2026-12-13:** tested in simulation, not yet played live.

## The idea

People have jobs that follow from what a room is for, so a new or moved room takes part by itself. They learn about danger from what they see and hear, tell others, and decide by role and nerve what to do.

| Part | What it holds |
| --- | --- |
| Map | Rooms with a use, joined by doors, passages, stairs and lifts |
| Survey | A map measured from any world's ground and walls |
| Data | Jobs, roles, population per map and start scenarios, reloaded live |
| Life | Needs, jobs, knowledge and decisions with seeded randomness |
| Simulation | Bodies, walking, doors and card readers, injuries and dangers |

## Who lives where

Station NADIR gets 43 people: 14 scientists, 12 Class D, 10 soldiers, 5 technicians and 2 medics. Airfield, biomes, island, race track, observatory and studio get a few workers, guards or civilians. Market and village residents keep their own day, and QLife takes over only while there is something to fear.

| Role | When there is danger |
| --- | --- |
| Scientist | Flees, raises the alarm, warns others |
| Class D | Flees, hides, tries to escape |
| Soldier | Armed: holds the danger in, raises the alarm, rescues |
| Technician | Flees, warns, raises the alarm |
| Medic | Rescues the fallen first |

News of a danger travels by sight, noise through the next door, word of mouth, radio and, once somebody raises the alarm, the public address. After a quiet minute the alarm ends and cleaners take up the rooms where something happened.

Start scenarios on Station NADIR: cleaning round (06:30), morning shift (08:00), test series (10:00), lunch (12:30) and night watch (02:00).

## Fast Run

The Fast Run steps a world with the same update as the game, on a virtual clock and without drawing figures or scenery. It records the people, soldiers and creatures, replays them on a 2D map and checks fixed rules: standing in a wall, below the floor, jumping, stuck, fleeing the wrong way, no alarm, rescue, getting up and returning fire. A rule that was never put to the test counts as not tested.

![Paths of people moving through corridors on level B2](../media/images/qlife-trails-b2.svg)
<br><sub>Plotted from one recorded run on Station NADIR (cleaning round, 120 simulated seconds, a danger injected after 15 s), recorded 2026-12-12 UTC. Not an engine render.</sub>

### First results, 2026-12-13

| Run on Station NADIR, headless on a Ryzen 7 250 (16 threads) | Simulated time / real time |
| --- | ---: |
| One run, 60 host frames per second | 2.38 |
| One run, 30 host frames per second | 3.25 |
| Six runs at once, combined | about 7 |

- Eight seeds of 120 s with an injected danger: the alarm came 5.8 to 51.3 s after the first sighting (median 10.7 s), and none of 26 flights ran towards the danger.
- Three of those runs had one person stuck each, around the stairs. A later fix reported no stuck walkers in a repeat of that check.
- The same seed in two separate processes gave 400 identical frames and identical events.
- Nobody fell in these runs, so rescue and getting up are not yet tested by them.

## Still open

- Live play, a rendered review and QLife's own frame cost on busy maps.
- No speech and no work motions yet: at a job a person stands.
- Keeping one person's record through travel between built and unbuilt parts of a map.
- Moving village residents' everyday life into QLife.
