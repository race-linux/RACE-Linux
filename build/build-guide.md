# RACE Linux Build Guide

## 1. Introduction

This document describes the proposed process for building the RACE Linux distribution using an Ubuntu base system.

RACE Linux aims to provide a customized operating system with department-oriented software, college branding, and useful development tools.

## 2. Build Environment

The proposed build environment includes:

- Ubuntu LTS as the base system.
- Cubic for ISO customization.
- Ubuntu package repositories.
- A compatible virtual machine or Linux system.
- Sufficient disk space and RAM.

## 3. Base ISO Preparation

1. Download the selected Ubuntu LTS ISO.
2. Verify the downloaded ISO checksum.
3. Open Cubic.
4. Select the project workspace.
5. Import the Ubuntu ISO.
6. Allow Cubic to extract the filesystem.

## 4. System Customization

The following customizations are planned:

- Install required base packages.
- Install common applications.
- Add department-specific applications.
- Configure desktop appearance.
- Add RACE Linux branding.
- Configure system defaults.
- Remove unnecessary applications where appropriate.

## 5. Package Installation

Package lists are maintained in the `packages/` directory.

The package groups include:

- Base packages
- Common packages
- CSE packages
- ECE packages
- EEE packages
- Civil packages
- Mechanical packages
- Management packages

Packages should be checked for availability and compatibility before installation.

## 6. Branding and Configuration

RACE Linux may include:

- Custom wallpaper.
- RACE Linux logo.
- Desktop theme.
- Icons.
- Login screen branding.
- System information and application shortcuts.

## 7. ISO Generation

After customization:

1. Review installed applications.
2. Check system configuration.
3. Verify that temporary files are removed.
4. Generate the customized ISO using Cubic.
5. Record the ISO version.

## 8. Testing

The generated ISO should be tested for:

- Successful boot.
- Installation.
- Desktop functionality.
- Network connectivity.
- Hardware compatibility.
- Application availability.
- System stability.

## 9. Release Preparation

After successful testing and approval, prepare:

- ISO image.
- SHA-256 checksum.
- Release notes.
- Installation guide.

## 10. Current Status

This document describes the proposed build workflow. Actual build commands, package installation procedures, and testing results will be documented after implementation and verification.

**Project:** RACE Linux  
**Build Tool:** Cubic  
**Base System:** Ubuntu LTS  
**Status:** Proposed build documentation
