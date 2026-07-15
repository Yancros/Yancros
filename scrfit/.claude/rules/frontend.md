---
paths:
  - "apps/mobile/**"
---

# Convenciones frontend móvil (se carga al tocar apps/mobile/)

App React Native + Expo (Expo Router en `apps/mobile/app/`). Estas reglas
sustituyen a las de un frontend web: aquí NO hay `getServerSession`, `redirect`
ni responsive multi-dispositivo — son pantallas nativas.

- **Autorización a nivel de navegación.** Toda pantalla que muestre datos
  personales exige sesión válida contra el backend; las rutas protegidas se
  cierran en el layout/guard de navegación (redirigir a login si no hay token),
  no solo en la llamada a la API. Revisarlo SIEMPRE al crear una ruta nueva.
- **Sin lógica de negocio en el cliente.** Vive en el backend (`apps/api`) y en
  los tipos/esquemas compartidos (`packages/shared`). El móvil consume endpoints
  y presenta; nunca reimplementa reglas de negocio ni habla con Polar
  directamente (el `client_secret` es del backend).
- **Errores de API reflejados en la UI**, con estados explícitos de cada
  pantalla: vacío, carga y error (§2). Validación en cliente antes de disparar
  llamadas innecesarias.
- **Secretos y config:** solo `EXPO_PUBLIC_*` (p. ej. `EXPO_PUBLIC_API_URL`) es
  público y va en el bundle. El token de sesión del usuario se guarda en
  almacenamiento seguro (`expo-secure-store`), nunca en `AsyncStorage` plano.
  Ningún secreto de Polar toca el móvil.
- **Accesibilidad razonable** (labels, roles accesibles, foco, tamaños táctiles)
  y buen comportamiento en distintos tamaños de pantalla de teléfono.
- **Identidad de marca:** usar solo los tokens de diseño confirmados del proyecto
  (CLAUDE.md §7 / manual de marca), consumidos como config vía NativeWind/theme.
  Si no existen, preguntar antes de maquetar — no inventar paleta ni tipografía.
- **Navegación:** al crecer el número de pantallas, agrupar en secciones (tabs
  primarias + stacks secundarios) sin romper las rutas ni la autorización de las
  pantallas existentes.
