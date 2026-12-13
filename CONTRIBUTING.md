# Contributing

qlink is a **very early development version**. It is under active development, and this repository is a public preview of the progress. The source code is not published here.

## How to take part

See the [FAQ](docs/FAQ.md) for availability, compatibility, and test access.

| You want to | Use |
| --- | --- |
| Report a security vulnerability privately | [Security policy](SECURITY.md) |
| Suggest a feature, world or tool | [Idea issue](https://github.com/arn-c0de/QLink-preview/issues/new?template=idea.yml) |
| Comment on a render, video or document | [Feedback issue](https://github.com/arn-c0de/QLink-preview/issues/new?template=feedback.yml) |
| Test future builds | [Tester interest issue](https://github.com/arn-c0de/QLink-preview/issues/new?template=tester-interest.yml) |
| Contribute 3D models, textures, clothing, characters, animation or sound | [Request access by area](https://arn-c0de.de/projects/qlink/#contribute) |
| Help with development, UI, testing or documentation | [Offer to help issue](https://github.com/arn-c0de/QLink-preview/issues/new?template=offer-help.yml) |
| Ask a question or start a discussion | [Discussions](https://github.com/arn-c0de/QLink-preview/discussions) |

Asset contributors work in private repositories of the [QLink Engine](https://github.com/QLink-Engine) organisation, one per area; access is by invitation after a [request by mail](https://arn-c0de.de/projects/qlink/#contribute). Test versions and other collaboration are offered **by invitation** later on. Merged asset work is credited in the [Hall of Fame](HALL_OF_FAME.md). Registering interest does not guarantee an invitation.

## Labels

- **Type:** `idea`, `feedback`, `tester interest`, `collaboration`, `question`
- **Area:** `area: streaming`, `area: rendering`, `area: avatars`, `area: simulation`, `area: worlds`, `area: tools`
- **Status:** `status: needs triage`, `status: under consideration`, `status: planned`, `status: not planned`

## Ground rules

- Follow the [project principles](README.md#principles): clean-room work, no circumvention of authentication, DRM or encryption, and evidence before claims.
- Do not post proprietary code, decompiled material, private SDK headers or leaked assets.
- Do not post credentials, account data, serial numbers or device identifiers.
- Be respectful and constructive; follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Documentation checks

GitHub Actions checks Markdown links on pushes to `main` and on pull requests.
The workflow checks local files and heading anchors, then external HTTP links.
It can also be run manually from the Actions tab. External failures can indicate
temporary outages; inspect the failed URL before changing or removing a link.
