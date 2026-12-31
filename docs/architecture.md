# RACE Linux – System Architecture

## 1. Overview

RACE Linux is a customized Ubuntu-based Linux distribution project intended for educational, engineering, programming and research activities at Ramachandra College of Engineering.

The system is designed to provide a common computing platform with department-specific software support.

## 2. Base Operating System

- Base distribution: Ubuntu LTS
- Package management: APT and DPKG
- Kernel: Ubuntu-supported Linux kernel
- System initialization: systemd
- Bootloader: GRUB 2
- Software installation: APT, Flatpak and approved vendor installers

The final Ubuntu LTS version and kernel configuration will be confirmed during development.

## 3. System Architecture Layers

### Layer 1 – Core Operating System

Includes:

- Linux kernel
- System libraries
- System services
- Device drivers
- Network management
- Filesystem support
- Security components

### Layer 2 – Desktop Environment

Desktop environment options under evaluation:

- XFCE
- KDE Plasma

The final desktop environment will be selected after compatibility and performance testing.

### Layer 3 – Common Applications

Provides applications shared across departments:

- Office productivity
- Web browsers
- PDF and document tools
- Multimedia applications
- Programming environments
- Educational applications

### Layer 4 – Department Software

Provides specialized applications according to academic requirements.

Planned software groups include:

- Computer Science and Engineering
- Cybersecurity
- Artificial Intelligence and Data Science
- Electronics and Communication Engineering
- Electrical and Electronics Engineering
- Civil Engineering
- Mechanical Engineering
- Management Studies

### Layer 5 – Customization and Branding

Includes:

- RACE Linux logo
- Wallpapers
- Themes and icons
- Desktop configuration
- System identity
- Welcome screen and installer branding

## 4. Software Management Strategy

RACE Linux will use multiple software distribution methods:

1. APT repositories for Ubuntu and Debian packages.
2. Flatpak for supported desktop applications.
3. Official vendor installers for software with redistribution restrictions.
4. Custom package collections for department-specific software.

Software licences and redistribution permissions must be checked before inclusion.

## 5. Package Architecture

The proposed package groups are:

| Package group | Purpose |
|---|---|
| race-base | Core operating system |
| race-common | Common applications |
| race-cse | CSE applications |
| race-aids | AI and Data Science applications |
| race-ece | Electronics applications |
| race-eee | Electrical applications |
| race-civil | Civil engineering applications |
| race-mech | Mechanical applications |
| race-mgmt | Management applications |

These are planned package groups and are not yet confirmed as implemented packages.

## 6. Security Architecture

The system aims to include:

- Regular security updates
- Firewall configuration
- AppArmor security profiles
- Secure user permissions
- Disk encryption support
- Trusted software sources
- Security auditing tools

Specialized cybersecurity laboratory tools will be separated from the default installation where appropriate.

## 7. Build Architecture

The initial customization approach uses:

- Ubuntu LTS installation media
- Cubic for ISO customization
- Package and configuration integration
- Desktop and branding customization
- ISO generation
- Installation and compatibility testing

## 8. Current Development Status

RACE Linux is currently in the planning and development stage.

The architecture, software selection, desktop environment and build configuration will be validated before the first official release.

---

**Project:** RACE Linux  
**Institution:** Ramachandra College of Engineering
