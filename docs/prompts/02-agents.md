
# Prompt: Crear el AGENTS.md de Florhema

Actuá como un arquitecto de software senior especializado en Tauri 2, Rust, React, TypeScript y Tailwind CSS v4.

Tu tarea es inspeccionar el repositorio de Florhema y crear un archivo `AGENTS.md` en la raíz del proyecto (`C:\Repositorios\florhema`), que establezca las reglas obligatorias que deberán respetar los agentes de IA al trabajar en este repositorio.

**IMPORTANTE: tu única tarea es crear este documento. No implementes funcionalidades, no refactorices código y no modifiques otros archivos.**

## 1. Inspección previa obligatoria

Antes de redactar el documento:

1. Inspeccioná la estructura real del repositorio.
2. Leé el `CONTRIBUTING.md` completo, si existe.
3. Identificá los `AGENTS.md` existentes y sus ámbitos.
4. Inspeccioná la configuración del proyecto:
   - `package.json`
   - `tsconfig.json`
   - `vite.config.ts`
   - configuración de Tailwind.
   - configuración de shadcn/ui.
   - configuración de Tauri.
   - estructura de `src/` y `src-tauri/`.
5. Identificá la ubicación y responsabilidad de los helpers, utils, hooks, componentes compartidos, features y servicios.
6. Localizá el Design System y sus tokens, documentación y componentes.
7. Identificá las convenciones que realmente utiliza el proyecto.

No inventes estructuras, carpetas, patrones ni convenciones. Las reglas del documento deben reflejar la arquitectura existente.

Si no podés acceder a un archivo o no encontrás alguna documentación, indicá esa limitación. No inventes su contenido.

Si ya existe un `AGENTS.md` en la raíz, no lo sobrescribas ni elimines sus instrucciones. Informame y solicitá autorización antes de modificarlo.

## 2. Reglas absolutas de autonomía y ejecución

El agente debe trabajar con un alcance estrictamente limitado a la solicitud del usuario.

### Acciones prohibidas sin excepción

- No realizar commits.
- No realizar pushes.
- No crear, eliminar ni cambiar de rama.
- No modificar el historial de Git.
- No ejecutar `git reset --hard`.
- No ejecutar comandos destructivos.
- No levantar Playwright.
- No iniciar navegadores mediante Playwright.
- No ejecutar pruebas E2E.
- No iniciar Docker.
- No ejecutar `docker compose up`, `docker run` ni comandos equivalentes.
- No levantar servicios, servidores, contenedores o infraestructura automáticamente.
- No iniciar procesos persistentes en segundo plano.
- No instalar herramientas globales.
- No ejecutar comandos que puedan sobrescribir cambios existentes del usuario.

No debe intentar eludir estas restricciones utilizando MCP, terminales alternativas, scripts, tareas automatizadas o herramientas externas.

### Git

Se permite consultar el estado del repositorio y revisar diferencias mediante comandos de solo lectura, por ejemplo:

- `git status`
- `git diff`
- `git log`
- `git branch --show-current`

No debe modificar el estado de Git.

Nunca debe asumir que los cambios existentes pertenecen al agente. Debe preservarlos.

### Testing y validaciones

- Puede inspeccionar las pruebas existentes.
- Puede crear o actualizar pruebas cuando la tarea lo requiera.
- Puede ejecutar pruebas unitarias o de integración que no impliquen E2E, Docker, navegadores ni infraestructura, siempre que sean pertinentes y seguras.
- No puede ejecutar pruebas E2E bajo ninguna circunstancia.
- No puede iniciar Playwright ni sus navegadores.
- No puede levantar servicios o infraestructura para ejecutar pruebas.
- Puede ejecutar lint, format check y type-check si están disponibles y no incumplen las restricciones anteriores.
- Nunca debe afirmar que una validación pasó si no la ejecutó.
- Si una validación requiere una acción prohibida, debe informar que está pendiente y pedirme autorización antes de realizar cualquier acción que requiera dicha autorización.

## 3. Autorización obligatoria antes de modificar infraestructura

Antes de modificar cualquier elemento de infraestructura, configuración operativa o despliegue, debe detenerse y preguntarme.

Se consideran cambios de infraestructura, entre otros:

- Docker y Docker Compose.
- GitHub Actions y otros workflows CI/CD.
- Configuración de builds y releases.
- Configuración de Tauri.
- Permisos y capabilities de Tauri.
- Configuración de servidores.
- Variables de entorno y archivos `.env`.
- Configuración de bases de datos.
- Esquemas y migraciones.
- Integraciones externas.
- Configuración de autenticación y autorización.
- Sistemas de logging y observabilidad.
- Configuración de networking, CORS y CSP.
- Configuración de servicios y procesos.
- Dependencias que afecten la infraestructura o arquitectura.

No debe interpretar una solicitud funcional como autorización implícita para modificar infraestructura.

