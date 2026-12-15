# 3. Gamificación

[← Volver al índice](./README.md)

## 3.1 Qué existe hoy

| Lugar | Qué hay | Fuente de los datos |
|---|---|---|
| API | **Nada.** Las tablas `UserProgress` (`level`, `points`), `Achievement`, `Badge`, `UserProfile`, `UserWallet` (con `rewardExperience`, `rewardCoins`, `rarity`) se crearon en [`prisma/migrations/20260118230413_init`](https://github.com/fintools-lab/api-gamification-finances/tree/development/prisma/migrations/20260118230413_init) y se borraron en [`20260119000139_remove_gamification_models`](https://github.com/fintools-lab/api-gamification-finances/tree/development/prisma/migrations/20260119000139_remove_gamification_models). Solo quedan el nombre del repo, el texto de `/health` y keywords de [`package.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/package.json) | — |
| Web | UI lista, **sin datos reales**: `LevelBadge` y `XPProgressBar` ([`src/components/ui/`](https://github.com/fintools-lab/gamification-finances/tree/main/src/components/ui)), `LevelProgressCard` (nivel, XP al siguiente nivel, monedas, racha, logros, insignias, antigüedad) y `SavingsGoalCard` en el perfil; tokens `--xp`, `--level`, `--streak` ([`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css)); query keys `gamification.*` y su invalidación tras una transacción ([`src/api/query-keys.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/api/query-keys.ts), [`src/api/invalidation.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/api/invalidation.ts)) | `deriveProgress()` ([`src/features/profile/model/progress.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/features/profile/model/progress.ts)) combina `/users/profile` (no trae esos campos), `GET /users/stats` (**404, no existe**) y `/auth/me`. Resultado: nivel 0, 0 XP, racha "—" |
| Mobile ([PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1)) | Gamificación **calculada en el cliente** con funciones puras: XP, nivel, racha y 5 logros; metas de ahorro locales (zustand, sin persistir); Dashboard y Perfil la muestran | [`src/features/gamification/model.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/features/gamification/model.ts) sobre las transacciones descargadas (o el mock) |
| MCP | Nada | — |

Reglas actuales del mobile ([`model.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/features/gamification/model.ts)), que sirven de punto de partida:

| Regla | Mobile hoy | Problema |
|---|---|---|
| XP | 10 por transacción + 1 por cada $100 de saldo neto positivo | Sin tope: 100 transacciones falsas = 1000 XP. El saldo premia tener dinero, no el hábito, y baja si gastas |
| Nivel | Pasar de *n* a *n+1* cuesta `100·n` XP | Bien; se conserva |
| Racha | Días consecutivos con ≥1 transacción, contados por `transaction.date` | Importar un Excel con fechas pasadas crea una racha que nunca existió |
| Logros | `first-step`, `on-fire` (racha 7), `bookkeeper` (50 tx), `level-5`, `saver` (ahorro planeado ≥20 %) | Se recalculan en cada render: no hay "desbloqueado el día X", ni aviso de "nuevo" |

## 3.2 Objetivos del motor

1. **Premiar hábitos financieros**, no montos: registrar a diario, planear el mes, cerrar el mes dentro del presupuesto.
2. **Una sola verdad en la API**: web, mobile y MCP muestran el mismo nivel y la misma racha.
3. **Respuesta inmediata**: la respuesta del `POST /transactions` ya trae la recompensa, sin otra petición.
4. **No se puede farmear**: topes diarios, idempotencia por evento, reversión al borrar.
5. **Nunca rompe lo financiero**: un error en gamificación no puede impedir guardar un gasto.

## 3.3 Modelo de dominio

```mermaid
flowchart LR
  ev["Evento de dominio<br/>(transacción creada, presupuesto creado,<br/>importación, mes cerrado)"] --> rules["Reglas de XP<br/>(catálogo en código)"]
  rules --> ledger[("XpEvent<br/>ledger idempotente")]
  ledger --> prog[("UserProgress<br/>totalXp · level · racha")]
  prog --> ach["Evaluador de logros"]
  ev --> ch["Retos activos<br/>(progreso)"]
  ach --> ua[("UserAchievement")]
  ch --> uc[("UserChallenge")]
  ch -- "reto completado → XP" --> ledger
```

### XP (reglas iniciales, en `src/services/gamification/rules.ts`)

| Código de regla | Disparador | XP | Tope / idempotencia |
|---|---|---|---|
| `tx.logged` | Transacción creada a mano (`source = 'manual'`) | 10 | Máx. 10 premiadas por día local → 100 XP/día. Clave: `(userId, rule, 'transaction', txId)` |
| `tx.logged_same_day` | Transacción cuya fecha local = día local de creación (registrar "en el momento") | +5 | Mismo tope diario que `tx.logged` |
| `import.batch` | Importación (capturas o Excel) con `inserted > 0` | 20 | Una por lote (`ImportBatch.id`); máx. 2/día. Las filas importadas **no** dan XP individual |
| `budget.planned` | Presupuesto del mes creado **antes** del día 1 de ese mes (o en sus primeros 3 días) | 50 | Uno por `(year, month)` |
| `budget.month_green` | Mes cerrado sin partidas en `exceeded` (`statusOf`, [`src/services/ledgerRules.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/ledgerRules.ts)) | 100 | Uno por presupuesto; se evalúa en diferido (§3.5) |
| `streak.milestone` | Racha llega a 7 / 30 / 100 días | 50 / 200 / 500 | Uno por hito y por racha (`sourceId = streakStartDay`) |
| `challenge.completed` | Reto completado | el del reto | Uno por `(code, periodStart)` |

**Reversión**: borrar una transacción que dio XP escribe un `XpEvent` negativo con la misma clave + sufijo `:reversal`. El nivel se deriva siempre de `totalXp`, así que puede bajar; es honesto y evita el ciclo crear/borrar.

### Niveles

`xpForLevel(n) = 100·n` (igual que el mobile). Nivel desde XP total: nivel 2 = 100 XP, nivel 3 = 300, nivel 5 = 1000, nivel 10 = 4500. Se guarda `level` en `UserProgress` para consultar sin recalcular, pero siempre se deriva de `totalXp` en la misma escritura.

### Rachas

- **Día de actividad** = día local (`America/Cancun`, [`src/utils/localTime.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/utils/localTime.ts)) en que la persona **hizo** algo que cuenta (crear una transacción manual o importar), **no** `transaction.date`. Así una importación retroactiva no fabrica racha.
- `currentStreak` sube si `lastActiveDay = ayer`, se queda igual si es hoy y vuelve a 1 si hay un hueco. `longestStreak` guarda el máximo.
- La racha "vive" hasta que termina el día siguiente (igual que el mobile): si hoy no hay actividad, al leer se muestra la de ayer con `atRisk: true`.
- Opcional (pregunta abierta): *protector de racha*, 1 por semana, que cubre un día sin actividad. Sería el único uso de "monedas" (ver [preguntas abiertas](./decisions/open-questions.md), P3).

### Logros (achievements)

Catálogo **en código** (`src/services/gamification/catalog.ts`), con `code` estable; la BD solo guarda los desbloqueos. Cada logro tiene `code`, `category`, `rarity` (`common | rare | epic | legendary`), `xpReward` y un predicado sobre el estado (`UserProgress` + contadores). Los textos (título, descripción) viven en los clientes, indexados por `code`, para poder traducirlos.

| `code` | Condición | Rareza |
|---|---|---|
| `first_step` | Primera transacción | common |
| `on_fire_7` / `on_fire_30` | Racha de 7 / 30 días | rare / epic |
| `bookkeeper_50` / `bookkeeper_500` | 50 / 500 transacciones manuales | common / rare |
| `planner` | Primer presupuesto planeado a tiempo | common |
| `green_month` / `green_quarter` | 1 mes / 3 meses seguidos sin partidas excedidas | rare / epic |
| `saver_20` | Mes cerrado con ahorro real ≥ 20 % de los ingresos | rare |
| `importer` | Primera importación | common |
| `level_5` / `level_10` | Nivel 5 / 10 | common / rare |

"Badges" e "insignias" del web pasan a ser lo mismo que logros (un solo concepto; la UI puede mostrarlos como insignias).

### Retos (challenges)

Metas con periodo (semanal o mensual), también definidas en código, que la API asigna al empezar el periodo (al primer request del periodo). Ejemplos: "Registra gastos 5 días esta semana" (target 5, progreso por día de actividad), "Ninguna partida variable excedida este mes", "Registra 3 gastos el mismo día en que ocurren". Al completarse dan XP vía `challenge.completed`. Son la fase 2 del motor: requieren el ledger y los contadores, pero no cambian su diseño.

### Metas de ahorro (goals)

El mobile tiene metas locales y el web un `SavingsGoalCard` que espera `savingsGoal` en el perfil. No son gamificación en sentido estricto, pero alimentan logros (`saver_20`). Propuesta: un recurso propio `Goal` (`/api/goals`) fuera del módulo de gamificación, en un paso posterior del roadmap ([pregunta abierta](./decisions/open-questions.md) P5).

## 3.4 Dónde se calcula

**Decisión ([ADR-01](./decisions/adr-01-gamificacion-en-la-api.md)): en la API, al escribir, dentro de la misma transacción de Prisma que el evento financiero, sobre un ledger idempotente.** Evaluación lazy solo para lo que depende del calendario (cierre de mes, inicio de retos).

| Opción | A favor | En contra |
|---|---|---|
| **En la API al escribir + ledger (elegida)** | Una sola verdad; la respuesta ya trae la recompensa; historial auditable (`XpEvent`); idempotente por clave única; no requiere infraestructura nueva | Añade escrituras al camino de `POST /transactions`; requiere cuidar la concurrencia |
| Al leer (recalcular desde transacciones en cada `GET`) | Sin estado nuevo; fácil de cambiar reglas | No hay "momento" del desbloqueo ni aviso de "nuevo"; costo crece con el historial; la racha por día de actividad necesita guardar actividad igual |
| En el cliente (mobile hoy) | Rápido de prototipar | Web, mobile y MCP divergen; trivial de falsificar; no hay historial |
| Cola / worker asíncrono (outbox + job) | Desacopla y escala | Railway hoy es 1 réplica sin worker ni cola; la recompensa llegaría tarde (polling/push); demasiado para el volumen actual |

El paso a outbox + worker queda abierto si algún día la gamificación necesita llamar a servicios externos (push notifications). La interfaz `recordInTx(tx, event)` se mantiene igual en ambos casos.

## 3.5 Modelos de Prisma nuevos

```prisma
// Estado agregado, una fila por usuario. Se crea perezosamente.
model UserProgress {
  userId         String    @id
  user           User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  totalXp        Int       @default(0)
  level          Int       @default(1)
  currentStreak  Int       @default(0)
  longestStreak  Int       @default(0)
  streakStartDay DateTime? @db.Date
  lastActiveDay  DateTime? @db.Date   // día local America/Cancun
  // Contadores para logros sin escanear Transaction
  manualTxCount  Int       @default(0)
  importCount    Int       @default(0)
  greenMonthsRun Int       @default(0)
  lastEvaluatedMonth String?          // 'YYYY-MM' del último cierre evaluado
  updatedAt      DateTime  @updatedAt
}

// Ledger append-only. La suma de `amount` por usuario = UserProgress.totalXp.
model XpEvent {
  id         String   @id @default(uuid())
  userId     String
  user       User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  rule       String   // 'tx.logged' | 'import.batch' | ... | '<rule>:reversal'
  amount     Int      // puede ser negativo (reversión)
  sourceType String   // 'transaction' | 'import_batch' | 'budget' | 'streak' | 'challenge' | 'achievement'
  sourceId   String
  localDay   DateTime @db.Date
  createdAt  DateTime @default(now())

  @@unique([userId, rule, sourceType, sourceId]) // idempotencia
  @@index([userId, localDay])                    // topes diarios
  @@index([userId, createdAt])                   // historial
}

model UserAchievement {
  id         String    @id @default(uuid())
  userId     String
  user       User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  code       String    // catálogo en src/services/gamification/catalog.ts
  unlockedAt DateTime  @default(now())
  seenAt     DateTime? // el cliente ya mostró la celebración

  @@unique([userId, code])
}

// Fase 2
model UserChallenge {
  id          String    @id @default(uuid())
  userId      String
  user        User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  code        String
  periodStart DateTime  @db.Date
  periodEnd   DateTime  @db.Date
  progress    Int       @default(0)
  target      Int
  completedAt DateTime?

  @@unique([userId, code, periodStart])
  @@index([userId, periodEnd])
}
```

Todas las migraciones son aditivas (tablas nuevas); no tocan `Transaction` ni `Account`.

## 3.6 Integración en la API

Nuevo módulo siguiendo las capas de [`CLAUDE.md`](https://github.com/fintools-lab/api-gamification-finances/blob/development/CLAUDE.md):

```
src/services/gamification/
  rules.ts              reglas puras de XP, nivel, racha (tests unitarios; se portan desde el mobile)
  catalog.ts            logros y retos (código, rareza, xpReward, predicado)
  gamification.service.ts
    recordInTx(tx, event): Promise<RewardSummary>   ← lo llaman los servicios de dominio
    getProgress(userId), listAchievements(userId), markSeen(userId, codes)
src/repositories/gamification.repository.ts         (consultas que reciben `tx: Prisma.TransactionClient`)
src/controllers/gamification.controller.ts
src/routes/gamification.ts                          → router.use('/gamification', ...)
src/validators/gamification.validator.ts
src/types/gamification.types.ts                     (RewardSummary, ProgressDto, ...)
```

Reglas de integración:

- `TransactionService.createTransaction/updateTransaction/deleteTransaction`, [`screenshotImport.service.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/screenshotImport/screenshotImport.service.ts) y [`xlsxImport.service.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/xlsxImport/xlsxImport.service.ts) llaman a `gamificationService.recordInTx(tx, event)` **dentro** de su `prisma.$transaction` existente. El evento es un tipo discriminado: `{ kind: 'transaction.created', transactionId, source, date, localDay }`, etc.
- **Concurrencia**: `recordInTx` toma `pg_advisory_xact_lock(hashtext('gamification:' || userId))`, el mismo patrón de la importación de capturas ([`CLAUDE.md`](https://github.com/fintools-lab/api-gamification-finances/blob/development/CLAUDE.md) › Screenshot import). Así dos `POST` simultáneos no rompen la racha ni el tope diario.
- **Aislamiento de fallos**: `recordInTx` usa un `SAVEPOINT` (sub-transacción) y, si falla, registra el error, hace rollback **solo** del savepoint y devuelve `rewards: null`. La transacción financiera se confirma igual. Un error de gamificación nunca produce un 4xx/5xx en `POST /transactions`.
- **Feature flag** `GAMIFICATION_ENABLED` (por defecto `false` hasta el paso A4 del roadmap) para poder desplegar el código apagado.
- **Evaluación lazy**: `getProgress()` comprueba si hay meses cerrados sin evaluar (`lastEvaluatedMonth`) y retos por abrir, y los procesa con las mismas claves únicas (idempotente aunque lleguen dos lecturas a la vez). No hace falta cron.

## 3.7 Endpoints

Todos bajo `/api/gamification`, con `validate` y documentados en OpenAPI (tag `Gamification`).

| Método | Ruta | Auth | Respuesta (`data`) |
|---|---|---|---|
| GET | `/gamification/me` | `authenticateUserOrApiToken` (read) | `{ level, totalXp, xpIntoLevel, xpForNextLevel, percent, streak: { current, longest, atRisk, lastActiveDay }, achievements: { unlocked, total, unseen }, activeChallenges: [...] }` |
| GET | `/gamification/achievements` | `authenticateUserOrApiToken` (read) | Catálogo completo con `{ code, category, rarity, xpReward, unlockedAt \| null, seenAt \| null, progress? }` |
| POST | `/gamification/achievements/seen` | `authenticateJWT` | Body `{ codes: string[] }` (máx. 50) → 204. Para no repetir celebraciones |
| GET | `/gamification/events?page&limit` | `authenticateUserOrApiToken` (read) | Historial de XP paginado (`limit` ≤ 100) |
| GET | `/gamification/challenges` | `authenticateUserOrApiToken` (read) | Fase 2 |

**Recompensa en las respuestas de escritura.** `POST/PUT/DELETE /transactions` y las importaciones añaden una clave opcional `rewards` al sobre, **sin cambiar `data`** (compatible con clientes viejos):

```json
{
  "success": true,
  "message": "Transaction created",
  "data": { "id": "…", "amount": 120.5, "…": "…" },
  "rewards": {
    "xpGained": 15,
    "totalXp": 1340,
    "level": 5,
    "leveledUp": false,
    "streak": { "current": 8, "extended": true },
    "unlocked": [{ "code": "on_fire_7", "rarity": "rare", "xpReward": 50 }]
  }
}
```

`rewards` es `null` si la gamificación está apagada o falló, y se omite si no hubo cambios.

Exponer `GET /gamification/*` a tokens personales es una decisión deliberada (MCP puede decir "llevas 8 días de racha"); hay que actualizar el snapshot de [`src/tests/apiTokens/routeExposure.test.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/tests/apiTokens/routeExposure.test.ts). `/users/stats` (que el web llama hoy) **no** se implementa: el web migra a `/gamification/me`.

## 3.8 Flujo: registrar un gasto → recompensa

```mermaid
sequenceDiagram
  autonumber
  actor U as Persona
  participant C as Cliente (web / mobile)
  participant API as TransactionController
  participant TS as TransactionService
  participant GS as GamificationService
  participant DB as PostgreSQL

  U->>C: Registra gasto $120 en "Comida"
  C->>API: POST /api/transactions (Bearer JWT, Idempotency-Key)
  API->>TS: createTransaction(userId, dto)
  TS->>DB: valida budget / account / item (ownership)
  TS->>DB: BEGIN
  TS->>DB: INSERT Transaction · UPDATE Account.balanceCents
  TS->>GS: recordInTx(tx, {kind: 'transaction.created', …})
  GS->>DB: SAVEPOINT · pg_advisory_xact_lock(user)
  GS->>DB: SELECT XpEvent del día (tope) · UserProgress
  GS->>DB: INSERT XpEvent (unique) · UPDATE UserProgress (xp, nivel, racha)
  GS->>GS: evalúa catálogo de logros con el estado nuevo
  GS->>DB: INSERT UserAchievement (on_fire_7) · INSERT XpEvent (+50)
  GS-->>TS: RewardSummary {xpGained 65, streak 8, unlocked [on_fire_7]}
  TS->>DB: COMMIT
  TS-->>API: { transaction, rewards }
  API-->>C: 201 { data, rewards }
  C->>C: invalida queryKeys.gamification.all + balances
  C-->>U: animación +65 XP en XPProgressBar · StreakFlame "8" · AchievementCard "En llamas"
  C->>API: POST /api/gamification/achievements/seen {codes:[on_fire_7]}
```

Si la app se cierra antes del paso final, `GET /gamification/me` devuelve `achievements.unseen > 0` y el cliente muestra la celebración la próxima vez.

## 3.9 Cómo lo consume cada cliente

| Cliente | Cambio |
|---|---|
| **Web** | `yarn api:sync` → hooks generados de `/gamification/*`. Reemplazar `deriveProgress()` y `fetchUserStats()` por `useGamificationMe()`. Leer `rewards` en `onSuccess` de las mutaciones de transacciones ([`src/features/transactions/api/useTransactionMutations.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/features/transactions/api/useTransactionMutations.ts)) y disparar un `RewardToast`. `invalidateFor(qc, 'transaction')` ya invalida `queryKeys.gamification.all`. Quitar `coins` si se decide eliminarlas (P3) |
| **Mobile** | Sustituir `computeProgress()` por la API; conservar solo `levelFromXp` para animaciones optimistas. Añadir `/gamification/*` al mock server. Celebración con háptica en el registro rápido. Más adelante: notificación local "tu racha está en riesgo" usando `streak.atRisk` |
| **MCP** | Nueva tool de lectura `get_progress` (`GET /gamification/me`) y `list_achievements`. Sin tools de escritura |
