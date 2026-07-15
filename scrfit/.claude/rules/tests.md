---
paths:
  - "tests/**"
  - "**/*.test.ts"
  - "**/*.test.tsx"
---

# Convenciones de tests (se carga al tocar tests)

Backend/lógica con Vitest; componentes móviles con jest-expo + React Native
Testing Library.

- **Propiedad dividida:** el test lo posee la especificación/el humano.
  Modificar o borrar un test existente requiere aprobación humana explícita —
  si un test falla, se arregla la implementación, no el test. Si crees que el
  test está mal, párate y dilo.
- El test nuevo se escribe ANTES que la implementación, se ve fallar por la
  razón correcta (Red) y se commitea antes del código de producción
  (skill `tdd-red-green-refactor`).
- Cada requisito de la spec (R1, R2…) tiene al menos un test que lo nombra o
  referencia — el Lobo comprueba la trazabilidad requisito→test.
- Tests de constraints: violar la invariante directamente en BD y esperar el
  error de la constraint (no solo probar la validación de la API).
- Tests de UI (RN): comportamiento real con RNTL, no snapshots ("dados 3
  entrenamientos, se renderizan en su sitio"). La integración con Polar se
  ejercita contra respuestas mockeadas/fixtures, nunca contra la API real.
- Tests de BD contra una BD local/efímera determinista, nunca contra
  producción.