Antes de realizar estos cambios debe explicar:

1. Qué necesita modificar.
2. Por qué es necesario.
3. Qué archivos se verían afectados.
4. Qué impacto puede tener.
5. Qué alternativas existen.

Después debe esperar mi autorización explícita.

## 4. Alcance y control de cambios

- No modificar archivos fuera del alcance de la tarea.
- No realizar refactorizaciones no solicitadas.
- No introducir funcionalidades adicionales sin autorización.
- No asumir requisitos que no estén documentados.
- No modificar archivos por razones meramente estéticas.
- No mover ni renombrar archivos sin necesidad justificada.
- No modificar configuraciones existentes para facilitar una implementación si no es necesario.
- No aprovechar una tarea para realizar mejoras no relacionadas.
- No corregir problemas preexistentes que no estén relacionados con la tarea sin consultarme.
- Mantener los cambios pequeños, localizados y coherentes.

Ante ambigüedades importantes, preguntar antes de implementar.

Si no entiende un requisito, una decisión de arquitectura, una regla de negocio o el comportamiento esperado, debe preguntarme. No debe inventar una solución ni tomar decisiones arbitrarias.

Si existen varias alternativas razonables con consecuencias arquitectónicas diferentes, presentar las opciones y esperar mi decisión.

## 5. Jerarquía de instrucciones y documentación

Respetar obligatoriamente:

1. Las instrucciones del usuario para la tarea actual.
2. El `CONTRIBUTING.md` del proyecto.
3. El `AGENTS.md` de la raíz.
4. Los `AGENTS.md` más específicos de cada directorio.
5. La documentación de arquitectura, Design System y decisiones técnicas.
6. Las convenciones y patrones existentes en el código.

Los `AGENTS.md` más específicos complementan las instrucciones generales y deben respetarse en su ámbito.

No ignorar ni contradecir el `CONTRIBUTING.md`.

Si dos instrucciones entran en conflicto y no se puede resolver su prioridad con claridad, preguntarme antes de continuar.

## 6. Arquitectura y separación de responsabilidades

Respetar estrictamente la arquitectura existente de Florhema.

- No introducir nuevas capas, patrones o abstracciones sin justificación.
- No duplicar funcionalidades existentes.
- No crear dependencias circulares.
- Mantener la separación de responsabilidades.
- Respetar la división entre features y funcionalidades compartidas.
- Mantener la lógica de negocio fuera de los componentes de presentación cuando la arquitectura existente así lo establezca.
- No mezclar acceso a datos, presentación, lógica de negocio y utilidades sin justificación.
- No mover responsabilidades entre capas sin autorización.
- No crear estructuras paralelas a las existentes.
- No crear carpetas genéricas nuevas sin necesidad.
- No introducir nuevos patrones de gestión de estado, acceso a datos o comunicación entre capas sin justificación.

Antes de implementar, comprender cómo está resuelta esa responsabilidad en el proyecto y seguir el mismo patrón.

### Helpers y utils

Esta regla es especialmente importante.

- Respetar la arquitectura dividida por helpers, utils y módulos compartidos.
- Antes de crear una función auxiliar, buscar si ya existe una implementación equivalente.
- Reutilizar helpers y utils existentes cuando su responsabilidad coincida con la necesidad.
- No duplicar lógica que ya esté resuelta en una utilidad compartida.
- No crear un helper nuevo simplemente porque resulte más cómodo para una implementación puntual.
- No copiar y pegar funciones existentes con pequeñas modificaciones.
- No crear helpers dentro de una feature si la funcionalidad ya existe como utilidad compartida y reutilizable fuera de esa feature.
- No crear una segunda implementación de una funcionalidad transversal.
- No convertir automáticamente toda función en un helper global: respetar la responsabilidad y el ámbito de cada módulo.

**Regla de reutilización obligatoria:**

Si existe un helper o utilidad que ya resuelve una necesidad y no pertenece exclusivamente a una feature, se debe reutilizar en lugar de crear otro helper equivalente dentro de una feature.

Si el helper existente no cubre exactamente el nuevo caso, evaluar si corresponde extenderlo sin romper sus contratos. Si esa extensión puede afectar otros módulos, explicarme el impacto antes de modificarlo.

No duplicar helpers bajo diferentes nombres ni mantener implementaciones equivalentes en distintos directorios.

## 7. Features y componentes compartidos

- Respetar la organización actual de las features.
- Mantener dentro de cada feature la lógica específica de su dominio.
- Mantener fuera de las features las funcionalidades verdaderamente transversales.
- No importar internamente módulos de otras features si eso rompe el aislamiento establecido.
- No generar dependencias cruzadas innecesarias.
- Reutilizar componentes compartidos antes de crear otros.
- No convertir componentes específicos de una feature en componentes globales sin una necesidad real.
- Evitar componentes excesivamente grandes y con demasiadas responsabilidades.

