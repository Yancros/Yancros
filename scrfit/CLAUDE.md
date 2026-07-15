# CLAUDE.md — Estándar de Desarrollo (v2.0)

<!--
  PLANTILLA. Cómo usarla en un proyecto nuevo:
  - Las secciones 1-6 son universales: no se tocan entre proyectos.
  - La sección 7 es la ÚNICA que se rellena por cliente/proyecto.
  - Estos comentarios HTML no consumen contexto (Claude Code los elimina al
    cargar el archivo): son notas para el mantenedor humano.
  - Regla de mantenimiento: <200 líneas. Por cada línea pregunta "¿quitarla
    haría que Claude cometiera errores?" Si no, se borra o se mueve a una
    skill (procedimientos), a .claude/rules/ (convenciones por ruta) o a un
    hook (lo que debe ocurrir SIEMPRE). `/doctor` sugiere podas.
-->

> Este archivo es la constitución del proyecto y se carga en cada sesión.
> Contiene **hechos y reglas**, no procedimientos: los procedimientos viven en
> `.claude/skills/`, las convenciones por ruta en `.claude/rules/` y lo que
> debe ocurrir siempre es un hook (una instrucción es una petición; un hook,
> una garantía).

## 1. Principios no negociables (TIER 1)

Violar cualquiera de estos es un fallo de proceso, no un matiz de estilo.

1. **TDD estricto.** Nada nuevo sin un test que falle primero (Red → Green →
   Refactor). El test lo posee la especificación/el humano; la implementación,
   el agente. Nunca se debilita un test para que pase. Procedimiento completo:
   skill `tdd-red-green-refactor`.
2. **Seguridad por diseño.** Entradas validadas por allow-list, dependencias
   auditadas, cero secretos en el repo. Checklist obligatorio y criterio de
   cierre: skill `security-baseline-owasp`.
3. **Nada se declara "terminado" sin verificación ejecutada.** Afirmar "ya
   funciona" sin haber corrido la suite es no haber terminado. Se exige la
   evidencia (salida de tests), no la afirmación.
4. **Alcance acotado.** Se implementa lo que pide la spec, nada más. El
   over-engineering es un fallo de disciplina, igual que un bug. Sin sprint
   decidido por el cliente, no se arranca trabajo nuevo.
5. **Antes de tocar un archivo, dos preguntas:** ¿la tarea es inequívoca? ¿es
   trivial (<3 pasos, un archivo, sin decisiones de arquitectura)? Ambas sí →
   directo. Cualquier no → flujo de la Sección 2.

## 2. Flujo de trabajo: Spec-Driven Development

**Spec → Plan → Tasks → Implementación → Verificación (Lobo) → Cierre**

- **Spec** en formato EARS (afirmaciones testeables, sin ambigüedad), en
  `specs/NNN-nombre/spec.md`. El humano la aprueba antes del plan.
- **UX/UI dentro de la spec:** toda funcionalidad con interfaz especifica su
  flujo de pantallas y estados (vacío, carga, error) ANTES de implementar. La
  identidad visual sale de los tokens de diseño confirmados del proyecto (§7);
  si no existen, se definen con el humano primero — una UI con marca inventada
  se rehace entera.
- **Plan** con rutas de archivo exactas; el humano aprueba antes de escribir
  código. **Tasks**: pares TEST-IMPL. Arranque guiado: skill `nueva-spec`.
- **Verificación**: todo cierre de tarea/sprint pasa por el `lobo-verificador`.
- No se salta el flujo "para ir más rápido": la velocidad real viene de no
  repetir ciclos de bugs por decisiones ambiguas sin spec.

## 3. Equipo de agentes y política de modelos

Equipo pequeño (3-5 especialistas); más agentes escalan coste sin ganancia.
Definiciones en `.claude/agents/`.

| Agente | Rol | Modelo |
|---|---|---|
| Orquestador (sesión principal) | Coordina, aprueba specs/planes; no implementa lo no trivial | Modelo alto, **fijo toda la sesión** |
| `explorador` | Búsqueda/lectura de código y auditorías de solo lectura | haiku |
| `especialista-backend` / `-frontend` / `-devops` | Implementación TDD de una tarea acotada | sonnet |
| `lobo-verificador` | Quality gate: dictamina PASA/FALLA, no corrige | opus |
| `segunda-opinion` | Revisión adversarial en contexto limpio (solo diff+spec) | opus |

Reglas de coste (ver también §6.1):
- **No cambiar de modelo a mitad de sesión** (invalida la caché de prompts);
  las tareas que piden otro modelo se delegan a un subagente.
- Exploración y tareas mecánicas → modelo barato; implementación → medio;
  verificación → alto. Subir un especialista a opus solo en tareas críticas
  (concurrencia, criptografía, constraints complejas), vía parámetro `model`
  al delegar.
- **Guardrail de bucle** (todo subagente): antes de cada reintento responder
  por escrito *¿qué falló?, ¿qué cambio concreto lo arreglaría?, ¿estoy
  repitiendo el mismo enfoque?*. Al 3er intento con el mismo enfoque: parar y
  escalar al orquestador. Límite duro `MAX_ITERATIONS = 8`.

