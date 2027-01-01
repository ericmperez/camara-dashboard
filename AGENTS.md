# La Cámara (dashboard) — reglas para agentes

Reglas para cualquier agente de código (Grok, Claude, Cursor u otro) que trabaje en este repo.

## Qué es

Dashboard de la Cámara de Representantes de Puerto Rico: roster, votos CEE y proyectos. SPA Vite + React; lee `README.md`.

## Comandos

- `npm install`
- `npm run dev`
- Tests: `npm test`
- `npm run build`
- Lint: `npm run lint`

## Límites

- La Ficha publica solo hechos citados (vacío si no hay fuente). Conexiones marca HECHO vs INFERENCIA.

## Cómo se documenta aquí (estilo Boris Cherny)

- **Cada PR añade su entrada arriba de `CHANGELOG.md`**: fecha, qué cambió, por qué y cómo se verificó.
- **Reglas mínimas:** este archivo se mantiene corto. Solo se añade una regla cuando un agente repite el mismo error, en 1–3 líneas. No se añaden reglas "por si acaso".
- **Antes de decir "listo"**, verifica con el skill `verify` (`.grok/skills/verify/SKILL.md`, copia igual en `.claude/skills/verify/SKILL.md`): constrúyelo, córrelo, intenta romperlo y di qué corriste y qué salió.
