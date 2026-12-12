# Implement Professional CI/CD with GitHub Actions - Florhema

Act as a Senior DevOps Engineer and Software Architect specialized in GitHub Actions, Rust, Tauri 2, React, TypeScript, and desktop application delivery.

Your task is to design and implement a complete, production-quality Continuous Integration (CI) pipeline for the existing Florhema repository.

## 1. Project Context

Project name: Florhema

Repository structure:

```text
florhema/
└── desktop/
    ├── src/
    ├── src-tauri/
    ├── public/
    ├── package.json
    ├── package-lock.json
    ├── tsconfig.json
    └── vite.config.ts
```

Technology stack:

Frontend:

- React
- TypeScript
- Vite
- Tailwind CSS v4
- shadcn/ui
- Base UI
- Lucide React

Desktop:

- Tauri 2
- Rust
- Cargo

Database:

- SQLite (planned or implemented through Tauri SQL Plugin)
- PostgreSQL / Supabase (future synchronization)

Quality tools:

- ESLint
- Prettier
- TypeScript compiler
- Vitest (if configured)
- React Testing Library (if configured)
- Playwright (if configured)

Package manager:

- npm
- package-lock.json

Operating system:

- Windows
- macOS
- Linux

GitHub branches:

- main
- develop

IMPORTANT:
Inspect the actual repository before implementing anything.
Do not assume that every dependency, script, test framework, or plugin mentioned above is already installed.
Preserve existing configurations and conventions.
Do not overwrite existing files without reviewing them first.

---

# 2. CI Objectives

Implement automated CI pipelines for:

- Pull Requests targeting main.
- Pull Requests targeting develop.
- Pushes to main.
- Pushes to develop.

The pipeline must validate:

1. Dependency installation.
2. TypeScript compilation.
3. ESLint.
4. Prettier.
5. Frontend production build.
6. Rust formatting.
7. Rust compilation.
8. Rust Clippy.
9. Rust tests.
10. Tauri application build validation.

Every check must report its result independently in GitHub Actions.

The CI must fail if any mandatory quality check fails.

---

# 3. GitHub Actions Workflow Structure

Create the following workflows inside:

```text
.github/workflows/
```

Recommended structure:

```text
.github/
└── workflows/
    ├── ci.yml
    ├── security.yml
    └── dependency-review.yml
```

Use reusable workflows or shared configuration where it reduces duplication without making the pipeline unnecessarily complex.

## 3.1 Main CI Workflow

Create `ci.yml`.

Triggers:

- Push to main.
- Push to develop.
- Pull Request targeting main.
- Pull Request targeting develop.

Use path filters only if they do not cause required checks to be skipped unexpectedly.

Set:

```yaml
permissions:
  contents: read
```

Use concurrency groups to cancel obsolete CI runs for the same branch or Pull Request.

Run independent jobs in parallel whenever possible.

## 3.2 Frontend Quality Job

Working directory:

```text
desktop/
```

Steps:

1. Checkout repository.
2. Set up Node.js using an LTS version compatible with the project.
3. Enable npm caching.
4. Install dependencies using:

```bash
npm ci
```

5. Run ESLint:

```bash
npm run lint
```

6. Run Prettier validation:

```bash
npm run format:check
```

7. Run TypeScript validation using the actual project configuration.

Do not assume `tsc --noEmit` alone validates every project TypeScript configuration. Inspect the available tsconfig files and use the correct command.

8. Run frontend tests if configured:

```bash
npm run test -- --run
```

Only use this command if compatible with the configured test runner and scripts.

9. Build the frontend:

```bash
npm run build
```

If a required script does not exist, report it clearly and recommend the correct implementation instead of silently skipping the validation.

## 3.3 Rust Quality Job

Working directory:

```text
desktop/src-tauri/
```

Install the Rust toolchain using stable Rust.

Use caching for Cargo dependencies and build artifacts.

Install required Rust components:

- rustfmt
- clippy

Run:

```bash
cargo fmt --all -- --check
cargo check --locked
cargo clippy --all-targets --all-features -- -D warnings
cargo test --locked
```

Only use `--locked` when the repository contains a valid committed Cargo.lock.

Do not automatically modify dependencies or lockfiles in CI.

If Tauri plugins require system dependencies, install the correct dependencies for the target operating system.

## 3.4 Tauri Build Validation

Validate that the desktop application can be built using the Tauri CLI.

Use:

```bash
npm run tauri build
```

For CI, configure the appropriate Tauri prerequisites for each operating system.

Use a matrix for:

- Windows latest runner.
- macOS latest runner.
- Ubuntu latest runner.

Install platform-specific system libraries and dependencies required by Tauri 2.

Do not attempt to sign or notarize production releases during ordinary CI.

The objective is to validate that the application compiles for all supported desktop platforms.

If full cross-platform builds are too expensive initially, separate the lightweight quality checks from the platform-specific Tauri build matrix.

---

# 4. Branch Policies

Implement different validation expectations for main and develop.

## develop

Purpose:

- Integration branch.
- Active development.
- Early detection of regressions.

Requirements:

- Frontend lint.
- Formatting validation.
- TypeScript validation.
- Frontend tests.
- Rust formatting.
- Rust compilation.
- Clippy.
- Rust tests.
- Production frontend build.

## main

Purpose:

- Stable and production-ready code.

Requirements:

- All develop validations.
- Tauri build validation on supported operating systems.
- Security checks.
- No failing mandatory checks.

Never automatically push commits to main from CI.

Never automatically merge Pull Requests.

Do not deploy or publish releases on every push to main.

---

# 5. Security Workflow

Create `security.yml`.

Run security checks on pushes and Pull Requests targeting main and develop, with a scheduled weekly execution.

Include:

## JavaScript dependencies

```bash
npm audit --omit=dev
```

Also configure dependency update monitoring using Dependabot.

Do not use `npm audit fix` automatically.

Do not fail the entire pipeline for every informational warning.

Define a reasonable severity policy and document it.

## Rust dependencies

Use cargo-audit to check known Rust dependency vulnerabilities.

Do not install untrusted scripts or execute arbitrary third-party code.

## GitHub security

- Use minimum required workflow permissions.
- Pin third-party GitHub Actions to immutable commit SHAs in production workflows.
- Avoid exposing secrets to fork Pull Requests.
- Never store application secrets in workflow files.
- Avoid printing environment variables or credentials in logs.

---

# 6. Dependency Review

Create `dependency-review.yml`.

Run on Pull Requests targeting main and develop.

Use GitHub Dependency Review Action to detect problematic dependency changes.

Configure the action with a documented severity threshold.

Do not block legitimate updates without a clear security reason.

---

# 7. GitHub Actions Best Practices

Follow these standards:

- Use stable and supported action versions.
- Pin actions to full commit SHAs.
- Set explicit permissions for every job.
- Use dependency caching.
- Avoid duplicate work.
- Use concurrency cancellation.
- Avoid unnecessary matrix combinations.
- Separate independent jobs.
- Use clear job names.
- Use clear step names.
- Do not store secrets in source code.
- Do not run deployment workflows as part of ordinary CI.
- Ensure workflows work with npm and Cargo lockfiles.
- Support pull requests from forks safely.

Use GitHub-hosted runners.

Use appropriate timeouts for jobs.

Avoid unnecessary use of `continue-on-error`.

---

# 8. Required Repository Scripts

Inspect `desktop/package.json`.

If missing, recommend or add these scripts without removing existing ones:

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "typecheck": "tsc --noEmit",
    "test": "vitest"
  }
}
```

Important:

- Only add scripts compatible with installed dependencies.
- Do not assume Vitest is installed.
- Do not create fake tests.
- Ensure TypeScript validation matches the actual project structure.
- Ensure the scripts work on Windows, macOS, and Linux.

If Vitest is configured, use the appropriate CI test command.

---

# 9. Caching Strategy

Configure caching for:

- npm dependencies.
- Cargo registry.
- Cargo git dependencies.
- Cargo build artifacts.

Use cache keys that account for:

- Operating system.
- Rust toolchain version.
- package-lock.json.
- Cargo.lock.

Avoid restoring incompatible build artifacts.

---

# 10. Pull Request Quality Gates

All Pull Requests targeting main or develop must receive clear CI results.

The checks should be easy to understand:

- Frontend Lint.
- Frontend Format.
- Frontend Typecheck.
- Frontend Tests.
- Frontend Build.
- Rust Format.
- Rust Check.
- Rust Clippy.
- Rust Tests.
- Tauri Build.
- Security Audit.

Provide clear error messages when a job fails.

Do not allow the pipeline to report success when a mandatory job has been skipped unexpectedly.

Document which checks should be configured as required status checks in GitHub branch protection or repository rulesets.

---

# 11. Documentation

Create:

```text
docs/CI-CD.md
```

Document:

- Workflow architecture.
- Supported branches.
- CI execution triggers.
- Jobs and validations.
- Local commands to reproduce each CI check.
- Required GitHub repository settings.
- Required branch protection rules.
- Security policy.
- Troubleshooting common failures.
- How to add new checks.

Include commands for developers:

```bash
cd desktop

npm ci
npm run lint
npm run format:check
npm run typecheck
npm run build
```

Rust:

```bash
cd src-tauri

cargo fmt --all -- --check
cargo check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
```

---

# 12. Implementation Process

Follow this implementation order:

1. Inspect the complete repository.
2. Inspect package.json and package-lock.json.
3. Inspect all TypeScript configuration files.
4. Inspect ESLint and Prettier configuration.
5. Inspect Cargo.toml and Cargo.lock.
6. Inspect Tauri configuration and installed plugins.
7. Identify existing scripts and tests.
8. Design the workflows according to the actual project.
9. Implement the workflows.
10. Add documentation.
11. Validate YAML syntax and workflow consistency.
12. Run locally available checks.
13. Report any checks that could not be executed.

Do not make unnecessary changes to application source code.

Do not install additional dependencies unless required.

Do not fabricate successful test results.

---

# 13. Final Deliverables

At completion, provide:

1. List of files created or modified.
2. Explanation of every workflow.
3. Branch trigger matrix.
4. List of quality gates.
5. Commands to run CI checks locally.
6. GitHub settings that must be configured manually.
7. Any remaining limitations.
8. Confirmation of which validations were actually executed.

The final implementation must be maintainable, secure, efficient, and appropriate for a professional Tauri 2 + React + TypeScript desktop application.

Prioritize correctness and maintainability over unnecessary complexity.