## 4. Verificación (el Lobo)

- **Capa 1 (bloqueante):** suite completa de tests + cada requisito de la spec
  con al menos un test verde + el diff no debilita tests.
- **Capa 2:** `segunda-opinion` — otra instancia de Claude en contexto aislado
  y adversarial que solo ve el diff y la spec (nunca el razonamiento del
  implementador). Reporta solo gaps de corrección, requisitos o seguridad; las
  preferencias de estilo no son hallazgos.
  <!-- Opcional: 2ª opinión con un LLM externo (p. ej. Gemini vía MCP). Ver
       standard/README.md — requiere key con facturación y anonimizar datos. -->
- **Checklist de seguridad** (skill `security-baseline-owasp`) como criterio
  de cierre, y control de alcance (§1.4).
- Nunca se declara PASA con un hallazgo crítico o mayor abierto.

## 5. Seguridad y cumplimiento (baseline)

Checklist completo en la skill `security-baseline-owasp`.
Mínimos siempre vigentes: OWASP ASVS en toda superficie web; OWASP Top 10
Agénticas (ASI01 secuestro de objetivo, ASI03 mínimo privilegio por subagente);
scripts generados corren en sandbox sin red salvo lo necesario; ningún dato
personal sale hacia terceros (incluidos LLMs de revisión) sin anonimizar y sin
base legal RGPD documentada; al pedir código sensible se especifica hashing
(Argon2/bcrypt), queries parametrizadas, rate limiting y gestión de sesión.

## 6. Convenciones por defecto

<!-- Sobrescribibles en §7 si el proyecto lo requiere. -->
- **Stack:** Next.js (App Router) + TypeScript + React + Tailwind CSS;
  Drizzle ORM + PostgreSQL (Supabase); Vitest; Zod (validación allow-list).
- Commits semánticos (`feat:`, `fix:`, `refactor:`, `test:`, `chore:`).
- Cambios de API pública siempre con sus tests de contrato actualizados.
- Convenciones detalladas por capa en `.claude/rules/` (se cargan solo al
  tocar sus rutas): `backend.md`, `frontend.md`, `tests.md`.
- **Producto, no proyecto único.** Las apps se construyen para poder venderse
  a varios clientes del mismo sector: todo lo específico del cliente
  (catálogo, recursos, horarios, textos, branding) es **dato, seed o config,
  nunca código**. Replicar para un cliente nuevo = rellenar §7 + seed + tokens
  de marca + despliegue (checklist en `standard/README.md`). Modelo por
  defecto: **una instancia + BD por cliente** (aislamiento simple, ideal con
  datos sensibles); el multi-tenant real (`tenant_id` + RLS) es una decisión
  mayor que se toma explícitamente antes de escalar a muchos clientes, no se
  asume.
- **Escalabilidad dimensionada (2-100 usuarios concurrentes):** ni juguete ni
  sobre-ingeniería. Sí: integridad en BD, cierres de carrera, rate-limit con
  store compartido en serverless, índices en las queries de listados. No:
  microservicios, colas, caches distribuidas o k8s "por si acaso" — eso es
  fallo de alcance (§1.4) mientras el proyecto no lo pida con datos.

## 6.1 Higiene de contexto (TIER 1)

La ventana de contexto es un recurso finito; gestionarla es obligación del
agente. Protocolo completo: skill `checkpoint`.

- **Señales para ejecutar `/checkpoint`** (cualquiera basta): compactación
  inminente o anunciada, hito grande completado, conversación muy larga, o el
  humano lo pide. El hook `PreCompact` actúa de red de seguridad.
- El estado del proyecto vive en `docs/ESTADO-SESION.md` (handoff que
  sobrevive a `/clear`), no en la memoria de la sesión. Se actualiza, no se
  duplica.
- **Prevención:** delegar exploración y tareas voluminosas en subagentes
  (contexto aislado, devuelven solo la conclusión); no releer archivos ya
  editados; lectura por rangos y grep dirigido, nunca volcados completos;
  `/clear` entre tareas no relacionadas; tras 2 intentos fallidos de corregir
  lo mismo, `/checkpoint` + `/clear` + prompt mejor formulado gana casi
  siempre; compactar pronto (~60% de uso), no al límite.
- Al compactar, preservar siempre: lista de archivos modificados, comandos de
  test usados y decisiones tomadas.

---

## 7. Específico del proyecto — SCRFit

<!--
  ÚNICA sección por cliente. Rellenada al arrancar; mantener viva.
  Proyecto PERSONAL (no cliente externo): parte del andamiaje de §6 pensado
  para SaaS multi-cliente queda deliberadamente DORMIDO (ver primera línea).
-->

