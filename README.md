# Academy Learning Companion

**A companion project for personal learning with local data and on-device AI.**

The Learning Companion is part of the [Academy projects](https://github.com/inidin-OU), developed by **inidin OÜ**. It is designed to connect to a self-hosted Academy installation while keeping personal learning data on the learner's device.

[Academy Portal](https://github.com/inidin-OU/academy-portal) · [Integration documentation](https://github.com/inidin-OU/academy-portal/blob/main/docs/learning-app.md) · [Project issues](https://github.com/inidin-OU/academy-learning-companion/issues) · [Licence](LICENSE)

> [!IMPORTANT]
> **Project overview only.** This public repository currently contains this README and the licence.
> Application code will be published separately when its release is approved. There is no public
> application build or installation procedure in this repository yet.

## Project focus

The companion is designed for learners who want a personal application connected to their Academy installation. Its focus is:

- **Local learning data:** personal learning information stays on the learner's device.
- **On-device AI:** learning assistance runs locally as described in the platform's integration documentation.
- **Connection to an operator's portal:** learners use the installation supplied by their organisation or other operator.
- **Mobile and desktop access:** Android, Windows and Linux are the target platforms described in the [project architecture](https://github.com/inidin-OU/academy-portal/blob/main/docs/open-source.md).

These describe the project's direction and documented integration, not the availability of a downloadable app in this repository.

## How it fits into Academy

| Project | Role |
| --- | --- |
| [Academy Portal](https://github.com/inidin-OU/academy-portal) | Courses, learning services, API and the installation the app connects to |
| [Academy Admin](https://github.com/inidin-OU/academy-admin) | Operations, provider configuration and platform management |
| [Academy Lab Node](https://github.com/inidin-OU/academy-lab-node) | Isolated coding exercises and interactive lab sessions |
| **Learning Companion** | Personal application with local learning data and on-device AI |

The [portal integration guide](https://github.com/inidin-OU/academy-portal/blob/main/docs/learning-app.md) describes the interface between the portal and companion. Each installation is operated independently. No hosted portal, account, operator details or prices are included here.

## Getting started today

- **Use Academy:** obtain an installation address and account from your operator, then use its web portal.
- **Explore the architecture:** read the [portal documentation](https://github.com/inidin-OU/academy-portal/blob/main/docs/README.md) and companion integration guide.
- **Follow publication:** use GitHub's Watch options on this repository for updates. No release date is promised here.
- **Improve this overview:** open an issue or a documentation pull request describing the change.

## Help and private reports

For account access, learning data or billing, contact your installation's operator. For a problem with this repository, use its issue tracker and include reproducible details without personal data.

Report vulnerabilities privately through the repository's **Security → Report a vulnerability** option. For community conduct concerns, follow the organisation's [Code of conduct](https://github.com/inidin-OU/.github/blob/main/CODE_OF_CONDUCT.md).

## Licence

[GNU Affero General Public License v3.0](LICENSE), `AGPL-3.0-only`. The licence file does not imply that the companion's application source has already been published.