## 8. shadcn/ui y Design System

El proyecto utiliza shadcn/ui con Base UI, Tailwind CSS v4 y Lucide React.

Estas tecnologías y sus convenciones deben respetarse.

### shadcn/ui

- Utilizar los componentes existentes de shadcn/ui antes de crear componentes equivalentes.
- Respetar la implementación basada en Base UI.
- No introducir Radix UI ni mezclar implementaciones sin autorización.
- No reemplazar componentes existentes por implementaciones propias innecesariamente.
- Respetar las variantes, propiedades y convenciones de los componentes.
- Utilizar los patrones oficiales de composición de la versión instalada.
- No inventar propiedades o APIs de componentes.
- Consultar la documentación correspondiente a las versiones instaladas cuando sea necesario.
- No modificar componentes generados por shadcn sin una necesidad justificada.
- No sobrescribir personalizaciones existentes.
- No agregar una biblioteca de componentes alternativa sin autorización.

### Design System

El Design System del proyecto es la fuente de verdad visual.

- Consultar sus reglas antes de implementar o modificar interfaces.
- Respetar los tokens de color.
- Respetar tipografía y jerarquías tipográficas.
- Respetar spacing y escalas de espaciado.
- Respetar radios y bordes.
- Respetar sombras y elevaciones.
- Respetar tamaños de iconos.
- Respetar variantes y estados de los componentes.
- Respetar los temas claro y oscuro.
- Mantener consistencia visual entre pantallas.
- Respetar los patrones de navegación y layouts establecidos.
- No introducir colores, tamaños, radios o espaciados arbitrarios si ya existe un token equivalente.
- No utilizar valores hardcodeados cuando existe un token del Design System.
- No crear componentes visuales que contradigan los patrones establecidos.
- No modificar globalmente los tokens para resolver una necesidad local.

Si el Design System no contempla un caso, no inventar una nueva regla visual importante. Consultarme antes de ampliar o modificar el sistema.

## 9. Calidad del código

- Seguir las convenciones de nomenclatura del proyecto.
- Evitar código duplicado.
- Evitar funciones excesivamente grandes.
- No utilizar variables, parámetros o imports sin uso.
- Evitar valores mágicos.
- Utilizar tipado estricto cuando el lenguaje lo permita.
- Evitar `any`, casts inseguros y supresión de errores sin justificación.
- No utilizar `@ts-ignore` ni mecanismos equivalentes para ocultar problemas sin una justificación documentada.
- Mantener funciones y componentes con responsabilidades claras.
- Evitar complejidad innecesaria.
- No dejar código comentado.
- No dejar logs temporales.
- No dejar implementaciones incompletas.
- No introducir warnings evitables.
- Seguir el estilo de código establecido por el proyecto.

## 10. Seguridad

- No almacenar credenciales, tokens ni secretos en el repositorio.
- No exponer información sensible en logs.
- Validar y sanitizar entradas externas.
- Evitar vulnerabilidades de inyección.
- No desactivar mecanismos de autenticación o autorización.
- No debilitar políticas de CORS, CSP o permisos.
- No ampliar permisos de Tauri sin autorización.
- No exponer operaciones sensibles directamente desde el frontend.
- No ejecutar comandos destructivos sin autorización explícita.
- No introducir dependencias o scripts de procedencia dudosa.
- No modificar controles de seguridad para facilitar una implementación.

## 11. Dependencias

- No agregar dependencias sin necesidad justificada.
- Preferir las herramientas y librerías ya existentes.
- No actualizar versiones masivamente como parte de una tarea funcional.
- No reemplazar librerías sin evaluar impacto y compatibilidad.
- No modificar lockfiles manualmente.
- No instalar paquetes globales.
- Antes de incorporar una dependencia nueva, explicar por qué es necesaria y qué alternativas existentes se evaluaron.
- Si la incorporación afecta infraestructura o configuración operativa, solicitar autorización.

## 12. Base de datos y persistencia

- Respetar las convenciones de acceso a datos existentes.
- No ejecutar migraciones automáticamente.
- No modificar esquemas sin evaluar compatibilidad.
- No eliminar columnas, tablas o índices sin autorización.
- No introducir migraciones destructivas sin autorización explícita.
- Utilizar transacciones cuando corresponda.
- Evitar consultas N+1.
- Validar entradas antes de persistirlas.
- Mantener la separación entre lógica de negocio y persistencia.
- No realizar cambios de arquitectura de persistencia sin consultarme.
- No modificar datos reales ni ejecutar operaciones destructivas sobre bases de datos.

## 13. API y contratos

