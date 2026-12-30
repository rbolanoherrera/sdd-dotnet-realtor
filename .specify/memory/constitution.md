<!--
Informe de impacto de sincronización
Cambio de versión: plantilla sin versión → 1.0.0
Principios modificados: marcadores de plantilla → cinco principios fundacionales
Secciones añadidas: Restricciones arquitectónicas y tecnológicas; Flujo de desarrollo y calidad
Secciones eliminadas: ninguna
Pendientes: confirmar la fecha original de ratificación.
-->

# Constitución de RealtorSpecKit

## Principios fundamentales

### I. Desarrollo guiado por especificaciones
Toda funcionalidad DEBE estar descrita en una especificación aprobada antes de implementarse.
Las especificaciones vigentes en `specs/` son la fuente de verdad; el plan y las tareas deben
mantener trazabilidad con ellas. No se implementan cambios sin una tarea explícita y cada tarea
se marca completa únicamente después de verificarla.

### II. Backend por slices verticales
El backend DEBE usar ASP.NET Core Minimal APIs y arquitectura por slices verticales. Cada slice
agrupa el endpoint y los elementos propios de su caso de uso, con dependencias explícitas y
responsabilidad acotada. Los controllers no están permitidos. La comunicación entre módulos
requiere contratos públicos explícitos; no se deben crear abstracciones compartidas sin una
necesidad aprobada por la especificación.

### III. Frontend con Blazor
La interfaz DEBE implementarse como Blazor Web App con Razor Components. Los componentes
presentan y coordinan la UI; las reglas de negocio y la persistencia permanecen fuera de ellos.
El frontend consume el backend mediante contratos tipados y Refit, no mediante solicitudes
HTTP directas desde componentes.

### IV. Persistencia explícita y versionada
La persistencia DEBE usar EF Core con PostgreSQL mediante Npgsql. Cada entidad persistente tendrá
su configuración `IEntityTypeConfiguration<T>` separada. Los cambios de esquema se entregan
mediante migraciones versionadas, trazadas a tareas y revisadas antes de completarlas. Los seeds
deben ser idempotentes y seguir el mecanismo centralizado aprobado por el proyecto.

### V. Calidad, seguridad y simplicidad
Todo cambio DEBE incluir verificaciones proporcionales al comportamiento que modifica y pasar las
pruebas, compilaciones y validaciones pertinentes antes de completarse. Los errores deben
mostrarse explícitamente; no se permiten fallos silenciosos ni respuestas de éxito simuladas.
Se elige la solución más simple que cumpla la especificación, sin dependencias ni complejidad
innecesarias.

## Restricciones arquitectónicas y tecnológicas

- La solución usa .NET 11, ASP.NET Core Minimal APIs, Blazor Web App, EF Core, PostgreSQL con
  Npgsql y Refit para la comunicación tipada entre frontend y backend.
- La arquitectura del backend se organiza por slices verticales; no se introducen controllers ni
  una arquitectura paralela.
- Las configuraciones de EF Core se mantienen fuera de `OnModelCreating`, se descubren por
  ensamblado y los cambios de modelo se acompañan de migraciones cuando corresponda.
- La inicialización de bases relacionales aplica migraciones pendientes mediante el flujo
  centralizado de la aplicación. La creación del esquema no se sustituye por `EnsureCreated`
  en proveedores relacionales.
- El CSS propio se centraliza en `wwwroot/app.css`. No se agregan frameworks CSS ni estilos
  inline; el diseño debe reutilizar tokens y clases compartidas.
- Las decisiones arquitectónicas que cambien estos límites requieren una especificación y una
  enmienda aprobada de esta constitución.

## Flujo de desarrollo y calidad

- Cada iniciativa sigue, en orden, `speckit.specify`, `speckit.plan`, `speckit.tasks` y
  `speckit.implement`. Se agregan aclaración o análisis cuando el alcance o el impacto lo
  requieran.
- Cada iniciativa contiene exactamente `spec.md`, `plan.md` y `tasks.md` dentro de su directorio
  canónico en `specs/`. No se crean specs dentro de `.specify/`.
- Antes de implementar se revisan la especificación, el plan y las tareas; se trabaja solo en
  tareas pendientes y dentro del alcance aprobado.
- Los cambios de código, configuración, persistencia y UI deben estar trazados a tareas. No se
  alteran scripts upstream de Spec Kit ni se crean archivos no autorizados por la tarea.
- La verificación cubre el comportamiento afectado: pruebas enfocadas, compilación y validación
  del contrato o del flujo pertinente. Los cambios de persistencia incluyen revisión de la
  migración; los cambios de UI respetan accesibilidad y estados de pantalla aplicables.

## Gobernanza

Esta constitución prevalece sobre convenciones locales incompatibles. Toda propuesta de enmienda
debe describir el motivo, el alcance y el impacto sobre especificaciones, planes, tareas y código.
La enmienda requiere aprobación humana antes de cambiar reglas vigentes. El trabajo posterior
debe actualizar los artefactos afectados antes de implementar cambios que dependan de la nueva
regla.

La versión usa SemVer: MAJOR para cambios incompatibles o eliminación de principios, MINOR para
nuevos principios o requisitos materiales y PATCH para aclaraciones sin cambio de obligación.
La versión y la fecha de enmienda se actualizan con cada cambio aprobado.

Las revisiones de cambios y las verificaciones automatizadas deben confirmar la trazabilidad con
la especificación y el cumplimiento de esta constitución. Toda excepción debe aprobarse y quedar
documentada en la especificación y las tareas aplicables.

**Versión**: 1.0.0 | **Ratificada**: TODO(RATIFICATION_DATE): confirmar fecha de aprobación inicial | **Última enmienda**: 2026-12-29
