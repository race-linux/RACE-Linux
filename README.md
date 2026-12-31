# RACE Linux

### A Customized Linux Distribution for Engineering Education

RACE Linux is an Ubuntu-based Linux distribution developed for the students and faculty of Ramachandra College of Engineering.

Our goal is to create an educational and development-focused operating system with useful software for programming, cybersecurity, engineering, artificial intelligence, data science, and management.

## Current Version

**RACE Linux 27.01 – BLAZING BUTTERFLY**

| Component | Details |
|---|---|
| Distribution | RACE Linux |
| Version | 27.01 |
| Codename | BLAZING BUTTERFLY |
| Base OS | Ubuntu 22.04 LTS |
| Desktop Environment | XFCE 4.16.0 |
| Architecture | x86_64 |
| ISO Filename | `Race-Linux-27.01-desktop-amd64.iso` |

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
- Customized XFCE desktop environment.
- Common educational and productivity applications.
- Department-specific software packages.
- Development and programming tools.
- Cybersecurity and digital forensics tools.
- Engineering design and simulation software.
- System maintenance and security updates.

## Department Software Categories

RACE Linux organizes department-specific applications into six categories.

| Department | Package Manifest |
|---|---|
| CSE (including Cybersecurity and AI & Data Science) | `cse-packages.txt` |
| ECE | `ece-packages.txt` |
| EEE | `eee-packages.txt` |
| Civil Engineering | `civil-packages.txt` |
| Mechanical Engineering | `mechanical-packages.txt` |
| Management | `management-packages.txt` |

Common applications and essential system packages are maintained separately.

## Technology Stack

| Component | Technology |
|---|---|
| Base OS | Ubuntu 22.04 LTS |
| Package Management | APT / DPKG |
| ISO Customization | Cubic |
| Bootloader | GRUB2 |
| Init System | systemd |
| Desktop Environment | XFCE 4.16.0 |
| Architecture | x86_64 |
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

## Development and Testing Status

RACE Linux 27.01 has been built and successfully booted in Oracle VirtualBox.

The following basic functionality tests have passed:

- RACE Linux distribution identification.
- XFCE desktop loading.
- Terminal operation.
- File manager operation.
- Applications menu.
- Network connectivity.
- Audio output.
- Restart and shutdown.
- Installation to a VirtualBox virtual disk and subsequent boot.

Physical hardware compatibility testing and further software validation remain ongoing.

## Build and Customization

The ISO customization workflow uses Cubic.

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

## Desktop Preview

![RACE Linux 27.01 Desktop](assets/screenshots/race-linux-desktop.jpeg)
