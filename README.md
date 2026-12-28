# QLink — Sandbox Engine & Linux PCVR

QLink is an independent sandbox engine for desktop PC and VR, alongside an
experimental wired Linux PCVR implementation for Quest 3. Characters, medical
care, combat, NPCs, vehicles, weather and material damage are developed in focused
scenes, with the goal of one shared simulation in a persistent online open world.

This is a **public project preview** with documentation, images and videos.
**No public builds or engine source code are available here.** QLink is in very
 early development and is not affiliated with or endorsed by Meta.

[FAQ](docs/FAQ.md) · [Gallery](docs/GALLERY.md) · [Exclusion Zone](docs/ZONE.md) · [Station NADIR](docs/NADIR.md) · [QLife](docs/QLIFE.md) · [Content packs](docs/PACKS.md) · [Progress](docs/PROGRESS.md) · [Roadmap](docs/ROADMAP.md) · [Contribute](CONTRIBUTING.md)

## Current status

| State | What it means today |
| --- | --- |
| Available here | Documentation, screenshots, videos and ways to register interest. |
| Desktop / offline | Separate worlds, character and medical simulation, combat, NPCs, vehicles, weather, material damage and development tools. Validation varies by feature. |
| Experimental VR | PC-rendered video and tracking through USB to the stock Quest Link receiver, observed on one Quest 3 with one Linux PC and RTX 3080. One bounded video run lasted 120 s. |
| Still needs validation | Current Vulkan headset appearance and cadence, wider hardware compatibility and live multiplayer between PCs or with a headset. |
| Planned | An OpenXR runtime for standard VR games, secure public multiplayer and a persistent, contiguous online world. |

For VR, rendering runs on the Linux PC. The experimental USB path uses the stock
Quest Link receiver without Meta's PC software or a custom Quest app. The desktop
uses the shared simulation by default; the native headset session still uses the
older home path. Offline results do not establish current headset behavior.
See the [feature inventory](docs/FEATURES.md) for precise validation limits.

## New map: Exclusion Zone · 2026-12-20

The Exclusion Zone is the next big map of QLink: an abandoned river lowland of 40 × 40 km, planned to reach full 1:1 scale with a story and many new lore places such as metro shafts. It is in development: it can be walked offline on the desktop, but not yet at full frame rate.

- **Radar array** at full size, after the real Duga-1 receiving arrays (148 m tall), with climbable tower ladders.
- **High-rise town** of nine-storey panel blocks, and the village of Starosillia.
- **Below ground:** a bunker, service tunnels, caves, and a second metro line that was never finished.
- **Railway and metro:** 60 km of track and a 4.8 km metro line. Crews drive to a timetable; players can board, walk about in the moving train and drive it.
- **Ground that can be dug:** wherever it is earth, trenches and pits stay, and water flows into them.
- **Supermarket** in the high-rise town, with shelves of goods to search. Food can be opened, eaten and drunk.
- **Station NADIR:** its entrance, a cable tunnel shaft near the power plant, lies in the zone (walking down into it is planned).
- **A fully simulated life** inside and outside the zone with [QLife](docs/QLIFE.md): today on the 2D map; giving people near the player a body is a first, optional step.
- **Multiplayer:** players and NPCs share one simulation (qlink-sim); tested successfully, everyone sees the same.

