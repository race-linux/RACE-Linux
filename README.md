# RACE Linux

### A Customized Linux Distribution for Engineering Education

RACE Linux is a proposed Ubuntu-based Linux distribution designed for the students and faculty of Ramachandra College of Engineering.

Our goal is to create an educational and development-focused operating system with useful software for programming, cybersecurity, engineering, artificial intelligence, data science, and management.

## Project Objectives

- Develop a customized Ubuntu-based Linux distribution.
- Provide an educational computing environment.
- Include useful open-source software.
- Organize software according to academic departments.
- Provide a customized desktop experience.
- Promote Linux and open-source technologies.
- Support practical learning and development.

## Planned Features

- Ubuntu LTS base system.
- Custom RACE Linux branding.
- Customized desktop environment.
- Common educational and productivity applications.
- Department-specific software packages.
- Development and programming tools.
- Cybersecurity and digital forensics tools.
- Engineering design and simulation software.
- System maintenance and security updates.

## Department Software Categories

RACE Linux plans to organize department-specific applications into six categories.

| Department | Package Manifest |
|---|---|
| CSE (including Cybersecurity and AI & Data Science) | `cse-packages.txt` |
| ECE | `ece-packages.txt` |
| EEE | `eee-packages.txt` |
| Civil Engineering | `civil-packages.txt` |
| Mechanical Engineering | `mechanical-packages.txt` |
| Management | `management-packages.txt` |

Common applications and essential system packages will be maintained separately.

## Technology Stack

| Component | Planned Technology |
|---|---|
| Base OS | Ubuntu LTS |
| Package Management | APT / DPKG |
| ISO Customization | Cubic |
| Bootloader | GRUB2 |
| Init System | systemd |
| Desktop Environment | XFCE or KDE Plasma (under evaluation) |
| Version Control | Git and GitHub |

## Repository Structure

```text
RACE-Linux/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
├── docs/
├── packages/
├── build/
├── config/
├── assets/
└── .github/
```

See [Project Structure](docs/project-structure.md) for more information.

## Development Status

<escape>🚧</escape> **RACE Linux is currently under development.**

The repository contains project documentation, proposed package manifests, and build planning materials.

The final desktop environment, Ubuntu base version, package selection, and ISO configuration are yet to be finalized and tested.

No stable release is currently announced.

## Build and Customization

The initial ISO customization workflow is planned using Cubic.

Refer to:

- [Build Guide](build/build-guide.md)
- [Cubic Configuration](build/cubic-configuration.md)
- [Installation Guide](docs/installation-guide.md)

## Contribution

Contributions and suggestions are welcome.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes.

## Security

For security-related concerns, refer to [SECURITY.md](SECURITY.md).

## Licence

See the [LICENSE](LICENSE) file for the project's licensing terms.

## Project Vision

Our vision is to build a customized Linux environment that supports engineering education, practical learning, innovation, and open-source development.

**RACE Linux – Learn. Build. Innovate.**
