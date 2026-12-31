# RACE Linux Versioning Policy

## 1. Purpose

This document defines the versioning system used for RACE Linux releases.

A consistent versioning system helps users identify releases, understand changes, and track updates.

## 2. Version Format

RACE Linux will use the following version format:

`MAJOR.MINOR.PATCH`

Example:

`1.0.0`

Meaning:

- MAJOR: Major changes that may introduce significant system or compatibility differences.
- MINOR: New features, software additions, and improvements.
- PATCH: Bug fixes, security fixes, and minor corrections.

## 3. Version Examples

| Version | Description |
|---|---|
| 0.1.0 | Initial development build |
| 0.5.0 | Early testing release |
| 1.0.0 | First stable release |
| 1.1.0 | Feature and software improvements |
| 1.1.1 | Bug-fix release |
| 2.0.0 | Major system update |

These are illustrative examples, not announcements of completed releases.

## 4. Development Versions

Before the first stable release, development versions may use:

- Alpha: Early development and internal testing.
- Beta: Feature testing and broader evaluation.
- Release Candidate (RC): Final testing before a stable release.

Examples:

- `0.1.0-alpha`
- `0.5.0-beta`
- `1.0.0-rc.1`

## 5. Release Information

Each release should include:

- Version number
- Release date
- Ubuntu base version
- Major changes
- Software additions and removals
- Bug fixes
- Known issues
- Installation instructions

## 6. Version Updates

When preparing a new release:

1. Review changes since the previous release.
2. Determine the appropriate version increment.
3. Update CHANGELOG.md.
4. Update version information in project configuration.
5. Build and test the ISO.
6. Obtain required project approval.
7. Publish the release through GitHub Releases.

## 7. Version Management

The project team should maintain consistent version information across documentation, ISO metadata, and GitHub Releases.

## 8. Policy Status

Status: Proposed.

This versioning policy must be reviewed and approved by the RACE Linux project team before official adoption.
