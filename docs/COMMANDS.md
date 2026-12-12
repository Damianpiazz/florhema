# Development Commands

Comandos de desarrollo, calidad, testing y compilación para Florhema Desktop.

## Frontend - NPM

| Comando | Descripción |
|---|---|
| `npm install` | Instalar dependencias |
| `npm run dev` | Iniciar Vite |
| `npm run build` | Compilar frontend |
| `npm run preview` | Previsualizar build |

## ESLint

| Comando | Descripción |
|---|---|
| `npm run lint` | Analizar código |
| `npm run lint:fix` | Corregir errores automáticamente |

## Prettier

| Comando | Descripción |
|---|---|
| `npm run format` | Formatear archivos |
| `npm run format:check` | Comprobar formato sin modificar archivos |

## Testing

| Comando | Descripción |
|---|---|
| `npm run test` | Ejecutar tests |
| `npm run test:watch` | Ejecutar tests en modo watch |
| `npm run test:coverage` | Generar reporte de cobertura |

> Los comandos de testing requieren tener configurado Vitest y sus scripts correspondientes en `package.json`.

## Tauri 2

| Comando | Descripción |
|---|---|
| `npm run tauri dev` | Ejecutar aplicación en desarrollo |
| `npm run tauri build` | Compilar aplicación para producción |
| `npm run tauri info` | Consultar información del entorno |
| `npm run tauri icon` | Generar iconos de aplicación |

## Rust - Backend

Ejecutar desde `desktop/src-tauri/`.

| Comando | Descripción |
|---|---|
| `cargo check` | Comprobar compilación |
| `cargo build` | Compilar backend |
| `cargo build --release` | Compilar versión optimizada |
| `cargo test` | Ejecutar tests |
| `cargo fmt` | Formatear código |
| `cargo fmt --check` | Comprobar formato |
| `cargo clippy` | Analizar código y detectar problemas |

## Quality Check

Ejecutar antes de realizar un commit:

```bash
npm run lint
npm run format:check
npm run build

cd src-tauri
cargo fmt --check
cargo clippy
cargo test
```

## Production Build

Desde la raíz de `desktop/`:

```bash
npm run tauri build
```

Esto genera los instaladores y artefactos de distribución para la plataforma de compilación.