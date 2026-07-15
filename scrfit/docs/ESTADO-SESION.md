# Estado del proyecto — punto de retomada

> Handoff para continuar tras un `/clear` o cambio de sesión. Se ACTUALIZA,
> no se duplica. Última actualización: 2026-07-15.
> Rama de trabajo: `main` (los PR se mergean a `main`).

## Qué es
SCRFit — app móvil PERSONAL (React Native + Expo, objetivo Android) que lee mis
datos de Polar (Polar Flow) vía la API AccessLink y los muestra a mi medida:
descanso/sueño y mi deporte (correr, boxeo, gimnasio). Backend Node/TS + Drizzle
+ Postgres (Supabase) que sincroniza Polar y guarda el histórico. Uso personal,
1 usuario. Estándar del kit: TDD estricto, Spec-Driven, subagentes, Lobo
verificador, OWASP/RGPD.

## EN PRODUCCIÓN
- App: <sin desplegar aún> (Expo / build personal Android — `eas build -p android`).
- Backend: <sin desplegar aún>.
- BD: <proyecto Supabase pendiente de crear>.
- Variables configuradas en el entorno: <ninguna aún — ver lista en CLAUDE.md §7>.

## Pendientes críticos ⏳
- **Arranque del andamio del proyecto**: este repo `scrfit/` es solo el andamio
  (CLAUDE.md + reglas + handoff). Falta scaffolding real del monorepo
  (`apps/mobile`, `apps/api`, `packages/db`, `packages/shared`), instalar el
  motor como plugin (`/plugin marketplace add Yancros/scrstandard` +
  `/plugin install scrstandard@scr`) y la primera spec con `/nueva-spec`.
- **Registrar el cliente OAuth de Polar** en admin.polaraccesslink.com (self-serve)
  y decidir **AccessLink v3 vs v4** antes de la spec de ingesta.

## Hitos completados (todos con Lobo PASA y mergeados a main)
- _(ninguno todavía — proyecto recién arrancado)_

Estado: **0 tests** (aún no hay código de producción).

## Roadmap acordado (siguiente trabajo)
1. Decidir AccessLink v3 vs v4 y registrar el cliente OAuth.
2. `/nueva-spec` — OAuth con Polar + ingesta idempotente de sueño y ejercicios
   (guardando histórico; recordar retención ~28-30 días de Polar).
3. Pantallas base del móvil (descanso + deporte acotado).

> Sin sprint siguiente cerrado más allá de esto: no se asume trabajo nuevo sin
> que yo lo pida (§1.4).

## Decisiones vigentes del cliente
- Proyecto personal, 1 usuario. No es producto replicable (por ahora).
- Plataforma objetivo: Android; iOS aplazado (Expo lo deja abierto).
- Deporte acotado a Correr · Boxeo · Gimnasio (+ Otros), vía config/seed.
- Telemetría en vivo del dispositivo (SDK BLE): fuera de alcance; solo AccessLink.
- Sin app para terceros, sin pasarela de pago, sin push a terceros.

## Deuda técnica anotada (no bloquea)
- _(vacío — aún no hay implementación)_

## Cómo levantar el entorno local
```bash
# En la raíz del monorepo (una vez creado el scaffolding):
npm install                       # instala todos los workspaces

# Backend (apps/api):
npm run db:generate               # genera migraciones Drizzle desde el esquema
npm run db:migrate                # aplica migraciones a la BD
npm run test                      # Vitest (lógica/backend)
npm run dev                       # arranca el backend

# Móvil (apps/mobile):
npx expo start                    # arranca Metro / Expo Go
npm run test                      # jest-expo (componentes)
eas build -p android              # build personal Android (APK)
```

## Estructura
```
/apps/mobile     Expo (app/ [Expo Router], components/, lib/)
/apps/api        backend: rutas API, sincronización Polar, negocio
/packages/db     Drizzle: esquema y migraciones
/packages/shared tipos y esquemas Zod compartidos móvil↔backend
/specs · /docs   specs EARS · handoff y SQL idempotente
```

## Prompt de retomada sugerido (pegar tras el /clear)
> "Lee `docs/ESTADO-SESION.md`. Estamos en SCRFit (app personal de mis datos de
> Polar). Pendiente crítico: arrancar el andamio del monorepo y registrar el
> cliente OAuth de Polar. No arranques ninguna spec sin que la apruebe yo."
