# OpenProperty Development Workflow

This document outlines the recommended workflow for contributing to **OpenProperty** and its components (**HouseLens** and **TrustLens**).  
It ensures a consistent, collaborative, and high-quality development process for all contributors.

---

## 1. Repository Structure

OpenProperty uses a modular structure:
```
openproperty/
├── houselens/ # Buyer & renter intelligence platform
├── trustlens/ # Seller preparation & transparency platform
├── docs/ # Documentation and guides
├── scripts/ # Utility and setup scripts
└── tests/ # Automated tests
```


Each module has its own **README.md**, **LICENSE**, **NOTICE.md**, and **CONTRIBUTING.md**.

---

## 2. Branching Strategy

We follow **Git Flow-inspired branching**:

- `main` — production-ready code for release
- `develop` — latest development code for integration
- `feature/<feature-name>` — individual features or improvements
- `bugfix/<bug-description>` — hotfixes or critical bug patches
- `release/<version>` — release candidate branches

### Example

```bash
git checkout -b feature/ai-document-analysis develop
```

## 3. Commit Guidelines

All commits should be:

Atomic: focus on one change
Descriptive: explain what and why
Linked: reference related issue numbers if applicable

### Commit message format:

[type]: short description

Optional detailed description, reasoning, and references.

**Types:**

- `feat` — new feature
- `fix` — bug fix
- `docs` — documentation update
- `refactor` — code restructuring
- `test` — adding or updating tests
- `chore` — maintenance tasks

Example:
feat: add OCR analysis for property disclosure forms

## 4. Pull Request (Merge Request) Workflow

1. **Fork the repository** and create a branch for your change.
2. Make your changes and ensure all tests pass.
3. Push your branch to your fork.
4. Open a **Merge Request** targeting the `develop` branch.
5. Include a description of:
   - What the change does
   - Why it is needed
   - Any related issues
6. Reviewers will comment or approve.
7. Once approved, the MR is merged into `develop`.

**Merge Requests must:**

- Pass automated CI/CD tests
- Include documentation updates if necessary
- Follow coding and commit conventions

---

## 5. Issue Tracking

- Use GitLab issues for bug reports, feature requests, and discussions.
- Check for existing issues before creating a new one.
- Provide clear steps to reproduce bugs and relevant context.
- Label issues according to type (`bug`, `enhancement`, `discussion`, `help wanted`).

---

## 6. CI/CD & Testing

- Automated tests run on every MR using GitLab CI/CD.
- Test coverage should include:
  - AI document analysis
  - Permit verification logic
  - Frontend components
  - API endpoints
- Linting and formatting checks must pass before merging.

---

## 7. Code Review

- Every Merge Request requires at least **one reviewer approval**.
- Reviewers check:
  - Code quality and readability
  - Security best practices
  - Compliance with open-source licensing and attribution
  - Proper documentation

---

## 8. Release Workflow

1. Create a `release/<version>` branch from `develop`.
2. Update version numbers and changelogs.
3. Run full regression tests.
4. Merge into `main`.
5. Tag the release in GitLab.
6. Deploy to production environments if applicable.

---

## 9. Security Workflow

- Sensitive issues (vulnerabilities or data leaks) must **not** be reported publicly.
- Follow the instructions in `SECURITY.md`.
- Security fixes should be applied in a dedicated `security/<issue>` branch and merged after internal review.

---

## 10. Documentation

- All major features must have documentation in `docs/`.
- Include:
  - Usage guides
  - API references
  - Architecture diagrams
  - Contribution instructions

---

## 11. Attribution & License Compliance

- All contributions must include attribution to **Roxanne Ardary** as outlined in `NOTICE.md`.
- Code, documentation, or modules derived from OpenProperty must comply with **AGPL-3.0+** licensing.

---

**By following this workflow, contributors help ensure OpenProperty remains a high-quality, transparent, and fully open-source ecosystem for property intelligence.**