# Documentación del Pipeline CI/CD - Florhema

Este documento describe la integración continua (CI) y la automatización de seguridad configuradas para la aplicación de escritorio Florhema (`desktop/`).

---

## 1. Arquitectura de Workflows

Todos los workflows se encuentran en `.github/workflows/`:

| Workflow | Archivo | Propósito |
| --- | --- | --- |
| Main CI | `.github/workflows/ci.yml` | Calidad de frontend, calidad de Rust y validación multiplataforma de build de Tauri |
| Security | `.github/workflows/security.yml` | Auditorías de vulnerabilidades de npm y Cargo en pushes, PRs y ejecución semanal |
| Dependency Review | `.github/workflows/dependency-review.yml` | Revisión de vulnerabilidades y cambios en dependencias durante Pull Requests |
| Dependabot | `.github/dependabot.yml` | PRs semanales automáticos de actualización de dependencias para npm, Cargo y GitHub Actions |

Todas las GitHub Actions de terceros están fijadas (pinned) a commit SHAs inmutables de 40 caracteres, los workflows se ejecutan con permisos mínimos (`permissions: contents: read`) y las ejecuciones obsoletas sobre la misma rama o PR se cancelan automáticamente mediante `concurrency`.

---

## 2. Ramas Soportadas y Matriz de Disparadores

| Workflow / Job | `push` a `develop` | `pull_request` -> `develop` | `push` a `main` | `pull_request` -> `main` | `schedule` (Lun 06:00 UTC) |
| --- | --- | --- | --- | --- | --- |
| `Frontend Lint` | Sí | Sí | Sí | Sí | No |
| `Frontend Format` | Sí | Sí | Sí | Sí | No |
| `Frontend Typecheck` | Sí | Sí | Sí | Sí | No |
| `Frontend Tests` | Sí | Sí | Sí | Sí | No |
| `Frontend Build` | Sí | Sí | Sí | Sí | No |
| `Rust Format` | Sí | Sí | Sí | Sí | No |
| `Rust Check` | Sí | Sí | Sí | Sí | No |
| `Rust Clippy` | Sí | Sí | Sí | Sí | No |
| `Rust Tests` | Sí | Sí | Sí | Sí | No |
| `Tauri Build (ubuntu-latest / macos-latest / windows-latest)` | No | No | Sí | Sí | No |
| `Security Audit - npm` | Sí | Sí | Sí | Sí | Sí |
| `Security Audit - Cargo` | Sí | Sí | Sí | Sí | Sí |
| `Dependency Review` | No | Sí | No | Sí | No |

### Política de Ramas

- **`develop`** (rama de integración): ejecuta todas las validaciones rápidas de calidad de frontend y Rust en cada push y PR.
- **`main`** (rama estable lista para producción): ejecuta todas las validaciones de `develop` más la validación completa multiplataforma `Tauri Build` (`ubuntu-latest`, `macos-latest`, `windows-latest`). El CI nunca realiza commits automáticos, merges automáticos ni publicaciones de releases firmados en cada push.

---

## 3. Jobs y Validaciones

### Jobs de Frontend (`desktop/`)

- **Frontend Lint (`frontend-lint`):** `npm ci` + `npm run lint` (ESLint).
- **Frontend Format (`frontend-format`):** `npm ci` + `npm run format:check` (Prettier, respetando `desktop/.prettierignore`).
- **Frontend Typecheck (`frontend-typecheck`):** `npm ci` + `npm run typecheck` (`tsc --noEmit -p tsconfig.json && tsc --noEmit -p tsconfig.node.json`, validando tanto `tsconfig.json` como `tsconfig.node.json`).
- **Frontend Tests (`frontend-test`):** `npm ci` + `npm run test -- --run --passWithNoTests` (Vitest). Falla si algún test falla; pasa sin errores mientras no existan archivos de test.
- **Frontend Build (`frontend-build`):** `npm ci` + `npm run build` (`tsc && vite build`).

### Jobs de Rust (`desktop/src-tauri/`)

- **Rust Format (`rust-format`):** `cargo fmt --all -- --check`.
- **Rust Check (`rust-check`):** `cargo check --locked` con dependencias de sistema de Tauri en Linux y caché mediante `Swatinem/rust-cache`.
- **Rust Clippy (`rust-clippy`):** `cargo clippy --all-targets --all-features -- -D warnings`.
- **Rust Tests (`rust-test`):** `cargo test --locked`.

### Validación de Build de Tauri (`desktop/`)

- **Tauri Build (`tauri-build`):** se ejecuta en `ubuntu-latest`, `macos-latest` y `windows-latest` para pushes a `main` y PRs hacia `main`. Instala los prerrequisitos del sistema operativo, cachea artefactos de npm y Cargo, y ejecuta `npm run tauri build` sin credenciales de firma ni notarización.

