---
paths:
  - "apps/api/**"
  - "packages/db/**"
---

# Convenciones backend (se carga al tocar apps/api/ o packages/db/)

Backend Node/TypeScript + Drizzle ORM + PostgreSQL (Supabase). Sirve al móvil y
sincroniza Polar AccessLink (guarda el `client_secret`, recibe webhooks e
ingiere el histórico — ver CLAUDE.md §7).

- Toda entrada de API se valida con **Zod por allow-list** antes de tocar la
  BD; se rechaza lo no esperado. Nunca confiar en el cliente. Los esquemas Zod
  compartidos con el móvil viven en `packages/shared`.
- **Invariantes fuertes → constraint en BD**, no solo en código: no-solape con
  `EXCLUDE USING gist` (extensión `btree_gist`), unicidad con `UNIQUE`,
  rangos con `CHECK`. El test verifica la constraint con una violación directa
  en BD, no solo la lógica de la API. (Ej. aquí: unicidad de una muestra de
  sueño/ejercicio por fecha para que la ingesta sea idempotente.)
- **Concurrencia / ingesta idempotente:** la sincronización de Polar puede
  reentrar (polling + webhook a la vez). Upsert por clave natural o
  `SELECT ... FOR UPDATE` + test del caso concurrente; nunca duplicar registros.
- **Retención de Polar (~28-30 días):** la API es la fuente efímera; el histórico
  es NUESTRO. La ingesta escribe siempre en BD y nunca depende de que el dato
  siga disponible en Polar.
- **Migraciones:** nunca editar una ya aplicada; crear una nueva. Toda
  migración destinada a producción deja un **SQL idempotente copiable** en
  `docs/` y su estado (PENDIENTE/APLICADA) en `docs/ESTADO-SESION.md`.
- **Cambios de esquema sobre datos existentes:** regla de transición explícita
  (defaults/fallbacks para filas viejas); el deploy de código puede llegar
  antes que la migración y el endpoint no debe romperse en 500.
- Datos con valor de registro histórico (muestras ya ingeridas): soft delete /
  anulación, nunca borrado físico — el borrado destruye trazabilidad y no se
  puede re-descargar de Polar pasada su ventana de retención.
- Campos sensibles (datos de salud, tokens OAuth de Polar — ver CLAUDE.md §7)
  cifrados en reposo (AES-256-GCM, clave en `ENCRYPTION_KEY`). Endpoints
  protegidos con `API_AUTH_TOKEN` aunque sea 1 usuario: el backend no queda
  abierto a internet.
- Fechas/rangos: cuidado con la zona horaria (usar TZ explícita del negocio si
  el corte diario/mensual importa) y con `setMonth` (rollover de fin de mes).
- Queries parametrizadas siempre (el ORM las genera; jamás concatenar SQL).
  Secretos solo de `process.env` (backend); nunca en el bundle del móvil.