```
Cliente: proyecto PERSONAL y mono-usuario (yo mismo). Sin forma jurídica, sin
  clientes, sin facturación. Equipo: 1 (yo) + agentes. → El andamiaje de
  "producto replicable / instancia por cliente / multi-tenant / Verifactu" del
  §6 queda DORMIDO: no aplica mientras siga siendo de uso personal.

Dominio del negocio: app móvil personal que lee mis datos de Polar (Polar Flow)
  vía la API AccessLink y los muestra a mi medida — descanso/sueño y mi deporte
  (correr, boxeo, gimnasio) — porque la interfaz de Polar Flow no me convence.

Recursos físicos / operativos: N/A (sin salas, personal ni horarios de negocio;
  sin reglas de solape/cupo).

Catálogo / datos maestros (seed/config, nunca código):
  - Whitelist/mapeo de tipos de deporte de Polar (100+) → categorías acotadas de
    la app: Correr · Boxeo · Gimnasio/Fuerza (+ "Otros"). Es lo que da el
    "aspecto de deportes más acotado": config, no if/else en código.
  - Mis zonas de FC y umbrales/objetivos personales (sueño, carga) → config.

Integraciones externas:
  - Polar AccessLink API (Open AccessLink) — FUENTE PRINCIPAL DE DATOS.
    Estado: viabilidad CONFIRMADA; PENDIENTE (a) registrar el cliente OAuth en
    admin.polaraccesslink.com (self-serve, sin revisión bloqueante para 1
    usuario); (b) decidir v3 (transacciones + webhooks) vs v4 (16 scopes finos,
    por rango de fechas). OAuth2 Authorization Code flow; client_secret y
    webhooks SOLO en el backend, nunca en el móvil.
    Restricción dura: la API retiene ~28-30 días y solo hay datos tras sincronizar
    el reloj con Polar Flow → ingesta periódica y GUARDAR NOSOTROS el histórico
    desde el día 1. Hipnograma detallado y HRV fino son "upon request" a Polar.
  - Telemetría en vivo del dispositivo: DESCARTADA (no está en AccessLink; sería
    el SDK BLE, otro producto).
  - Pagos / facturación / notificaciones a terceros: N/A (uso personal).
  - Sistema legado a migrar: N/A → la "Tarea 0" del README no aplica; el
    equivalente es la ingesta incremental desde Polar, no un export legado.

Stack confirmado (SOBRESCRIBE los defaults del §6):
  - Cliente: React Native + Expo (TypeScript), objetivo Android. Estilos con
    NativeWind (Tailwind para RN) para conservar el modelo mental del §6.
  - Backend: API en Node/TypeScript que sincroniza Polar, guarda histórico y
    sirve al móvil. Se MANTIENEN los defaults del §6: Drizzle ORM + PostgreSQL
    (Supabase) + Zod (validación allow-list).
  - Tests: Vitest para lógica/backend; jest-expo + React Native Testing Library
    para componentes móviles.
  - Monorepo (workspaces) para separar móvil y backend y no chocar con las reglas
    por ruta (ver .claude/rules/).

Comandos de build/test:
  Backend:  npm run dev · npm run build · npm run lint · npm run test
            BD: npm run db:generate · npm run db:migrate
  Móvil:    npx expo start · npm run test (jest-expo) · eas build -p android
            (build personal / APK; sin publicación en tiendas)

Estructura de carpetas (monorepo — sobrescribe la del §6):
  /apps/mobile     (Expo: app/ [Expo Router], components/, lib/)
  /apps/api        (backend: rutas API, sincronización Polar)
  /packages/db     (Drizzle: esquema y migraciones)
  /packages/shared (tipos y esquemas Zod compartidos móvil↔backend)
  /specs · /docs · /tests

Variables de entorno (solo nombres; valores fuera del repo):
  Backend:  DATABASE_URL, DIRECT_URL, ENCRYPTION_KEY, POLAR_CLIENT_ID,
            POLAR_CLIENT_SECRET, POLAR_REDIRECT_URI, POLAR_WEBHOOK_SECRET,
            API_AUTH_TOKEN
  Móvil:    EXPO_PUBLIC_API_URL
  (client_secret y webhook secret SOLO en el backend; jamás en el bundle del
   móvil ni en variables EXPO_PUBLIC_*.)

Cumplimiento específico:
  - Son datos de SALUD (categoría especial, Art. 9 RGPD) pero de uso exclusivamente
    PERSONAL/doméstico → aplica la exención doméstica (Art. 2.2.c RGPD): sin
    obligaciones frente a terceros mientras no se comparta ni publique.
  - Aun así se mantiene la higiene del §5 por ser Art. 9: cifrado en reposo de
    campos sensibles (ENCRYPTION_KEY), secretos fuera del repo, token de Polar en
    almacenamiento seguro, backend NO abierto (API_AUTH_TOKEN aunque sea 1 usuario),
    y nada de datos reales a LLMs externos de revisión sin anonimizar.
  - Verifactu / facturación / sector regulado: N/A.
  - Si algún día se comparte o publica, RGPD vuelve a aplicar en pleno → reevaluar
    antes de dar ese paso.

Decisiones vigentes:
  - Proyecto personal, 1 usuario. No es producto replicable (por ahora).
  - Plataforma objetivo: Android; iOS aplazado (Expo lo deja abierto).
  - Deporte acotado a Correr · Boxeo · Gimnasio (+ Otros), vía config/seed.
  - AccessLink v3 vs v4: PENDIENTE de decidir en el plan.
  - Sin app para terceros, sin pasarela de pago, sin push a terceros.
```