[More about the zone](docs/ZONE.md) · [Website](https://arn-c0de.de/projects/qlink/zone/)

| The radar array | The high-rise town |
| --- | --- |
| ![The radar array](media/images/zone-hero.jpg) | ![The high-rise town](media/images/zone-blocks-b.jpg) |
| **An abandoned homestead** | **The unfinished metro** |
| ![An abandoned homestead](media/images/zone-village-house.jpg) | ![The unfinished metro](media/images/zone-metro-station.jpg) |
| **The zone on the 2D map** | **QLife after three simulated days** |
| [![The zone on the 2D map](media/images/zone-2d-region.jpg)](media/images/zone-2d-region-full.jpg) | ![QLife after three simulated days](media/images/zone-life-all.jpg) |

<sub>Engine renders and QLife map view of 2026-12-20 UTC; 2D map of the zone of 2026-12-28 UTC, click it for the large version.</sub>

## New map: Station NADIR · updated 2026-12-24

A windowless underground research facility: 295 rooms on five levels, all built
and joined by stairs and lifts, with its own power, failing lights and card doors.
[QLife](docs/QLIFE.md), a life simulation for every map, gives it scientists,
test subjects and soldiers. Early work, seen only in offscreen renders and
simulation tests so far.

| [Station NADIR](docs/NADIR.md) | [Station NADIR](docs/NADIR.md) |
| --- | --- |
| ![Underground laboratory](media/images/nadir-lab.jpg)<br><sub>Rendered: 2026-12-12 UTC</sub> | ![Corridor lit red by alarm strobes](media/images/nadir-alarm.jpg)<br><sub>Rendered: 2026-12-13 UTC</sub> |

## Latest development · 2026-12-28

A character editor for the player's own body, two boats, a vehicle workshop,
buses and traders in the Exclusion Zone, animals in herds and packs, and phones
with chats. What is built and what is missing is listed
[milestone by milestone](docs/MILESTONES.md).

Earlier, up to 2026-12-24: the desktop now draws with the same Vulkan renderer as the headset path. Bullets
fly through real air with wind and drag, an eight-wheeled armoured carrier and
several new weapons are in, and the helicopter has a full engine, electrical and
hydraulic model. All of it is tested offline only.
[Read the dated progress log](docs/PROGRESS.md).

## Earlier development · 2026-12-10

Recent offline work adds bag-mask ventilation and finite oxygen supplies,
patient-bound monitor trends, richer inventory information and equipment
condition, counted ammunition, and more varied shoothouse encounters. The
Housewright building kit now generates the hospital and market buildings, with
material-specific damage and plastic fires. [Read the dated progress log](docs/PROGRESS.md).

These results cover targeted simulation tests and PC reviews. Broader suites
still have open failures, and loaded desktop scenes still need frame-cadence
work. They do not establish new headset or online multiplayer support.

<!-- qlink-world-maps:start -->
## 2D world maps

[14 worlds with overview and detail images](docs/WORLD_MAPS.md) · Latest original render: **2026-12-28T14:08:50Z**. [Live website gallery](https://arn-c0de.de/qlink/#world-maps). Category-filterable schematic editor maps; source coverage and limits are explained in the atlas.

| HOSPITAL overview | Detailed view |
| --- | --- |
| ![Map overview](media/world-maps/hospital.png)<br>Rendered 2026-12-11T12:34:00Z | ![Map detail](media/world-maps/hospital-detail.png)<br>Rendered 2026-12-11T12:34:02Z |
<!-- qlink-world-maps:end -->

## Gallery

These are offline PC renders with the GPU shaders of their date and installed textures. The river view was taken with the earlier desktop OpenGL renderer, which has since been replaced; the other views use Vulkan. More scenes, videos and capture context are in the [full gallery](docs/GALLERY.md). Each image gives its original render time in UTC.

| Biomes | Market Crossroads | Aircraft |
| --- | --- | --- |
| ![Path beside a grove of white-barked birches](media/images/biomes-birch-grove.jpg)<br>Path beside a grove of white-barked birches<br><sub>Rendered: 2026-12-10 18:01:55 UTC</sub> | ![The square with its stalls and residents crossing it, the road north behind](media/images/market-square.jpg)<br>The square with its stalls and residents crossing it, the road north behind<br><sub>Rendered: 2026-12-10 18:03:45 UTC</sub> | ![Fighter cockpit](media/images/vehicle-fighter-cockpit.jpg)<br>Fighter cockpit<br><sub>Rendered: 2026-12-10 17:59:39 UTC</sub> |

| Hospital | Flowing river | Shield-wall battle |
| --- | --- | --- |
| ![Hospital treatment room with the current materials, patient and usable supplies](media/images/hospital-treatment-room.jpg)<br>Hospital treatment room with the current materials, patient and usable supplies<br><sub>Rendered: 2026-12-10 18:01:32 UTC</sub> | ![Flowing market river from the bridge through the desktop OpenGL renderer](media/images/market-flowing-river.jpg)<br>Flowing market river from the bridge through the desktop OpenGL renderer<br><sub>Rendered: 2026-12-10 19:15:40 UTC</sub> | ![Two shield walls meet, longswords in the second line and archers on the flanks](media/images/arena-war-shield-wall.jpg)<br>Two shield walls meet, longswords in the second line and archers on the flanks<br><sub>Rendered: 2026-12-10 18:28:47 UTC</sub> |

## Videos

| Race Track Test & Soft-Body Damage | Bullet Penetration & Dynamic Surface | Early Build: Shoothouse Run |
| :---: | :---: | :---: |
| [![Race Track](https://img.youtube.com/vi/eQ5rVYOXnUo/mqdefault.jpg)](https://www.youtube.com/watch?v=eQ5rVYOXnUo) | [![Bullet Penetration](https://img.youtube.com/vi/fvKUhI66D1c/mqdefault.jpg)](https://www.youtube.com/watch?v=fvKUhI66D1c) | [![Shoothouse](https://img.youtube.com/vi/1Sw6SI0MJxI/mqdefault.jpg)](https://www.youtube.com/watch?v=1Sw6SI0MJxI) |

## Explore the project

- [Station NADIR](docs/NADIR.md): the underground lab map, with renders and floor plans
- [Content packs](docs/PACKS.md): the early SCP pack with its list and renders
- [QLife](docs/QLIFE.md): the life simulation and its fast behaviour checks
- [Features](docs/FEATURES.md): implemented, observed and planned capabilities
- [Simulation and health](docs/SIMULATION.md): shared rules, patient care, physics and networking limits
- [Architecture](docs/ARCHITECTURE.md): how the engine and transport fit together
- [Progress log](docs/PROGRESS.md): dated development results
- [Roadmap](docs/ROADMAP.md) and [milestones](docs/MILESTONES.md): the planned engine and living world

## Take part

- **Future testers:** [register interest](https://github.com/arn-c0de/QLink-preview/issues/new?template=tester-interest.yml). Builds will be offered by invitation; registration does not guarantee access.
- **Asset creators:** [request access by area](https://arn-c0de.de/projects/qlink/#contribute) for 3D models, textures, animation or sound. Merged work is credited in the [Hall of Fame](HALL_OF_FAME.md).
- **Other collaborators:** [offer help](https://github.com/arn-c0de/QLink-preview/issues/new?template=offer-help.yml) with development, UI, testing or documentation.
- **Ideas and questions:** use [issues](https://github.com/arn-c0de/QLink-preview/issues/new/choose) or [Discussions](https://github.com/arn-c0de/QLink-preview/discussions).

Read the [FAQ](docs/FAQ.md), [contribution guide](CONTRIBUTING.md) and
[Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities privately through
the [security policy](SECURITY.md). Preview media are subject to the [license](LICENSE.md).

## Principles

- **Clean-room.** Behavior is observed and documented independently. No proprietary runtime code, drivers, SDK headers or assets are copied or redistributed.
- **No circumvention.** No bypassing of authentication, entitlement, DRM or encryption, and no collection of credentials or account data.
- **Evidence first.** A capability is claimed only after a dated test under stated conditions. Offline and synthetic results are labelled as such.

---

*Overview updated 2026-12-28. Gallery captures refreshed 2026-12-10; see the progress log for dated results.*
