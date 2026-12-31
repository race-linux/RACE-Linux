# RACE Linux Maintenance Guide

## 1. Purpose

This document describes how RACE Linux will be maintained after development and release.

The objective is to keep the distribution secure, stable, compatible, and useful for students and faculty.

## 2. System Updates

- Use supported Ubuntu repositories for system updates.
- Regularly check for security updates.
- Test updates before including them in a new RACE Linux release.
- Avoid including untested or incompatible packages.
- Document important system changes.

## 3. Software Package Maintenance

- Review installed software periodically.
- Verify package availability and compatibility.
- Remove obsolete or unnecessary packages.
- Check software licensing before redistribution.
- Update department-specific package lists when required.

Department package categories:

- CSE (including Cybersecurity and AI & Data Science)
- ECE
- EEE
- Civil Engineering
- Mechanical Engineering
- Management

## 4. Bug Fixes

When a bug is reported:

1. Review the GitHub issue.
2. Reproduce the problem.
3. Identify the cause.
4. Prepare a fix.
5. Test the fix.
6. Submit the changes through a pull request.
7. Update the documentation when necessary.

## 5. Security Maintenance

- Monitor Ubuntu security advisories.
- Apply relevant security updates.
- Review installed services and permissions.
- Remove unsupported or vulnerable software.
- Follow responsible vulnerability disclosure practices.

## 6. Desktop and Branding Maintenance

- Review desktop environment compatibility.
- Maintain themes, icons, wallpapers, and branding.
- Check display and accessibility settings.
- Test desktop changes before including them in a release.

## 7. Release Maintenance

For every new release:

- Update the version information.
- Update CHANGELOG.md.
- Review package manifests.
- Build and test the ISO.
- Verify installation and boot functionality.
- Update installation and user documentation.
- Publish approved releases through GitHub Releases.

## 8. Community Contributions

Contributors should follow the guidelines in CONTRIBUTING.md.

Changes must be reviewed and tested before being merged into the main branch.

## 9. Maintenance Status

Maintenance status: Planned.

Actual maintenance activities and completed updates will be documented as the project progresses.
