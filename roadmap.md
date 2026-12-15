# 7. Roadmap

[← Volver al índice](./README.md)

Cada paso es **una PR** en **un repo**, se puede desplegar sola y deja todo funcionando. Hay dos tracks principales (A: motor de gamificación, B: design system) y uno de cimientos (F) que los desbloquea. Los IDs se citan en las [decisiones](./decisions/README.md) y las [preguntas abiertas](./decisions/open-questions.md).

```mermaid
flowchart LR
  subgraph F["Cimientos"]
    F1[F1 CI verde] --> F2[F2 OpenAPI completo]
    F2 --> F3[F3 web sin fetchers legacy]
    F4[F4 sesiones por dispositivo]
    F5[F5 Idempotency-Key]
    F6[F6 CI web]
    F7[F7 requestId + readiness]
  end
  subgraph A["Track A · Gamificación"]
    A1[A1 reglas puras] --> A2[A2 modelos Prisma] --> A3[A3 recordInTx en transacciones] --> A4[A4 endpoints + flag on]
    A4 --> A5[A5 importaciones]
    A4 --> A7[A7 web]
    A4 --> A8[A8 mobile]
    A4 --> A9[A9 MCP]
    A4 --> A10[A10 cierre de mes] --> A11[A11 retos]
  end
  subgraph B["Track B · Design system"]
    B1[B1 repo + tokens] --> B2[B2 web consume tokens]
    B1 --> B3[B3 mobile consume tokens]
    B2 --> B5[B5 componentes gamificación web]
    B3 --> B6[B6 componentes gamificación mobile]
    B4[B4 contratos de props] --> B5
    B4 --> B6
  end
  F2 --> A4
  F5 --> A3
  F4 --> A8
  A4 --> B5
```

## Cimientos (F)

