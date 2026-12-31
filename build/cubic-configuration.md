# RACE Linux - Cubic Configuration

## 1. Introduction

Cubic (Custom Ubuntu ISO Creator) is the tool selected for customizing the Ubuntu installation ISO for RACE Linux.

This document describes the proposed Cubic configuration.

## 2. Base ISO

- Base distribution: Ubuntu
- Base release: Ubuntu 22.04 LTS (initial development environment)
- Architecture: AMD64 (64-bit)
- Custom distribution name: RACE Linux

The final Ubuntu base release will be confirmed before the official build.

## 3. Cubic Project Settings

The proposed project settings are:

- Project directory: RACE Linux workspace
- Original ISO: Selected Ubuntu ISO
- Custom ISO name: RACE-Linux
- Custom ISO version: To be assigned
- Custom ISO label: RACE_LINUX

## 4. Terminal Environment

Cubic provides a terminal environment for modifying the extracted Ubuntu filesystem.

Planned tasks include:

- Updating package information.
- Installing required applications.
- Configuring system packages.
- Applying RACE Linux branding.
- Removing unnecessary applications after dependency checks.

## 5. Package Configuration

Package lists are maintained in the repository's `packages/` directory.

The planned groups are:

- Base packages
- Common packages
- CSE packages
- ECE packages
- EEE packages
- Civil packages
- Mechanical packages
- Management packages

Only verified and compatible packages should be installed.

## 6. Desktop Configuration

The desktop environment is still under evaluation.

Possible customization areas:

- Wallpaper
- Icons
- Themes
- Panel layout
- Application menu
- Desktop shortcuts
- Login appearance

## 7. ISO Generation Settings

Before generating the ISO:

1. Review the installed package list.
2. Check filesystem configuration.
3. Remove temporary build files.
4. Confirm boot configuration.
5. Generate the customized ISO.

## 8. Testing

The generated ISO should be tested in a virtual machine before physical hardware testing.

Testing should include:

- Boot functionality.
- Installation.
- Desktop startup.
- Application availability.
- Network connectivity.
- System stability.

## 9. Current Status

This document describes the planned Cubic configuration. Actual settings and commands will be updated after testing the RACE Linux build.

**Project:** RACE Linux  
**Customization Tool:** Cubic  
**Status:** Proposed configuration
