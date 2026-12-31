# RACE Linux Project Structure

## 1. Overview

This document describes the directory and file organization of the RACE Linux repository.

The structure separates project documentation, package lists, build instructions, configuration, branding assets, and GitHub collaboration files.

## 2. Repository Structure

```text
RACE-Linux/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
├── .gitignore
│
├── docs/
│   ├── architecture.md
│   ├── base-system.md
│   ├── desktop-environment.md
│   ├── software-packages.md
│   ├── department-packages.md
│   ├── software-alternatives.md
│   ├── system-requirements.md
│   ├── installation-guide.md
│   ├── user-guide.md
│   ├── release-process.md
│   ├── roadmap.md
│   ├── faq.md
│   ├── project-structure.md
│   ├── licensing-policy.md
│   ├── testing-plan.md
│   ├── maintenance-guide.md
│   ├── hardware-compatibility.md
│   ├── development-workflow.md
│   ├── versioning-policy.md
│   ├── release-checklist.md
│   ├── troubleshooting.md
│   ├── privacy-policy.md
│   ├── accessibility-policy.md
│   ├── language-support.md
│   ├── backup-recovery.md
│   ├── known-issues.md
│   ├── driver-support.md
│   ├── network-configuration.md
│   ├── command-reference.md
│   ├── iso-verification.md
│   └── third-party-software.md
│
├── packages/
│   ├── base-packages.txt
│   ├── common-packages.txt
│   ├── cse-packages.txt
│   ├── ece-packages.txt
│   ├── eee-packages.txt
│   ├── civil-packages.txt
│   ├── mechanical-packages.txt
│   └── management-packages.txt
│
├── build/
│   ├── build-guide.md
│   ├── cubic-configuration.md
│   └── scripts/
│       └── .gitkeep
│
├── config/
│   ├── desktop/
│   │   └── .gitkeep
│   ├── themes/
│   │   └── .gitkeep
│   ├── branding/
│   │   └── .gitkeep
│   └── system/
│       └── .gitkeep
│
├── assets/
│   ├── logo/
│   │   └── .gitkeep
│   ├── wallpapers/
│   │   └── .gitkeep
│   ├── screenshots/
│   │   └── .gitkeep
│   └── icons/
│       └── .gitkeep
│
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    ├── workflows/
    │   └── README.md
    └── PULL_REQUEST_TEMPLATE.md
```

## 3. Directory Descriptions

### Root Directory
Contains the main project information, licence, contribution rules, security policy, and changelog.

### docs/
Contains architecture, installation, maintenance, testing, troubleshooting, accessibility, and other project documentation.

### packages/
Contains proposed software package lists for the base system, common applications, and academic departments.

The CSE package category includes Cybersecurity and AI & Data Science.

### build/
Contains ISO build instructions, Cubic configuration documentation, and future build scripts.

### config/
Contains planned desktop, theme, branding, and system configuration files.

### assets/
Stores project logos, wallpapers, screenshots, and icons.

### .github/
Contains GitHub issue templates, pull request templates, and workflow documentation.

## 4. Project Organization Principles

- Keep files in their appropriate directories.
- Use meaningful file and folder names.
- Maintain documentation alongside relevant changes.
- Avoid committing generated ISO files to the source repository.
- Keep credentials and sensitive information out of Git.
- Update this document whenever the repository structure changes.

## 5. Current Status

Status: Planned repository structure.

The actual GitHub repository should be checked against this structure. Missing files and directories must be created or documented as pending.
