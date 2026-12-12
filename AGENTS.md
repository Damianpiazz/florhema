# AGENTS.md - Florhema Repository Rules

Mandatory rules for all AI agents working in the Florhema repository (`C:\Repositorios\florhema`).

> **Note on existing documentation:** `docs/CONTRIBUTING.md` and documentation under `docs/` (such as `docs/design-system/` and `docs/COMMANDS.md`) exist in the repository. No directory-specific `AGENTS.md` files exist at the time of writing; if any are added later, they apply according to the instruction hierarchy below.

---

## 1. Instruction Hierarchy

Agents must strictly follow this order of precedence:

1. User instructions for the current task.
2. `docs/CONTRIBUTING.md` (and root `CONTRIBUTING.md`, if added).
3. Root `AGENTS.md` (this file).
4. Directory-specific `AGENTS.md` files (when present).
5. Architecture, Design System, and technical decision documentation.
6. Existing code conventions and patterns.

If two instructions conflict and priority cannot be resolved clearly, stop and ask the user before proceeding.

---

## 2. Repository Structure & Tech Stack

The desktop application lives under `desktop/`:

- **Frontend (`desktop/src/`)**:
  - React `^19.1.0`, TypeScript `~6.0.3` (`strict: true`, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`), Vite `^8.0.16` (fixed dev port `1420`, HMR `1421`, path alias `@/*` -> `./src/*`).
  - Tailwind CSS v4 (`@tailwindcss/vite` `^4.3.5`, `tw-animate-css`).
  - shadcn/ui (`shadcn` `^4.24.1`, `components.json` with `style: "base-nova"`, `baseColor: "neutral"`, `cssVariables: true`, `iconLibrary: "lucide"`).
  - Base UI (`@base-ui/react` `^1.9.0`) and `lucide-react` (`^1.90.0`).
  - Installed libraries: `zustand`, `@tanstack/react-query`, `@tanstack/react-table`, `react-hook-form`, `@hookform/resolvers`, `zod`, `recharts`, `motion`, `sonner`, `cmdk`, `vaul`, `date-fns`, `shiki`, `class-variance-authority`, `cn`.
  - Formatting & Linting: Prettier (`desktop/.prettierrc`: `semi: true`, `singleQuote: false`, `tabWidth: 2`, `trailingComma: "all"`, `printWidth: 100`), ESLint (`desktop/eslint.config.js`), Commitlint (`@commitlint/config-conventional`), Husky, `lint-staged`.
  - Testing: Vitest (`vitest`, `@vitest/coverage-v8`, `@testing-library/react`, `@testing-library/jest-dom`, `jsdom`, `msw`), Playwright (`@playwright/test` — **prohibited for agents to run**).
- **Backend (`desktop/src-tauri/`)**:
  - Tauri v2 (`tauri` `2`, Rust edition `2024`, crate `desktop` / lib `desktop_lib`).
  - Configured plugins: `opener`, `sql` (SQLite), `store`, `dialog`, `fs`, `notification`, `clipboard-manager`, `updater` (desktop targets).
  - Rust crates: `serde`, `serde_json`, `uuid`, `thiserror`, `anyhow`, `tracing`, `tracing-subscriber`.
  - Capabilities: `desktop/src-tauri/capabilities/default.json` and `desktop/src-tauri/capabilities/desktop.json`.

### Current `desktop/src/` Layout

- `desktop/src/main.tsx`: App entry point (`React.StrictMode`).
- `desktop/src/App.tsx` & `desktop/src/App.css`: Root template component.
- `desktop/src/index.css`: Design System tokens (Tailwind v4 `@theme inline`, `@theme` typography scale, `:root` / `.dark` OKLCH variables, elevation shadows, motion easings).
- `desktop/src/components/ui/`: shadcn/ui components built on `@base-ui/react`.
- `desktop/src/features/`: Domain-isolated feature modules (currently empty).
- `desktop/src/hooks/`: Shared hooks (`use-mobile.ts`, `use-highlighted-code.ts`).
- `desktop/src/lib/`: Shared utilities (`utils.ts` re-exporting `cn` from `"cn"`, `highlighter.tsx` for Shiki).

---

## 3. Autonomy, Git & Execution Rules

Agents must work strictly within the scope of the user's request.

### Prohibited Actions (No Exceptions)

- **Never** run `git commit`, `git push`, create/delete/switch branches, rewrite Git history, or run `git reset --hard`.
- **Never** run destructive commands or commands that could overwrite existing user changes.
- **Never** launch Playwright, start browsers via Playwright, or run E2E tests.
- **Never** start Docker (`docker compose up`, `docker run`, etc.).
- **Never** start services, servers, containers, infrastructure, or persistent background processes automatically.
- **Never** install global packages.
- **Never** bypass these restrictions via MCP, alternative terminals, scripts, automated tasks, or external tools.

### Allowed Git Operations (Read-Only Only)

- Read-only inspection commands are allowed: `git status`, `git diff`, `git log`, `git branch --show-current`.
- Never assume existing uncommitted changes belong to the agent; always preserve them.

### Testing & Validation

- Agents may inspect existing tests and create/update unit or integration tests when the task requires it.
- Agents may run unit/integration tests, lint (`npm run lint`), format check (`npm run format:check`), and type-check/build (`npm run build` / `tsc`) in `desktop/` **only** if they do not involve E2E, Playwright, Docker, browsers, or external infrastructure.
- **Never** claim a validation passed if it was not executed.
- If a required validation involves a prohibited action, report it as pending and ask the user for authorization.

---

## 4. Mandatory Authorization Before Infrastructure Changes

Before modifying any infrastructure, operational, or deployment configuration, **stop and ask the user**.

This includes, but is not limited to:

- Docker and Docker Compose.
- GitHub Actions and CI/CD workflows.
- Build and release configurations.
- `desktop/src-tauri/tauri.conf.json` and Tauri capabilities/permissions (`desktop/src-tauri/capabilities/*.json`).
- Server configurations, environment variables, and `.env` files.
- Database configurations, schemas, and migrations.
- External integrations, authentication, and authorization.
- Logging/observability systems, networking, CORS, and CSP.
- Service/process configurations and dependencies affecting infrastructure or architecture.

Before making any such change, explain:

1. What needs to be modified.
2. Why it is necessary.
3. Which files are affected.
4. What impact it may have.
5. What alternatives exist.

Wait for explicit user authorization before proceeding.

---

## 5. Scope & Change Control

- Do not modify files outside the task scope.
- Do not perform unrequested refactors, aesthetic-only edits, or unrelated fixes to pre-existing issues.
- Do not introduce unrequested features or assume undocumented requirements.
- Do not move, rename, or alter configurations unless strictly necessary.
- Keep changes small, localized, and coherent.
- When requirements, business rules, or architectural choices are ambiguous, stop and ask the user. Present meaningful architectural alternatives and wait for a decision.

---

## 6. Architecture, Helpers & Feature Isolation

- Respect the separation between `desktop/src/features/` (domain-specific logic) and shared modules (`desktop/src/components/`, `desktop/src/hooks/`, `desktop/src/lib/`).
- Do not introduce new layers, state-management patterns, data-access patterns, or generic folders without justification.
- Do not create circular dependencies or cross-feature internal imports that break feature isolation.
- Keep business logic out of presentational components.
- Avoid oversized components and functions with too many responsibilities.

### Mandatory Helper & Utility Reuse

- Before creating any helper or utility, search `desktop/src/lib/`, `desktop/src/hooks/`, and existing modules for an equivalent implementation.
- Reuse existing shared helpers (e.g., `cn` from `@/lib/utils` or `"cn"`, `useIsMobile` from `@/hooks/use-mobile`, `loadHighlighter`/`highlightCode` from `@/lib/highlighter`).
- Never duplicate transversal logic inside a feature or copy-paste helpers under different names.
- Do not promote a feature-specific helper to global scope unless it is genuinely transversal.
- If an existing helper almost fits, evaluate extending it without breaking its contracts; if the extension could affect other modules, explain the impact to the user before modifying it.

---

## 7. shadcn/ui & Design System

### shadcn/ui (`base-nova` + `@base-ui/react`)

- Use existing components in `desktop/src/components/ui/` before creating equivalents.
- Respect the `@base-ui/react` primitive implementation. **Never** introduce Radix UI or mix component libraries without authorization.
- Follow official composition patterns, variants, and props for the installed versions; do not invent props or APIs.
- Do not modify generated shadcn components or overwrite customizations without a justified need.

### Design System (`desktop/src/index.css`)

`desktop/src/index.css` is the visual source of truth.

- Always use the defined tokens for colors (`--background`, `--foreground`, `--primary`, `--muted`, `--destructive`, `--border-subtle`, `--border-strong`, `--border-focus`, `--chart-1..5`, `--sidebar-*`), typography (`--font-sans`, `--font-mono`, `text-display-*`, `text-heading-*`, `text-body-*`, `text-label-*`, `text-caption`, `text-overline`, `text-helper-text`, `text-code`), radius (`--radius-xs`..`4xl`), elevation (`--shadow-elevation-1..3`), and motion (`--ease-standard`, `--ease-decelerate`, `--ease-accelerate`).
- Support both light (`:root`) and dark (`.dark`) themes consistently.
- Never hardcode arbitrary colors, sizes, radii, or spacing when a Design System token exists.
- Never modify global tokens to solve a local need. If a visual case is not covered, consult the user before extending the Design System.

---

## 8. Code Quality, Security & Error Handling

- Follow project naming and formatting conventions (`desktop/.prettierrc`, `desktop/eslint.config.js`).
- Keep TypeScript strict: avoid `any`, unsafe casts, `@ts-ignore`, unused variables/imports, magic values, commented-out code, and temporary logs.
- **Dependencies:** Do not add dependencies without justification, do not manually edit lockfiles (`package-lock.json`, `Cargo.lock`), and explain why a new dependency is needed and what alternatives were evaluated before adding it.
- **Database & Persistence:** Respect existing data-access patterns (`tauri-plugin-sql` / SQLite), validate inputs before persisting, use transactions where appropriate, avoid N+1 queries, and never run destructive migrations or schema changes without authorization.
- **API & Contracts:** Never break public contracts, Tauri command signatures, or shared data structures without evaluating all consumers.
- **Security:** Never store secrets/credentials in the repo, never log sensitive data, validate/sanitize external inputs, never weaken CSP/CORS or Tauri capabilities, and never expose sensitive operations directly from the frontend.
- **Error Handling:** Never use empty `catch` blocks, swallow exceptions, ignore async errors, or return success on failure. Provide useful, non-sensitive error messages using existing notification/error mechanisms.

---

## 9. Mandatory Workflow for Every Task

1. **Understand:** Read the full request, identify goals, constraints, and applicable rules.
2. **Inspect:** Locate affected files, existing implementations, reusable helpers/utils, and similar patterns.
3. **Plan:** Briefly define files to modify, responsibilities, reused helpers/components, behavior changes, and validations. Stop and ask if there are ambiguities or infrastructure impacts.
4. **Implement:** Modify only necessary files, follow existing patterns, reuse utilities, and respect the Design System.
5. **Validate:** Review diffs (`git diff`) for unintended changes; run permitted checks (unit/integration tests, lint, format check, type-check) without running E2E, Playwright, or Docker.
6. **Report:** Summarize what was implemented, files modified, helpers/components reused, validations executed and their results, pending validations, and any decisions/limitations requiring user input. Do not commit or push.

---

## 10. Golden Rule: Ask Before Assuming

If you do not fully understand a business rule, architectural decision, helper responsibility, feature scope, expected behavior, integration, infrastructure change, cross-feature impact, or Design System gap:

**STOP AND ASK THE USER.**

Never invent requirements, improvise architecture, or implement based on assumptions.
