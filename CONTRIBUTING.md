# Contributing to Stetspec Open-Source & GitHub Actions

Thank you for your interest in contributing to **Stetspec** repositories and GitHub Actions! This guide applies across all public repositories in the [`stetspec`](https://github.com/stetspec) GitHub organization unless a repository provides its own `CONTRIBUTING.md`.

## Prerequisites

- **Node.js 24+** (`nodejs24` runtime; see `.nvmrc` in each repository)
- **`npm`** (bundled with Node.js) for standalone GitHub Action repositories such as [`stetspec/action`](https://github.com/stetspec/action)
- **Git**

## Local Development Workflow

1. **Fork and clone** the target repository, then create a descriptive feature branch from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
2. **Install dependencies:**
   ```bash
   npm ci
   ```
3. **Make your changes** in `src/` and add or update unit tests in `src/__tests__/`.
4. **Build and verify locally** before pushing:
   ```bash
   npm run typecheck
   npm test
   npm run build
   ```
   > **Important for GitHub Actions repositories (`stetspec/action`):** GitHub executes JavaScript actions directly from the compiled `dist/` directory. Always run `npm run build` and commit any updated `dist/` output alongside your `src/` changes—CI enforces `npm run verify:dist` (`git diff --exit-code dist/`).

## Commit Message & Pull Request Conventions

All repositories use [Release Please](https://github.com/googleapis/release-please) for automated SemVer releases and changelogs. Please format commit messages and Pull Request titles according to [Conventional Commits](https://www.conventionalcommits.org/):

- `feat: ...` — User-facing new features or inputs/outputs (triggers a minor version bump)
- `fix: ...` — Bug fixes (triggers a patch version bump)
- `perf: ...` — Performance improvements (triggers a patch version bump)
- `docs: ...` — Documentation updates
- `test: ...` — Test additions or improvements
- `chore: ...` / `ci: ...` — Build, tooling, or workflow maintenance

### Pull Request Checklist

- [ ] Keep pull requests small and focused on a single logical change.
- [ ] All unit tests, typechecks, and `dist/` build checks pass locally.
- [ ] `README.md` (and `action.yml` if adding/changing action inputs or outputs) is updated to match behavior.
- [ ] Use the canonical product spelling **Stetspec** (sentence-cased, lowercase `s` in `spec`).

## Reporting Bugs & Security Issues

- **Bug Reports & Feature Requests:** Open a GitHub Issue on the relevant repository with reproduction steps and expected behavior.
- **Security Vulnerabilities:** Please **do not** open a public GitHub issue for security vulnerabilities. Report security concerns privately to [support@stetspec.com](mailto:support@stetspec.com).
