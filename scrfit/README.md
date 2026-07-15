# SCRFit — andamio de proyecto

Andamio (scaffold) del estándar `Yancros/scrstandard` adaptado para **SCRFit**:
app móvil personal (React Native + Expo, Android) que lee mis datos de Polar
(AccessLink) — descanso/sueño y deporte (correr, boxeo, gimnasio).

Esto contiene **solo la parte de andamio** (equivalente a
`bootstrap.sh --scaffold-only`), con la §7 rellena y las reglas adaptadas a móvil:

```
CLAUDE.md              Constitución del proyecto (§1-6 universales + §7 SCRFit)
.claude/rules/         Reglas por ruta adaptadas a Expo/backend
docs/ESTADO-SESION.md  Handoff persistente (sobrevive a /clear)
specs/                 Specs EARS (se crean con /nueva-spec)
```

## Arranque

Este andamio está pensado para vivir en un repo propio de SCRFit. Pasos:

1. **Motor (plugin)** — instalar una vez en el proyecto (Vía A del README del estándar):
   ```
   /plugin marketplace add Yancros/scrstandard
   /plugin install scrstandard@scr
   ```
2. **Scaffolding del monorepo**: crear `apps/mobile` (Expo), `apps/api` (backend
   Node/TS), `packages/db` (Drizzle) y `packages/shared` (tipos + Zod).
3. **Polar**: registrar el cliente OAuth en admin.polaraccesslink.com (self-serve)
   y decidir AccessLink v3 vs v4.
4. **Primera spec** con `/nueva-spec` (OAuth + ingesta idempotente). El humano
   aprueba spec y plan antes de la primera línea de código.

> El motor (skills, subagentes, hooks) NO se copia aquí: viaja como plugin y se
> actualiza con `/plugin update`. Las reglas por ruta y el CLAUDE.md sí viajan
> por copia (este andamio), porque no son componentes de plugin.
