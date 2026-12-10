# QLink — Sandbox Engine & Linux PCVR

QLink is an independent sandbox engine for desktop PC and VR, alongside an
experimental wired Linux PCVR implementation for Quest 3. Characters, medical
care, combat, NPCs, vehicles, weather and material damage are developed in focused
scenes, with the goal of one shared simulation in a persistent online open world.

This is a **public project preview** with documentation, images and videos.
**No public builds or engine source code are available here.** QLink is in very
 early development and is not affiliated with or endorsed by Meta.

[FAQ](docs/FAQ.md) · [Gallery](docs/GALLERY.md) · [Progress](docs/PROGRESS.md) · [Roadmap](docs/ROADMAP.md) · [Contribute](CONTRIBUTING.md)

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

## Latest development · 2026-12-10

Recent offline work adds bag-mask ventilation and finite oxygen supplies,
patient-bound monitor trends, richer inventory information and equipment
condition, counted ammunition, and more varied shoothouse encounters. The
Housewright building kit now generates the hospital and market buildings, with
material-specific damage and plastic fires. [Read the dated progress log](docs/PROGRESS.md).

These results cover targeted simulation tests and PC reviews. Broader suites
still have open failures, and loaded desktop scenes still need frame-cadence
work. They do not establish new headset or online multiplayer support.

## Gallery

These are offline PC renders, not headset captures. The Biomes view uses desktop
OpenGL; the market and fighter views use Vulkan. More scenes, videos and capture
context are in the [full gallery](docs/GALLERY.md).

| Biomes | Market Crossroads | Aircraft |
| --- | --- | --- |
| ![Birch grove beside a woodland trail](media/images/biomes-birch-grove.jpg) | ![Timber-framed market stalls around the square](media/images/market-stalls.jpg) | ![Fighter cockpit with a seated pilot](media/images/vehicle-fighter-cockpit.jpg) |

## Videos

| Race Track Test & Soft-Body Damage | Bullet Penetration & Dynamic Surface | Early Build: Shoothouse Run |
| :---: | :---: | :---: |
| [![Race Track](https://img.youtube.com/vi/eQ5rVYOXnUo/mqdefault.jpg)](https://www.youtube.com/watch?v=eQ5rVYOXnUo) | [![Bullet Penetration](https://img.youtube.com/vi/fvKUhI66D1c/mqdefault.jpg)](https://www.youtube.com/watch?v=fvKUhI66D1c) | [![Shoothouse](https://img.youtube.com/vi/1Sw6SI0MJxI/mqdefault.jpg)](https://www.youtube.com/watch?v=1Sw6SI0MJxI) |

## Explore the project

- [Features](docs/FEATURES.md): implemented, observed and planned capabilities
- [Simulation and health](docs/SIMULATION.md): shared rules, patient care, physics and networking limits
- [Architecture](docs/ARCHITECTURE.md): how the engine and transport fit together
- [Progress log](docs/PROGRESS.md): dated development results
- [Roadmap](docs/ROADMAP.md) and [milestones](docs/MILESTONES.md): the planned engine and living world

## Take part

- **Future testers:** [register interest](https://github.com/arn-c0de/QLink-preview/issues/new?template=tester-interest.yml). Builds will be offered by invitation; registration does not guarantee access.
- **Asset creators:** [request access by area](https://arn-c0de.de/qlink/#contribute) for 3D models, textures, animation or sound. Merged work is credited in the [Hall of Fame](HALL_OF_FAME.md).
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

*Overview updated 2026-12-10. Gallery captures through 2026-12-05; see the progress log for dated results.*