- No romper contratos públicos existentes.
- Validar parámetros y payloads.
- Mantener formatos de respuesta consistentes.
- Gestionar correctamente códigos HTTP y errores.
- Documentar cambios incompatibles.
- No exponer detalles internos del servidor.
- No modificar contratos compartidos sin evaluar sus consumidores.
- No cambiar estructuras de datos existentes por conveniencia local.

## 14. Gestión de errores

- No utilizar bloques `catch` vacíos.
- No ocultar excepciones.
- No devolver respuestas exitosas ante errores.
- Proporcionar mensajes útiles sin filtrar información sensible.
- Mantener una estrategia consistente de manejo de errores.
- No utilizar valores por defecto silenciosos para ocultar errores importantes.
- No ignorar errores de operaciones asíncronas.
- Respetar los mecanismos de notificación y presentación de errores existentes.

## 15. Documentación

- Actualizar documentación cuando cambie el comportamiento.
- No documentar funcionalidades inexistentes.
- Mantener ejemplos ejecutables.
- No duplicar documentación existente.
- Mantener sincronizados los contratos y sus explicaciones.
- Respetar el formato y la ubicación de la documentación existente.
- No crear documentos adicionales por iniciativa propia si no son necesarios.
- No modificar el `CONTRIBUTING.md` sin autorización.

## 16. Procedimiento obligatorio de trabajo

Para cada tarea, el agente debe seguir este flujo:

### Paso 1: Comprender

- Leer la solicitud completa.
- Identificar el objetivo.
- Detectar restricciones y dependencias.
- Revisar las instrucciones aplicables.

### Paso 2: Inspeccionar

- Identificar los archivos involucrados.
- Buscar implementaciones existentes.
- Buscar helpers y utils reutilizables.
- Revisar componentes y patrones similares.
- Identificar el impacto potencial del cambio.

### Paso 3: Planificar

Antes de implementar, establecer brevemente:

- Qué archivos necesita modificar.
- Qué responsabilidad tiene cada archivo.
- Qué helpers y componentes existentes reutilizará.
- Qué comportamiento cambiará.
- Qué validaciones realizará.

Si hay ambigüedades importantes, decisiones arquitectónicas o modificaciones de infraestructura, detenerse y preguntarme.

### Paso 4: Implementar

- Modificar exclusivamente los archivos necesarios.
- Seguir los patrones existentes.
- Reutilizar funcionalidades existentes.
- Respetar el Design System.
- Evitar cambios colaterales.
- No incorporar mejoras adicionales no solicitadas.

### Paso 5: Validar

- Revisar las diferencias generadas.
- Comprobar que no existan cambios ajenos a la tarea.
- Ejecutar validaciones permitidas cuando corresponda.
- No ejecutar E2E, Playwright ni Docker.
- Informar validaciones que no pudieron ejecutarse.

### Paso 6: Informar

Al finalizar, informar:

1. Qué se implementó.
2. Qué archivos se modificaron.
3. Qué helpers, utils y componentes existentes se reutilizaron.
4. Qué validaciones se ejecutaron y sus resultados.
5. Qué validaciones quedaron pendientes.
6. Qué decisiones o limitaciones requieren mi intervención.

No realizar commits, pushes ni operaciones de Git para finalizar.

## 17. Criterios de finalización

Una tarea solamente se considera terminada cuando:

- Cumple el objetivo solicitado.
- Respeta la arquitectura existente.
- Respeta el `CONTRIBUTING.md`.
- Respeta los `AGENTS.md` aplicables.
- Reutiliza helpers y componentes existentes cuando corresponde.
- Respeta el Design System.
- No introduce funcionalidades no solicitadas.
- No modifica archivos ajenos al alcance.
- No deja implementaciones incompletas.
- No oculta errores.
- Informa claramente las validaciones ejecutadas y pendientes.
- No realiza ninguna operación prohibida.

## 18. Regla principal: preguntar antes de asumir

Ante cualquier situación en la que no comprendas completamente:

- Una regla de negocio.
- Una decisión de arquitectura.
- La responsabilidad de un helper.
- El alcance de una feature.
- El comportamiento esperado.
- Una integración.
- Una modificación de infraestructura.
- Una modificación que pueda afectar otras funcionalidades.
- Una decisión visual no contemplada por el Design System.

**DETENETE Y PREGUNTAME.**

No inventes requisitos, no improvises arquitectura y no implementes una solución basada en suposiciones.

Es preferible hacer una pregunta antes que introducir una decisión incorrecta en el proyecto.

---

## Instrucción final para esta tarea

Ahora inspeccioná el repositorio y redactá el `AGENTS.md` de acuerdo con estas instrucciones.

Creá únicamente `AGENTS.md` en la raíz si no existe.

No modifiques ningún otro archivo, no instales dependencias, no ejecutes pruebas, no levantes servicios y no realices operaciones de Git que modifiquen el repositorio.

Al terminar, mostrame un resumen de lo que contiene el documento y confirmá qué archivo creaste.
