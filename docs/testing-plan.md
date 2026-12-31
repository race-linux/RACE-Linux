# RACE Linux Testing Plan

## 1. Purpose

This document defines the testing process for RACE Linux. The goal is to verify system stability, hardware compatibility, software availability, security, and usability before release.

## 2. Testing Stages

### 2.1 Build Testing
- Verify that the ISO builds successfully.
- Check the ISO file size and integrity.
- Confirm that required configuration files are included.
- Check for build errors and missing dependencies.

### 2.2 Boot Testing
- Verify that the ISO boots successfully.
- Test BIOS and UEFI boot modes where supported.
- Check the boot menu.
- Verify that the live environment starts correctly.

### 2.3 Installation Testing
- Test installation in a virtual machine.
- Verify partitioning and installation options.
- Check bootloader installation.
- Confirm that the installed system starts successfully.

### 2.4 Hardware Compatibility
- Test Wi-Fi and Ethernet connectivity.
- Check audio and display functionality.
- Test keyboard, mouse, and touchpad.
- Verify USB device recognition.
- Check performance on different hardware configurations.

### 2.5 Software Testing
- Verify that common applications launch correctly.
- Check department-specific software.
- Test package installation and removal.
- Verify application dependencies.
- Check that required applications are available after installation.

### 2.6 Security Testing
- Verify system updates.
- Check user permissions.
- Review unnecessary services.
- Verify firewall configuration.
- Check for exposed credentials and sensitive files.

### 2.7 Usability Testing
- Check desktop navigation.
- Verify themes, icons, and wallpapers.
- Test accessibility settings.
- Collect feedback from students and faculty.

## 3. Department Testing

Test the software selected for each department:

- CSE (including Cybersecurity and AI & Data Science)
- ECE
- EEE
- Civil Engineering
- Mechanical Engineering
- Management

## 4. Test Environments

Testing should be performed in:

- Virtual machines
- Physical laptops and desktops
- Different supported hardware configurations

## 5. Bug Reporting

Every identified issue should include:

- Issue title
- RACE Linux version
- Hardware or virtual machine details
- Steps to reproduce
- Expected result
- Actual result
- Screenshot or error log, if available

Report issues through the GitHub Issues section.

## 6. Release Approval

Before release:

- Critical bugs must be resolved.
- Boot and installation tests must pass.
- Essential software must be verified.
- Security checks must be completed.
- Documentation must be reviewed.
- Required college approval must be obtained.

## 7. Testing Status

Testing status: Not started.

This document describes the planned testing process. Actual test results will be recorded after testing begins.
