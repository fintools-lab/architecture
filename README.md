# architecture

Documentación de arquitectura de **gamification-finances**, la app de finanzas personales con gamificación (XP, niveles, rachas y logros) de `fintools-lab`. Aquí viven los diagramas C4, el modelo de datos, el diseño del motor de gamificación, el design system compartido, el roadmap y las decisiones (ADRs) que abarcan varios repos.

Este repo no tiene código: cada ruta de código en los documentos enlaza al repo donde vive. Los diagramas están en [Mermaid](https://mermaid.js.org/) y GitHub los muestra directamente.

> Estado: propuesta · Fecha: 2026-12-15 · Idioma: español.

## Documentos

| Documento | Contenido |
|---|---|
| [overview.md](./overview.md) | 1. Contexto y objetivos · 2. Estado actual (C4, comunicación, despliegue, modelo de datos) · 4. Aspectos transversales · 6. Brechas y riesgos |
| [gamification.md](./gamification.md) | 3. Gamificación: qué hay hoy y el diseño propuesto del motor |
| [design-system.md](./design-system.md) | 5. Design system compartido (tokens + componentes por plataforma) |
| [roadmap.md](./roadmap.md) | 7. Roadmap en pasos del tamaño de una PR |
| [decisions/](./decisions/README.md) | 8. Decisiones (un ADR por archivo) y [preguntas abiertas](./decisions/open-questions.md) |

## Repos relacionados

| Repo | Qué es | Rama que leen estos docs |
|---|---|---|
| [fintools-lab/api-gamification-finances](https://github.com/fintools-lab/api-gamification-finances) | API REST (Express + Prisma + PostgreSQL) | `development` |
| [fintools-lab/gamification-finances](https://github.com/fintools-lab/gamification-finances) | Web SPA (React + Vite + Tailwind) | `main` |
| [fintools-lab/gamification-finances-mobile](https://github.com/fintools-lab/gamification-finances-mobile) | App móvil (React Native) | `main` (el código llega con la [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1)) |
| [fintools-lab/finances-mcp](https://github.com/fintools-lab/finances-mcp) | Servidor MCP para usar la API desde Claude | `main` |
| [fintools-lab/design-system](https://github.com/fintools-lab/design-system) | Design system compartido: tokens y contratos de componentes (recién creado, vacío) | `main` |

**Nota sobre el mobile:** `main` de `gamification-finances-mobile` solo tiene el commit inicial; el código descrito aquí está en la rama `feat/rn-starter` de la [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1). Los enlaces al mobile apuntan a `main` y funcionarán cuando esa PR se mergee.

## Historia

Estos documentos se escribieron originalmente en `docs/architecture/` de la API ([api-gamification-finances#26](https://github.com/fintools-lab/api-gamification-finances/pull/26), cerrada) y se movieron aquí para que no dependan de un solo repo.
