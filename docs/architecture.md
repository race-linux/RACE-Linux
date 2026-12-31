# RACE Linux System Architecture

## 1. Overview

RACE Linux is a proposed customized Ubuntu-based Linux distribution designed for the students and faculty of Ramachandra College of Engineering.

The project aims to provide an educational, development, engineering, and cybersecurity-focused computing environment.

## 2. Base Operating System

RACE Linux is planned to use Ubuntu LTS as its base operating system.

The development environment currently uses Ubuntu 22.04 LTS.

The final Ubuntu base version will be confirmed before the first stable release.

## 3. Core System Components

The planned architecture includes:

- Linux kernel
- GNU system utilities
- systemd for system and service management
- APT and DPKG for package management
- GRUB2 bootloader
- Supported Linux filesystems
- Network management utilities

## 4. Desktop Environment

The desktop environment is still under evaluation.

Current candidates:

- XFCE
- KDE Plasma

The final selection will consider:

- Performance
- Memory usage
- User experience
- Customization flexibility
- Accessibility
- Hardware compatibility

## 5. Software Architecture

RACE Linux software will be organized into two main groups.

### 5.1 Base and Common Software

Includes essential operating system components, utilities, browsers, office applications, development utilities, and commonly used applications.

### 5.2 Department Software

Software will be organized into the following categories:

1. CSE – includes Computer Science, Cybersecurity, and AI & Data Science.
2. ECE – Electronics and Communication Engineering.
3. EEE – Electrical and Electronics Engineering.
4. Civil Engineering.
5. Mechanical Engineering.
6. Management.

Each category will have a corresponding package manifest under the `packages/` directory.

## 6. Package Management

The project will primarily use Ubuntu-compatible APT packages.

Other installation methods may include:

- Flatpak
- Official vendor packages
- Approved external installation methods

All packages must be reviewed for compatibility, licensing, dependencies, and security.

## 7. ISO Customization

Cubic is the selected tool for the initial ISO customization workflow.

The planned process:

1. Start with the selected Ubuntu ISO.
2. Configure the Cubic project.
3. Customize the filesystem.
4. Install selected software packages.
5. Apply RACE Linux branding and configuration.
6. Generate the customized ISO.
7. Test the ISO before release.

## 8. Customization Components

The repository separates customization resources into:

- `config/desktop/` – desktop configuration.
- `config/themes/` – theme configuration.
- `config/branding/` – RACE Linux branding.
- `config/system/` – system configuration.
- `assets/logo/` – logo assets.
- `assets/wallpapers/` – wallpaper assets.
- `assets/icons/` – icon assets.

## 9. Security Architecture

Security considerations include:

- Trusted software sources.
- Regular security updates.
- Appropriate user permissions.
- Firewall configuration.
- Secure software installation.
- Responsible vulnerability handling.

## 10. Future Development

Future development may include:

- Automated ISO build scripts.
- Custom desktop configuration.
- Additional system utilities.
- Improved hardware compatibility.
- Expanded educational software support.

These features are planned and should not be considered implemented until verified.

## 11. Architecture Status

Status: Proposed architecture.

The architecture will be updated as implementation decisions are finalized and tested.