| # | Repo | PR | Hecho cuando |
|---|---|---|---|
| F1 | api | Mergear la [PR #25](https://github.com/fintools-lab/api-gamification-finances/pull/25) (`fix/ci`: gitleaks CLI + parche de `unzipper`) | CI verde en `development` |
| F2 | api | Documentar en OpenAPI las rutas que faltan: `/accounts/*`, `GET/POST/PUT/DELETE /transactions`, `/transactions/summary`, `/transactions/monthly/{year}/{month}`, `/transactions/budget/{budgetId}/balance`, `GET/POST /budgets`, `GET /budgets/{id}`, `/budgets/stats`, `/users/profile`. Publicar `ErrorCode` como enum. Puede partirse en 2 PRs (accounts+budgets / transactions+users) | [`openapi-schema.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/openapi-schema.json) con todas las rutas de [`src/routes/*`](https://github.com/fintools-lab/api-gamification-finances/tree/development/src/routes) |
| F3 | web | `yarn api:sync` y borrar los fetchers con `TODO(openapi)` | `git grep "TODO(openapi)"` vacío |
| F4 | api | Tabla `Session` (una por dispositivo), `sid` validado contra ella, `GET/DELETE /users/sessions`; quitar el bloqueo `SESSION_ALREADY_ACTIVE`. Migración aditiva; `User.sessionId` se elimina en una PR *contract* posterior | Web y mobile con sesión simultánea; el login del MCP ya no choca |
| F4b | web | Quitar/adaptar `SessionBlockedGate` y añadir "Dispositivos" en el perfil | — |
| F5 | api | `Idempotency-Key` en `POST /transactions` (tabla `IdempotencyKey(userId, key, responseHash, createdAt)`, TTL 24 h) | Reintentar la misma key devuelve la misma respuesta |
| F6 | web | Workflow `ci.yml`: lint, type-check, test, build | Corre en cada PR |
| F7 | api | Middleware `requestId`, logs JSON en producción, `/health/ready` con `SELECT 1` | `X-Request-Id` en respuestas y logs |
| F8 | api | Limpieza de `BlacklistedToken` (al arrancar + cada 24 h), o eliminarlo tras F4 | Tabla acotada |

## Track A · Motor de gamificación

| # | Repo | PR | Notas |
|---|---|---|---|
| A1 | api | `src/services/gamification/rules.ts` + `catalog.ts` con tests: nivel (`100·n`), racha por día de actividad en `America/Cancun`, topes diarios, catálogo de logros. Sin BD ni rutas | Portar desde mobile [`model.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/features/gamification/model.ts), con los cambios de [gamification.md §3.3](./gamification.md#33-modelo-de-dominio) |
| A2 | api | Migración aditiva `add_gamification`: `UserProgress`, `XpEvent`, `UserAchievement` + `gamification.repository.ts` | Nada la usa todavía |
| A3 | api | `gamificationService.recordInTx()` con advisory lock + savepoint; llamado desde `createTransaction`, `updateTransaction`, `deleteTransaction`; clave `rewards` en la respuesta. Detrás de `GAMIFICATION_ENABLED=false` | Tests de integración con Postgres real (servicio en CI): concurrencia, tope diario, reversión |
| A4 | api | `GET /gamification/me`, `GET /gamification/achievements`, `POST /gamification/achievements/seen`, `GET /gamification/events`; OpenAPI; snapshot de `routeExposure`; activar el flag en staging | Decidir antes P2 (backfill) |
| A4b | api | (Si P2 = backfill) script `yarn backfill:gamification --email … [--apply]`: contadores y logros desde el historial, XP de logros solamente, racha 0 | Mismo patrón dry-run/apply que `cleanup:screenshot-import` |
| A5 | api | Hooks en [`screenshotImport.service.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/screenshotImport/screenshotImport.service.ts) y [`xlsxImport.service.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/xlsxImport/xlsxImport.service.ts): `import.batch` por lote; `rewards` en sus respuestas | — |
| A6 | api | Activar `GAMIFICATION_ENABLED` en producción | Tras validar A7 en staging |
| A7 | web | Consumir `/gamification/me`; borrar `deriveProgress`/`fetchUserStats`; `RewardToast` en mutaciones de transacciones; `AchievementGrid` en el perfil | Usa componentes de B5 o los existentes |
| A8 | mobile | Mergear la [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1) apuntando al API real (`USE_MOCKS=false` en dev contra API local); reemplazar `computeProgress` por la API; mock server con `/gamification/*` | Requiere F4 para convivir con el web |
| A8b | mobile | Adoptar Orval (cliente + zod) en lugar de [`src/api/types.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/api/types.ts) a mano | Requiere F2 |
| A9 | mcp | Tools `get_progress` y `list_achievements` | Solo lectura |
| A10 | api | Evaluación lazy de cierre de mes: `budget.month_green`, `green_month`, `saver_20` | Idempotente por clave única |
| A11 | api | Retos semanales: `UserChallenge`, catálogo, `GET /gamification/challenges`, progreso en `recordInTx` | Fase 2 |
| A12 | web + mobile | `ChallengeCard` y pantalla de retos | Dos PRs, una por repo |
| A13 | api + web + mobile | Metas de ahorro como recurso `Goal` (si P5 = sí) | Tres PRs |

## Track B · Design system

| # | Repo | PR | Notas |
|---|---|---|---|
| B1 | [`fintools-lab/design-system`](https://github.com/fintools-lab/design-system) (creado, vacío) | Workspace pnpm, `tokens/*.json` (DTCG) extraídos de [`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css) + [`tailwind.config.js`](https://github.com/fintools-lab/gamification-finances/blob/main/tailwind.config.js) del web, build Style Dictionary → CSS / Tailwind preset / RN / tipos; test de contraste AA; publish a GitHub Packages con changesets | Primer release `@fintools/tokens@0.1.0` |
| B2 | web | Consumir `@fintools/tokens`: `@import` del CSS y `presets` de Tailwind; borrar los `:root`/`.dark` duplicados y [`src/lib/tokens.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/lib/tokens.ts) → re-export | No-op visual (capturas antes/después) |
| B3 | mobile | Consumir `@fintools/tokens/native`; borrar [`src/theme/colors.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/colors.ts), [`spacing.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/spacing.ts), [`typography.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/typography.ts) duplicados | Tras A8 o sobre la rama de la [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1) |
| B4 | design-system | `@fintools/ui-contracts`: tipos de props de `XPProgressBar`, `LevelBadge`, `StreakFlame`, `AchievementCard`, `XpGainChip`, `RewardToast`, `Money`, `TransactionRow`; docs con uso y accesibilidad. Mover [`brand-brief.md`](https://github.com/fintools-lab/gamification-finances/blob/main/docs/brand-brief.md) aquí | Solo tipos y docs |
| B5 | web | `StreakFlame`, `AchievementCard`, `AchievementGrid`, `XpGainChip`, `RewardToast`; tokens `rarity.*` y `budget.*` | Actualizar [`docs/design-system.md`](https://github.com/fintools-lab/gamification-finances/blob/main/docs/design-system.md) del web |
| B6 | mobile | Los mismos componentes en RN (react-native-svg para la llama, `Animated`/Reanimated para la ganancia de XP) | — |
| B7 | design-system | Catálogo visual (Storybook web + Storybook RN o una página estática) | Opcional |
