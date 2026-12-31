# RACE Linux Software Packages

## 1. Overview

RACE Linux is planned to include software for general use, engineering education, programming, cybersecurity, and other academic activities.

Software will be organized into package lists so that the development team can review and manage applications before integrating them into the ISO.

**Important:** These package lists are proposed manifests. Adding package names to this repository does not install the software or mean that it is already included in RACE Linux.

## 2. Package Categories

### Base Packages
Essential packages required for the operating system and basic system functionality.

File: `packages/base-packages.txt`

### Common Packages
Applications and utilities intended for general use by students and faculty.

File: `packages/common-packages.txt`

### Department Packages

| Department/category | Package file |
|---|---|
| CSE, including Cybersecurity and AI & Data Science | `cse-packages.txt` |
| ECE | `ece-packages.txt` |
| EEE | `eee-packages.txt` |
| Civil Engineering | `civil-packages.txt` |
| Mechanical Engineering | `mechanical-packages.txt` |
| Management | `management-packages.txt` |

## 3. Software Installation Sources

Software may be obtained through:

- Ubuntu APT repositories.
- Official vendor repositories.
- Flatpak, where appropriate.
- Official application installers.
- Python virtual environments or language-specific package managers.

The installation method will depend on the software and its requirements.

## 4. Package Verification

Before including software in an ISO build, the development team should verify:

- Package availability for the selected Ubuntu release.
- Correct package names and installation commands.
- Dependencies and compatibility.
- Software licensing and redistribution permissions.
- Security and maintenance status.
- Hardware and system requirements.

Packages that are unavailable through APT must use an appropriate, documented installation method.

## 5. Department-Specific Software

Department package lists are intended to provide relevant academic and practical tools.

The CSE category combines Computer Science, Cybersecurity, and AI & Data Science software into one package list.

## 6. Future Integration

After package verification, selected software can be integrated into the RACE Linux build using the chosen customization process.

The team will test installation, functionality, compatibility, and system performance before release.

## 7. Development Status

- Package categories: Planned.
- Package manifests: Under development.
- Package verification: Pending.
- ISO integration: Pending.
- Software testing: Pending.
