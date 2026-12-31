# RACE Linux Development Workflow

## 1. Purpose

This document describes the standard development workflow for RACE Linux contributors.

It helps maintain organized development, code quality, collaboration, and project documentation.

## 2. Development Process

The general development process is:

1. Identify a requirement or issue.
2. Create or review a GitHub issue.
3. Plan the proposed change.
4. Create a separate branch.
5. Make the required changes.
6. Test the changes.
7. Update relevant documentation.
8. Submit a pull request.
9. Review and approve the changes.
10. Merge the approved changes into the main branch.

## 3. Branch Management

Recommended branches:

- `main` – stable and approved project content.
- `develop` – integration branch, if adopted by the project team.
- `feature/*` – new features and improvements.
- `bugfix/*` – bug fixes.
- `docs/*` – documentation changes.

Branch naming should clearly describe the purpose of the change.

## 4. Commit Guidelines

Commit messages should be short and meaningful.

Examples:

- `feat: add department package list`
- `fix: correct package configuration`
- `docs: update installation guide`
- `chore: organize project files`

## 5. Testing and Review

Before submitting a pull request:

- Check file paths and names.
- Review the changes for mistakes.
- Verify package names when modifying package lists.
- Test scripts before proposing them for use.
- Update related documentation.
- Include testing information in the pull request.

## 6. Pull Request Process

Every pull request should:

- Explain the purpose of the change.
- Identify related GitHub issues, if applicable.
- Describe the files changed.
- Include test results or explain why testing was not possible.
- Mention known limitations.

Changes should be reviewed before merging.

## 7. Documentation Maintenance

Documentation should be updated whenever a project feature, configuration, package list, or development process changes.

Avoid documenting planned features as completed functionality.

## 8. Collaboration

Contributors should:

- Follow CONTRIBUTING.md.
- Use their own authorized GitHub accounts.
- Communicate clearly with other contributors.
- Avoid committing passwords, access tokens, or private keys.
- Respect software licences and project policies.

## 9. Workflow Status

Status: Proposed development workflow.

The project team should review and approve this workflow before adopting it as the official process.
