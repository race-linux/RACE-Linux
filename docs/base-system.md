# RACE Linux – Base System

## 1. Introduction

The base system is the foundation of RACE Linux. It provides the essential operating system components required to run applications, manage hardware and maintain system stability.

RACE Linux is planned as a customized Ubuntu-based Linux distribution.

## 2. Operating System Foundation

The proposed base components are:

| Component | Technology |
|---|---|
| Base distribution | Ubuntu LTS |
| Kernel | Linux LTS with HWE support where appropriate |
| Init system | systemd |
| Bootloader | GRUB 2 |
| Package management | APT / DPKG |
| Filesystem support | EXT4, Btrfs and other supported filesystems |
| Display system | Xorg / Wayland |

The initial development environment targets Ubuntu 22.04 LTS. The final release base will be confirmed during development and compatibility testing.

## 3. System Management

The base system will include tools for:

- System updates and package management
- User and group management
- Service and process management
- Network configuration
- Storage and filesystem management
- Hardware and device management
- System monitoring and troubleshooting

## 4. Essential Development Utilities

The following tools are planned for the base development environment:

### Build and Compilation

- build-essential
- GCC and G++
- Make
- CMake
- Ninja
- pkg-config
- DKMS
- Linux kernel headers

### Command-Line Utilities

- Bash
- Zsh
- Vim
- Nano
- Curl
- Wget
- Git
- Rsync
- OpenSSH
- Tree
- Htop
- Find and grep utilities

### Programming Foundation

- Python 3
- Python pip
- Python virtual environments
- pipx
- Java development support where required

## 5. Storage and Backup Support

RACE Linux aims to support:

- EXT4 filesystem
- Btrfs filesystem
- Logical Volume Management (LVM)
- Disk partitioning utilities
- Disk encryption using LUKS
- System backup and restoration

Timeshift may be included to support system snapshots and recovery.

## 6. Hardware and Driver Support

The base system should provide compatibility with:

- Common desktop and laptop hardware
- USB devices
- Printers and scanners
- Wi-Fi and Ethernet adapters
- Bluetooth devices
- Audio devices
- Graphics hardware
- External storage devices

Firmware and hardware drivers will be selected according to compatibility and licensing requirements.

## 7. Network Support

The planned networking components include:

- NetworkManager
- OpenSSH
- DNS utilities
- Network diagnostic tools
- Bluetooth networking support where required

## 8. System Security

The base system should include:

- Regular Ubuntu security updates
- AppArmor
- UFW firewall support
- Secure user permissions
- Disk encryption support
- Trusted package repositories

## 9. Package Management Strategy

APT and DPKG will be the primary package management tools.

Additional software may be distributed through Flatpak or official vendor installers where appropriate.

All packages must be checked for:

- Ubuntu compatibility
- Dependencies
- Licence requirements
- Security considerations
- System resource usage

## 10. Development Status

This document describes the proposed base system for RACE Linux.

Package selection, installation, configuration and hardware compatibility must be tested before the first official release.

---

**Project:** RACE Linux  
**Component:** Base Operating System  
**Institution:** Ramachandra College of Engineering
