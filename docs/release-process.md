# RACE Linux Release Process

## 1. Purpose

This document describes the proposed release process for RACE Linux, including development, testing, approval, versioning, and distribution.

The goal is to provide stable and reliable releases for students, faculty, and college laboratories.

## 2. Release Stages

Each release should pass through the following stages:

1. **Development** – Prepare the Ubuntu-based system and RACE Linux configurations.
2. **Internal Testing** – Test installation, booting, hardware compatibility, applications, and system stability.
3. **Review** – Review the release with the project maintainers and relevant college representatives.
4. **Approval** – Obtain the required institutional approval before public release.
5. **Publication** – Publish the approved release files and documentation.
6. **Maintenance** – Track bugs, security updates, and user feedback.

## 3. Versioning

RACE Linux will use a consistent version-numbering system.

Proposed format:

`MAJOR.MINOR.PATCH`

Example: `1.0.0`

- **MAJOR:** Significant changes to the distribution.
- **MINOR:** New features or major software additions.
- **PATCH:** Bug fixes and minor improvements.

Development builds may use labels such as `Alpha`, `Beta`, or `RC` (Release Candidate).

## 4. Pre-Release Testing

Before publishing a release, the project team should verify:

- The system boots successfully.
- Installation completes successfully.
- Essential hardware components work.
- Network connectivity is functional.
- Included applications launch correctly.
- Department-specific software is checked.
- System updates work correctly.
- No critical installation or boot errors remain.
- Licensing and redistribution conditions are reviewed.

Testing should cover supported hardware configurations wherever possible.

## 5. Release Documentation

Every official release should include:

- Release version and date.
- Ubuntu base version.
- New features and improvements.
- Included software and major package changes.
- Known issues and limitations.
- Installation instructions.
- System requirements.
- SHA-256 checksum of the ISO image.

## 6. Release Approval

Before an official release:

1. The development team prepares the release candidate.
2. The testing team reports identified issues.
3. Maintainers review the test results.
4. Required college approval is obtained.
5. The approved release is published.

The exact approval responsibilities must be confirmed by the college.

## 7. Publishing Releases

Approved releases may be published through the official RACE Linux GitHub repository using GitHub Releases.

Each release should include:

- Bootable ISO image.
- SHA-256 checksum file.
- Release notes.
- Installation guide.
- Known issues.

Large installation images should be distributed through an appropriate release-download location rather than committed directly to the source repository.

## 8. Security and Maintenance

After publication, maintainers should:

- Monitor reported bugs and security issues.
- Review important Ubuntu security updates.
- Test necessary fixes before distribution.
- Publish updated release notes.
- Provide users with clear upgrade guidance.

Security-sensitive issues should be reported through the process described in `SECURITY.md`.

## 9. Previous Releases

Older releases should remain documented where practical so users can identify the version they installed and review its changes.

## 10. Current Status

This document describes a proposed release process. The release workflow, testing responsibilities, approval structure, and distribution arrangements must be finalized before the first official RACE Linux release.

---

**Project:** RACE Linux  
**Repository:** RACE-Linux  
**Document:** Release Process  
**Status:** Proposed
