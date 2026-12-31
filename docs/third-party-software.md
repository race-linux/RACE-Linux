# RACE Linux Third-Party Software Policy

## 1. Purpose

This document defines the policy for selecting and including third-party software in RACE Linux.

The objective is to maintain software quality, security, compatibility, and licence compliance.

## 2. Software Sources

RACE Linux should prefer software from:

- Official Ubuntu repositories.
- Trusted upstream project repositories.
- Official software vendor websites.
- Verified Flatpak repositories.
- Other approved software distribution sources.

## 3. Software Selection

Before including third-party software, the development team should evaluate:

- Software functionality.
- Compatibility with the Ubuntu base.
- Security and maintenance status.
- Hardware requirements.
- Software licensing.
- Installation and update methods.

## 4. Installation Methods

Third-party applications may be provided through:

- APT packages.
- DEB packages.
- Flatpak.
- Official vendor installers.
- Other verified installation methods.

The selected method should be documented for each application.

## 5. Licence Compliance

Before redistributing software:

- Identify its licence.
- Review redistribution permissions.
- Preserve required copyright notices.
- Include required licence information.
- Respect proprietary software restrictions.

## 6. Security Verification

The project team should:

- Verify download sources.
- Check package signatures where available.
- Review security advisories.
- Avoid untrusted installation scripts.
- Remove unsupported or vulnerable software.

## 7. Updates and Maintenance

Third-party software should be reviewed periodically.

The team should check:

- New software versions.
- Security updates.
- Compatibility with the current RACE Linux base.
- Changes in licensing conditions.
- Availability of supported installation sources.

## 8. Software Documentation

For every important third-party application, maintain:

- Application name.
- Purpose.
- Official website.
- Installation method.
- Licence.
- Version tested.
- Known limitations.

## 9. Proprietary Software

Proprietary applications should only be included when their licensing terms permit the intended distribution and use.

If redistribution is not permitted, provide installation instructions or an official download reference instead of bundling the software.

## 10. Policy Status

Status: Proposed.

All third-party software must be reviewed before inclusion in an official RACE Linux release.