---

## 4. Comandos Locales para Reproducir el CI

### Frontend (`desktop/`)

```bash
cd desktop

npm ci
npm run lint
npm run format:check
npm run typecheck
npm run test -- --run --passWithNoTests
npm run build
```

### Rust (`desktop/src-tauri/`)

```bash
cd desktop/src-tauri

cargo fmt --all -- --check
cargo check --locked
cargo clippy --all-targets --all-features -- -D warnings
cargo test --locked
```

### Build Completo de Tauri (`desktop/`)

```bash
cd desktop
npm run tauri build
```

---

## 5. Configuración Requerida en GitHub y Protección de Ramas

Configura manualmente lo siguiente en **GitHub Repository Settings**:

1. **Crear la rama `develop`** (si aún no existe) a partir de `main`.
2. **Habilitar Dependency Graph y Dependabot alerts** en **Settings -> Code security and analysis** (requerido por `actions/dependency-review-action` y `dependabot.yml`).
3. **Branch Protection / Rulesets para `develop`**:
   - Requerir un Pull Request antes de hacer merge.
   - Requerir que pasen los siguientes status checks antes del merge (rama actualizada):
     - `Frontend Lint`
     - `Frontend Format`
     - `Frontend Typecheck`
     - `Frontend Tests`
     - `Frontend Build`
     - `Rust Format`
     - `Rust Check`
     - `Rust Clippy`
     - `Rust Tests`
     - `Security Audit - npm`
     - `Security Audit - Cargo`
     - `Dependency Review`
4. **Branch Protection / Rulesets para `main`**:
   - Requerir un Pull Request antes de hacer merge.
   - Requerir todos los status checks listados para `develop`, **más**:
     - `Tauri Build (ubuntu-latest)`
     - `Tauri Build (macos-latest)`
     - `Tauri Build (windows-latest)`
   - Restringir force pushes y eliminación de la rama.
5. **Permisos de Actions**:
   - En **Settings -> Actions -> General**, mantener los permisos de `GITHUB_TOKEN` en **Read repository contents and packages permissions** por defecto.

---

## 6. Política de Seguridad

- **npm audit (`security.yml`):** ejecuta `npm audit --omit=dev --audit-level=high`. Falla únicamente ante vulnerabilidades `high` o `critical` en dependencias de producción; los avisos `low` y `moderate` no rompen el CI. Nunca ejecuta `npm audit fix` automáticamente.
- **Cargo audit (`security.yml`):** ejecuta `rustsec/audit-check` sobre `desktop/src-tauri/Cargo.lock`.
- **Dependency Review (`dependency-review.yml`):** bloquea PRs que introduzcan dependencias con vulnerabilidades de severidad `high` o `critical` (`fail-on-severity: high`).
- **Fijado de Actions y seguridad en forks:** todas las actions están fijadas a commit SHAs de 40 caracteres, no se almacenan secretos en los workflows y los jobs solo solicitan `contents: read`.

---

## 7. Solución de Fallos Comunes

- **ESLint `react-hooks/set-state-in-effect`:** corregir llamadas síncronas a `setState` dentro de `useEffect` (por ejemplo, `desktop/src/components/ui/carousel.tsx` y `desktop/src/hooks/use-mobile.ts`).
- **TypeScript `TS5101` (`baseUrl` deprecado en TS 6.0):** eliminar `baseUrl` o agregar `"ignoreDeprecations": "6.0"` en `desktop/tsconfig.json`.
- **Prettier falla sobre archivos generados:** verificar que `desktop/.prettierignore` excluya `dist/`, `node_modules/`, `src-tauri/target/` y `src-tauri/gen/`. Ejecutar `npm run format` en `desktop/` para formatear los archivos fuente.
- **Clippy `unused_dependencies` o `-D warnings`:** eliminar crates sin usar de `desktop/src-tauri/Cargo.toml` o integrarlos donde corresponda.
- **Fallos con `--locked` en jobs de Rust:** ejecutar `cargo check` localmente dentro de `desktop/src-tauri/` y commitear el `Cargo.lock` actualizado si cambió `Cargo.toml`.

---

## 8. Cómo Agregar Nuevos Checks

1. Agregar un nuevo job independiente en `.github/workflows/ci.yml` (o un nuevo workflow si tiene un disparador o programación distinta).
2. Definir explícitamente `permissions: contents: read`, `timeout-minutes` y `defaults.run.working-directory`.
3. Fijar cualquier nueva GitHub Action a su commit SHA completo de 40 caracteres.
4. Agregar el `name` del job a los required status checks en la protección de ramas de GitHub y actualizar las tablas en `docs/CI-CD.md`.
