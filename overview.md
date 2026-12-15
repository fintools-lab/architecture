# Arquitectura de gamification-finances: visión general

[← Volver al índice](./README.md)

> Estado: propuesta · Fecha: 2026-12-15 · Alcance: los repos de `fintools-lab` listados en el [índice](./README.md#repos-relacionados).
> Describe lo que **existe hoy** (leído de `development` en la API, de `main` en el web y el MCP, y de la [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1) en mobile) y propone hacia dónde ir. Los enlaces al mobile apuntan a `main` y funcionarán cuando se mergee la [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1).

Este archivo cubre las secciones 1, 2, 4 y 6. El resto: [3. Gamificación](./gamification.md) · [5. Design system](./design-system.md) · [7. Roadmap](./roadmap.md) · [8. Decisiones](./decisions/README.md).

---

## 1. Contexto y objetivos

**Qué es.** Una app de finanzas personales para registrar cuentas, presupuestos mensuales y movimientos (gastos e ingresos), con una capa de gamificación (XP, niveles, rachas, logros) que premia el hábito de registrar y respetar el presupuesto. El dominio está pensado para México: moneda por defecto `MXN` ([`prisma/schema.prisma`](https://github.com/fintools-lab/api-gamification-finances/blob/development/prisma/schema.prisma), `Account.currency`) y la hora local es `America/Cancun` ([`src/utils/localTime.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/utils/localTime.ts)).

**Quién la usa.**

| Actor | Cliente | Qué hace |
|---|---|---|
| Persona usuaria (hoy, el dueño y un círculo pequeño) | Web ([`gamification-finances`](https://github.com/fintools-lab/gamification-finances)) | Presupuesto anual/mensual, transacciones, importación de Excel, perfil |
| Persona usuaria en el teléfono | Mobile ([`gamification-finances-mobile`](https://github.com/fintools-lab/gamification-finances-mobile), [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1)) | Registro rápido de gastos, dashboard, racha, metas |
| Claude (Claude Code / Claude Desktop) en nombre de la persona | [`finances-mcp`](https://github.com/fintools-lab/finances-mcp) | Consultar saldos, presupuestos y transacciones; importar capturas de pantalla del banco (opcional) |

**Objetivos de la arquitectura.**

1. Una sola fuente de verdad para los datos y las reglas: la API (incluida la gamificación, hoy calculada en el cliente).
2. Contrato explícito entre repos: el OpenAPI de la API ([`openapi-schema.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/openapi-schema.json)), del que se generan los clientes.
3. Coherencia visual entre web y mobile con un design system compartido (tokens primero).
4. Pasos pequeños y desplegables; nada de reescrituras grandes.

---

## 2. Estado actual

### 2.1 Contexto (C4 nivel 1)

```mermaid
flowchart LR
  user(["👤 Persona usuaria"])
  claude(["🤖 Claude Code / Desktop<br/>(en la máquina de la persona)"])

  subgraph sys["Sistema gamification-finances"]
    web["Web SPA"]
    mobile["App móvil"]
    mcp["finances-mcp"]
    api["API REST"]
  end

  google[("Google Drive / Sheets<br/>(PR 17, sin merge)")]
  keychain[("macOS Keychain")]

  user --> web
  user --> mobile
  user --> claude
  claude -- "MCP stdio" --> mcp
  web -- "HTTPS + JWT" --> api
  mobile -- "HTTPS + JWT" --> api
  mcp -- "HTTPS + fpat_ token" --> api
  mcp -. "guarda el token" .-> keychain
  api -. "OAuth por usuario" .-> google
```

### 2.2 Contenedores (C4 nivel 2)

```mermaid
flowchart TB
  subgraph clients["Clientes"]
    web["<b>Web SPA</b><br/>gamification-finances<br/>React 18 · Vite · Tailwind · zustand · react-query<br/>cliente Orval generado del OpenAPI<br/>JWT en localStorage"]
    mobile["<b>Mobile</b><br/>gamification-finances-mobile (PR 1)<br/>React Native 0.89 CLI · React Navigation 7<br/>zustand · react-query · zod<br/>JWT en Keychain/Keystore · modo mock por defecto"]
    mcp["<b>MCP server</b><br/>finances-mcp<br/>Node · @modelcontextprotocol/server v2 · zod<br/>9 tools de lectura + 2 de importación (opt-in)"]
  end

  subgraph railway["Railway"]
    api["<b>API</b><br/>api-gamification-finances<br/>Express 4 · TypeScript strict · Prisma 5<br/>routes → controllers → services → repositories"]
  end

  db[("<b>PostgreSQL</b><br/>gestionado (Prisma Cloud)")]

  web -- "REST /api/* · Bearer JWT (sid)" --> api
  mobile -- "REST /api/* · Bearer JWT (sid)" --> api
  mcp -- "REST /api/* · Bearer fpat_… (scopes read/write)" --> api
  api -- "Prisma client" --> db
```

| Contenedor | Repo / rama leída | Puntos clave (con rutas) |
|---|---|---|
| API | [`api-gamification-finances`](https://github.com/fintools-lab/api-gamification-finances) · `development` | Capas estrictas ([`src/routes`](https://github.com/fintools-lab/api-gamification-finances/tree/development/src/routes), [`src/controllers`](https://github.com/fintools-lab/api-gamification-finances/tree/development/src/controllers), [`src/services`](https://github.com/fintools-lab/api-gamification-finances/tree/development/src/services), [`src/repositories`](https://github.com/fintools-lab/api-gamification-finances/tree/development/src/repositories)); errores tipados ([`src/errors/*`](https://github.com/fintools-lab/api-gamification-finances/tree/development/src/errors)) y un solo `errorHandler` ([`src/middleware/errorHandler.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/middleware/errorHandler.ts)); auth en [`src/middleware/auth.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/middleware/auth.ts); importación de capturas idempotente en [`src/services/screenshotImport/`](https://github.com/fintools-lab/api-gamification-finances/tree/development/src/services/screenshotImport); importación de Excel en [`src/services/xlsxImport/`](https://github.com/fintools-lab/api-gamification-finances/tree/development/src/services/xlsxImport) |
| Web | [`gamification-finances`](https://github.com/fintools-lab/gamification-finances) · `main` | Feature folders ([`src/features/*`](https://github.com/fintools-lab/gamification-finances/tree/main/src/features)); cliente generado con Orval desde [`openapi/openapi.json`](https://github.com/fintools-lab/gamification-finances/blob/main/openapi/openapi.json) ([`orval.config.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/orval.config.ts)) más fetchers "legacy" escritos a mano (18 marcas `TODO(openapi)`); tokens CSS en [`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css) y [`tailwind.config.js`](https://github.com/fintools-lab/gamification-finances/blob/main/tailwind.config.js); contrato de UI en [`docs/design-system.md`](https://github.com/fintools-lab/gamification-finances/blob/main/docs/design-system.md) |
| Mobile | [`gamification-finances-mobile`](https://github.com/fintools-lab/gamification-finances-mobile) · [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1) `feat/rn-starter` (sin merge; `main` solo tiene el commit inicial, así que los enlaces de esta fila llegan con la [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1)) | Gamificación calculada en el cliente ([`src/features/gamification/model.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/features/gamification/model.ts)); servidor mock en memoria ([`src/api/mocks/server.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/api/mocks/server.ts), `USE_MOCKS=true` por defecto); tipos de la API copiados a mano ([`src/api/types.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/api/types.ts)); colores copiados a mano del web ([`src/theme/colors.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/colors.ts)) |
| MCP | [`finances-mcp`](https://github.com/fintools-lab/finances-mcp) · `main` | Un solo archivo habla HTTP ([`src/apiClient.ts`](https://github.com/fintools-lab/finances-mcp/blob/main/src/apiClient.ts)); tools en [`src/tools/read.ts`](https://github.com/fintools-lab/finances-mcp/blob/main/src/tools/read.ts) e [`src/tools/import.ts`](https://github.com/fintools-lab/finances-mcp/blob/main/src/tools/import.ts) (estas últimas solo con `FINANCES_MCP_ENABLE_WRITES=true`); login desde el navegador y token en Keychain ([`src/auth/session.ts`](https://github.com/fintools-lab/finances-mcp/blob/main/src/auth/session.ts), [`src/auth/loginServer.ts`](https://github.com/fintools-lab/finances-mcp/blob/main/src/auth/loginServer.ts)) |

### 2.3 Cómo se comunican

**REST + sobre de respuesta.** Éxito: `{ success: true, message, data, pagination? }`. Error: `{ success: false, message, error, errorCode, errors? }` (ver [`CLAUDE.md`](https://github.com/fintools-lab/api-gamification-finances/blob/development/CLAUDE.md) › Errors). Los tres clientes desenvuelven este sobre: web en [`src/api/orval-mutator.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/api/orval-mutator.ts), mobile en [`src/api/client.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/api/client.ts), MCP en [`src/apiClient.ts`](https://github.com/fintools-lab/finances-mcp/blob/main/src/apiClient.ts).

**Autenticación — dos credenciales:**

```mermaid
sequenceDiagram
  autonumber
  participant C as Web / Mobile
  participant M as finances-mcp
  participant A as API (authenticate*)
  participant DB as PostgreSQL

  Note over C,A: Sesión (JWT HS256, 7d por defecto)
  C->>A: POST /api/auth/login {email, password}
  A->>DB: ¿sesión activa en los últimos 20 min?
  alt hay otra sesión activa
    A-->>C: 409 SESSION_ALREADY_ACTIVE
  else
    A->>DB: User.sessionId = uuid nuevo
    A-->>C: { token (sid), expiresIn }
  end
  C->>A: GET /api/... Bearer JWT
  A->>DB: blacklist → verify → user activo → sid == User.sessionId
  A-->>C: 200 · o 440 SESSION_REVOKED si otra sesión tomó el lugar

  Note over M,A: Token personal (fpat_, SHA-256 en BD)
  M->>A: POST /auth/login + POST /users/tokens (desde la página local del MCP)
  A-->>M: fpat_… (se muestra una vez)
  M->>A: POST /auth/logout (libera la sesión)
  M->>A: GET /api/transactions Bearer fpat_…
  A->>DB: hash → no revocado/no expirado → scope por método
  A-->>M: 200 (sin tocar sid ni la sesión web)
```

- `authenticateJWT` (solo sesión) es el default; `authenticateUserOrApiToken` abre una ruta a tokens de forma explícita, y [`src/tests/apiTokens/routeExposure.test.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/tests/apiTokens/routeExposure.test.ts) congela la lista.
- **Sesión única**: [`src/services/auth.service.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/auth.service.ts) bloquea el login si hay otra sesión usada en los últimos `SESSION_INACTIVITY_WINDOW_MIN` (20) minutos y, si no la hay, invalida la anterior. Esto afecta directamente a mobile (ver §6, riesgo R1).

**MCP.** Proceso stdio local lanzado por Claude. Un entorno = un servidor registrado (`finances-local`, `finances-prod`). La OCR de las capturas la hace Claude; el MCP solo envía hashes y filas a `POST /api/transactions/import/screenshots[/check]`.

### 2.4 Despliegue y runtime (lo que muestran los repos)

| Pieza | Dónde corre | Evidencia |
|---|---|---|
| API | Railway, imagen del [`Dockerfile`](https://github.com/fintools-lab/api-gamification-finances/blob/development/Dockerfile) (4 etapas, `node:22-slim`), `numReplicas: 1`, healthcheck `/health`, migraciones en `preDeployCommand` | [`railway.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/railway.json), [`Dockerfile`](https://github.com/fintools-lab/api-gamification-finances/blob/development/Dockerfile) |
| PostgreSQL | Gestionado externo (Prisma Cloud) | [`CLAUDE.md`](https://github.com/fintools-lab/api-gamification-finances/blob/development/CLAUDE.md) |
| Web | Build estático de Vite por modo (`dev`/`staging`/`production`); los repos no muestran el hosting | [`package.json`](https://github.com/fintools-lab/gamification-finances/blob/main/package.json) (`build:staging`, `build:production`), [`src/config/env.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/config/env.ts) (`VITE_API_BASE_URL`) |
| Mobile | Binarios locales iOS/Android; sin pipeline de release | [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1) ([`ios/`](https://github.com/fintools-lab/gamification-finances-mobile/tree/main/ios), [`android/`](https://github.com/fintools-lab/gamification-finances-mobile/tree/main/android), CI solo lint/format/typecheck/test) |
| MCP | En la máquina de la persona (Claude Code / Desktop) | [`finances-mcp/README.md`](https://github.com/fintools-lab/finances-mcp/blob/main/README.md) |

Versionado: el web usa release-please ([`release-please-config.json`](https://github.com/fintools-lab/gamification-finances/blob/main/release-please-config.json), v0.4.0); la API publica releases a mano ([PR "Release v2.0.0" #20](https://github.com/fintools-lab/api-gamification-finances/pull/20)) pero [`package.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/package.json) sigue en `1.0.1` y [`openapi-schema.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/openapi-schema.json) en `1.0.0`.

### 2.5 Modelo de datos (desde [`prisma/schema.prisma`](https://github.com/fintools-lab/api-gamification-finances/blob/development/prisma/schema.prisma))

```mermaid
erDiagram
  User ||--o{ Account : tiene
  User ||--o{ Budget : tiene
  User ||--o{ Transaction : registra
  User ||--o{ ApiToken : emite
  User ||--o{ ImportBatch : importa
  User ||--o{ ImportImage : importa
  Account ||--o{ Transaction : mueve
  Account ||--o{ IncomeItem : "recibe ingreso"
  Budget ||--o{ IncomeItem : "planea (cascade)"
  Budget ||--o{ ExpenseItem : "planea (cascade)"
  Budget |o--o{ Transaction : "asignada a"
  IncomeItem |o--o{ Transaction : "vinculada a"
  ExpenseItem |o--o{ Transaction : "vinculada a"
  ImportBatch |o--o{ Transaction : "creó"
  ImportBatch ||--o{ ImportImage : contiene

  User {
    string id PK
    string email UK
    string password "bcrypt cost 12"
    string role
    boolean isActive
    string sessionId "sid vigente (sesion unica)"
    datetime sessionLastActivityAt
  }
  Account {
    string id PK
    string userId FK
    string type "checking|savings|credit_card|vales"
    int balanceCents "fuente de verdad"
    float balance "legacy, por eliminar"
    string currency "MXN"
  }
  Transaction {
    string id PK
    string userId FK
    string accountId FK
    string budgetId FK "nullable"
    datetime date
    datetime occurredAt "timestamptz, nullable (expand)"
    int amountCents
    string type "income|expense"
    string vendor
    string source "manual|xlsx|screenshot|statement"
    string importHash "unique por user"
    string fingerprint "no unico"
  }
  Budget {
    string id PK
    string userId FK
    int year
    int month "0-11, unique user+year+month"
  }
  IncomeItem {
    string id PK
    string budgetId FK
    string accountId FK
    int amountCents
    string type
  }
  ExpenseItem {
    string id PK
    string budgetId FK
    int amountCents
    string type "Fixed|Variable"
  }
  ApiToken {
    string id PK
    string userId FK
    string tokenHash UK "sha256"
    string tokenPrefix
    string scopes "read|write"
    datetime expiresAt
    datetime revokedAt
  }
  ImportBatch {
    string id PK
    string userId FK
    string accountId
    int inserted
    int skippedAsDuplicate
  }
  ImportImage {
    string id PK
    string userId FK
    string sha256 "unique user+sha256"
    string batchId FK
  }
  BlacklistedToken {
    string id PK
    string token UK
    string userId
    datetime expiresAt
  }
```

Notas:
- `BlacklistedToken` no tiene relación con `User` (solo `userId` suelto).
- El dinero está a mitad de una migración expand/contract: `*Cents` es la fuente de verdad y las columnas `Float` (`balance`, `amount`, `installmentOriginal`) siguen escribiéndose ([`src/services/ledgerRules.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/ledgerRules.ts), `balanceIncrement`).
- La [PR #24](https://github.com/fintools-lab/api-gamification-finances/pull/24) de la API (sin merge) añade `PlannedEvent`; la [PR #17](https://github.com/fintools-lab/api-gamification-finances/pull/17) (sin merge) añade la integración con Google.
- Las tablas de gamificación originales (`UserProgress`, `Achievement`, `Badge`, `UserProfile`, `UserWallet`) se crearon en [`20260118230413_init`](https://github.com/fintools-lab/api-gamification-finances/tree/development/prisma/migrations/20260118230413_init) y se borraron un día después en [`20260119000139_remove_gamification_models`](https://github.com/fintools-lab/api-gamification-finances/tree/development/prisma/migrations/20260119000139_remove_gamification_models).

---

## 4. Aspectos transversales

### 4.1 Auth y sesión: web vs. mobile

| | Web (hoy) | Mobile ([PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1)) | MCP (hoy) | Propuesta |
|---|---|---|---|---|
| Credencial | JWT de sesión | JWT de sesión | `fpat_` (90 días) | Web y mobile: JWT de sesión **por dispositivo**; MCP sin cambios |
| Almacenamiento | `localStorage` ([`src/config/api-client.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/config/api-client.ts)) | `react-native-keychain`, `AFTER_FIRST_UNLOCK_THIS_DEVICE_ONLY` ([`src/api/tokenStorage.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/api/tokenStorage.ts)) | macOS Keychain | Web: mantener por ahora; mover a cookie `HttpOnly` cuando haya refresh token |
| Expiración | 7 días, sin refresh | 7 días, sin refresh | 90 días | Access token corto (15–60 min) + refresh token rotativo, guardado en Keychain en mobile |
| Cierre de sesión por otro dispositivo | 440 → pantalla "sesión bloqueada" ([`src/app/session/SessionBlockedGate.tsx`](https://github.com/fintools-lab/gamification-finances/blob/main/src/app/session/SessionBlockedGate.tsx)) | 401/440 → sign out | No aplica | Desaparece: cada dispositivo tiene su sesión |

**Recomendación ([ADR-05](./decisions/adr-05-sesiones-por-dispositivo.md)):** cambiar la sesión única por una tabla `Session` (`id`, `userId`, `deviceName`, `platform`, `lastActivityAt`, `revokedAt`, `refreshTokenHash`). El JWT conserva `sid`, pero se valida contra `Session` en vez de `User.sessionId`. Se mantiene la idea de "una sesión por dispositivo" y se gana la lista de dispositivos y el cierre remoto (`DELETE /api/users/sessions/:id`). El blacklist (`BlacklistedToken`) deja de hacer falta: revocar la sesión basta.

### 4.2 Tipos compartidos entre clientes

Hoy hay **tres copias** del contrato:

| Cliente | Cómo obtiene los tipos | Riesgo |
|---|---|---|
| Web | Orval genera [`src/api/generated/`](https://github.com/fintools-lab/gamification-finances/tree/main/src/api/generated) desde una copia de [`openapi-schema.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/openapi-schema.json); CI [`api-contract.yml`](https://github.com/fintools-lab/gamification-finances/blob/main/.github/workflows/api-contract.yml) detecta drift. Pero hay fetchers a mano (18 marcas `TODO(openapi)`) porque el spec no las documenta | Bajo para lo generado; alto para lo legacy |
| Mobile | [`src/api/types.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/api/types.ts) a mano ("mirrored from api-gamification-finances") | Alto: se desincroniza en silencio |
| MCP | Schemas zod a mano en [`src/tools/*.ts`](https://github.com/fintools-lab/finances-mcp/tree/main/src/tools) | Medio (lo dice su [`CLAUDE.md`](https://github.com/fintools-lab/finances-mcp/blob/main/CLAUDE.md): "the tools here break silently") |

**Recomendación ([ADR-06](./decisions/adr-06-openapi-como-contrato.md)):** el OpenAPI de la API es el único contrato y cada cliente **genera** de él. Primero hay que completar el spec (hoy solo documenta 16 paths: faltan `/accounts`, el CRUD de `/transactions`, `GET/POST /budgets`, `/users/profile`, `/transactions/summary` y `/monthly`). Después, mobile adopta Orval (mismo [`orval.config.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/orval.config.ts) y mutator que el web, cliente `fetch`) y el MCP puede generar sus zod con `orval --client zod`. No se recomienda un paquete npm de tipos aparte: el spec ya es ese paquete y los tres repos ya lo copian.

### 4.3 Manejo de errores

Bien resuelto en la API: `AppError` con `errorCode` estable, un único renderer, 404 para recursos ajenos, 440 reservado para sesión revocada ([`src/middleware/errorHandler.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/middleware/errorHandler.ts), [`src/tests/security/errorHandler.test.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/tests/security/errorHandler.test.ts)). El web normaliza en [`src/shared/errors/normalize.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/shared/errors/normalize.ts) con un catálogo [`error-codes.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/shared/errors/error-codes.ts); el mobile en [`src/api/errors.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/api/errors.ts); el MCP en [`src/tools/result.ts`](https://github.com/fintools-lab/finances-mcp/blob/main/src/tools/result.ts).

Propuesta: publicar la lista de `errorCode` como `enum` en el OpenAPI (`components.schemas.ErrorCode`) para que los clientes generen el catálogo en lugar de copiarlo. Los errores nuevos de gamificación deben ser pocos, porque la gamificación nunca debe hacer fallar una transacción (ver [gamification.md §3.6](./gamification.md#36-integración-en-la-api)).

### 4.4 Validación

- API: `express-validator` en [`src/validators/*.validator.ts`](https://github.com/fintools-lab/api-gamification-finances/tree/development/src/validators) + middleware `validate` → `VALIDATION_ERROR` con `errors[]`.
- Web: react-hook-form + `applyFieldErrors` para mapear los errores del backend.
- Mobile: zod; [`src/features/transactions/schema.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/features/transactions/schema.ts) replica `createTransactionValidation` a mano.
- MCP: zod que replica los validadores ("Mirror the API's express-validator rules").

Propuesta: que el OpenAPI exprese las restricciones (`format: uuid`, `maximum: 100`, `minimum`, `enum`) y que los clientes generen sus schemas zod (Orval `zod`). Así los validadores del cliente salen del contrato. Inconsistencias que conviene unificar: `budgetId` es **obligatorio** en `POST /transactions` ([`src/services/transaction.service.ts:46`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/transaction.service.ts#L46)) pero la importación por capturas lo **deriva** de la fecha (`budgetPeriodOf`); y los meses son 0–11 en `/budgets` pero 1–12 en `/transactions/monthly/:year/:month` (los tres clientes convierten a mano).

### 4.5 Testing

| Repo | Qué hay | Qué falta |
|---|---|---|
| API | Vitest con Prisma mockeado: seguridad ([`src/tests/security/`](https://github.com/fintools-lab/api-gamification-finances/tree/development/src/tests/security)), reglas de dinero, importaciones, tokens | Ningún test toca PostgreSQL (lo dice `CLAUDE.md`). El motor de gamificación necesita tests de integración reales (concurrencia, constraints únicos) → BD de test efímera en CI (servicio `postgres` en GitHub Actions + `prisma migrate deploy`) |
| Web | Vitest + Testing Library + tests del mutator; MSW recomendado en [`CLAUDE.md`](https://github.com/fintools-lab/gamification-finances/blob/main/CLAUDE.md) | CI que los ejecute (ver CI) |
| Mobile | Jest + RNTL, 31 tests, flujo Maestro opcional | Contra la API real; Android sin verificar |
| MCP | Vitest con `stubFetch()` y cliente MCP real en memoria | — |

### 4.6 CI

| Repo | Workflows | Brecha |
|---|---|---|
| API | [`.github/workflows/ci.yml`](https://github.com/fintools-lab/api-gamification-finances/blob/development/.github/workflows/ci.yml): type-check, lint, test, build, `yarn audit` de deps runtime, gitleaks | El job `secrets` (gitleaks-action) falla hoy; lo arregla la [PR #25](https://github.com/fintools-lab/api-gamification-finances/pull/25) (abierta) |
| Web | [`api-contract.yml`](https://github.com/fintools-lab/gamification-finances/blob/main/.github/workflows/api-contract.yml) (check + drift), [`release-please.yml`](https://github.com/fintools-lab/gamification-finances/blob/main/.github/workflows/release-please.yml) | **No hay CI de lint/type-check/test/build**; solo hooks de husky locales |
| Mobile | [`ci.yml`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/.github/workflows/ci.yml): lint, format, typecheck, test | Sin build nativo |
| MCP | typecheck, lint, test, audit, gitleaks (según su [`CLAUDE.md`](https://github.com/fintools-lab/finances-mcp/blob/main/CLAUDE.md)) | — |

### 4.7 Observabilidad

Hoy: `@aglaya/logger` ([`src/config/logger.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/config/logger.ts)) + `morgan('combined')`, `/health` sin chequeo de BD, y los logs de Railway. No hay request id, ni tracking de errores, ni métricas.

Propuesta, en orden de valor/costo:
1. Middleware `requestId` (`X-Request-Id` entrante o `randomUUID()`), devuelto en la respuesta e incluido en cada línea de log y en el sobre de error 500, para poder correlacionar un reporte con su log.
2. Logs JSON de una línea en producción (`userId`, `route`, `status`, `durationMs`, `requestId`), nunca el body ni tokens.
3. Tracking de errores (Sentry o similar) en API, web y mobile, con el mismo `requestId`.
4. `/health/ready` que hace `SELECT 1` (el `/health` actual responde OK aunque la BD esté caída).
5. Métricas de producto de la gamificación derivadas del ledger `XpEvent` (no necesitan otra herramienta: una query).

---

## 6. Brechas y riesgos encontrados

Ordenados por impacto. **R** = riesgo, con dónde se ve.

| # | Hallazgo | Evidencia | Impacto | Acción propuesta |
|---|---|---|---|---|
| R1 | **Sesión única vs. mobile.** Con el web abierto, el login en mobile da `SESSION_ALREADY_ACTIVE`; si el web lleva 20 min inactivo, el login móvil cierra el web (440). El login del MCP por navegador choca igual (su página ya muestra ese mensaje) | [`src/services/auth.service.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/auth.service.ts) (`isSessionActive`), [`finances-mcp/src/auth/loginServer.ts`](https://github.com/fintools-lab/finances-mcp/blob/main/src/auth/loginServer.ts) (`ERRORS.SESSION_ALREADY_ACTIVE`) | Bloquea usar web + mobile a la vez | Sesiones por dispositivo (§4.1, [ADR-05](./decisions/adr-05-sesiones-por-dispositivo.md)) |
| R2 | **OpenAPI incompleto**: 16 paths documentados; accounts, CRUD de transactions, budgets list/get/create y profile no están | [`openapi-schema.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/openapi-schema.json); web `TODO(openapi)` ×18 | Los clientes escriben a mano lo que debería generarse | Documentar las rutas que faltan (roadmap F2) |
| R3 | **Gamificación sin backend**: el web espera `level`, `experience`, `coins`, `achievements` en `/users/profile` y llama a `GET /users/stats`, que no existe (404). Mobile la calcula en el cliente | web [`src/features/profile/model/progress.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/features/profile/model/progress.ts), [`src/features/profile/api/profileFetchers.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/features/profile/api/profileFetchers.ts); mobile [`src/features/gamification/model.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/features/gamification/model.ts) | El perfil web muestra nivel 0 y racha "—"; web y mobile no pueden coincidir | Motor en la API ([gamification.md](./gamification.md)) |
| R4 | **Reglas de XP del cliente explotables**: XP por cada transacción sin tope y por saldo neto; la racha se calcula sobre `transaction.date` (una importación retroactiva "crea" racha) | mobile `computeXp`, `computeStreak` | XP falsificable; premia tener dinero, no el hábito | Reglas nuevas con topes y racha por día de actividad ([gamification.md §3.3](./gamification.md#33-modelo-de-dominio)) |
| R5 | **Tokens de diseño duplicados a mano**: el mobile copia en hex los HSL del web | mobile [`src/theme/colors.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/colors.ts) ("mirrored from the web app") vs. web [`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css) | Deriva visual en cuanto cambie uno | Paquete de tokens en [`fintools-lab/design-system`](https://github.com/fintools-lab/design-system) ([design-system.md](./design-system.md)) |
| R6 | `BlacklistedToken` crece sin límite: `cleanExpiredTokens()` existe pero nadie lo llama | [`src/utils/tokenUtils.ts:67`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/utils/tokenUtils.ts#L67) | Tabla y consulta en cada request crecen | Limpieza programada o eliminar el blacklist con ADR-05 |
| R7 | El web no tiene CI de calidad | [`gamification-finances/.github/workflows/`](https://github.com/fintools-lab/gamification-finances/tree/main/.github/workflows) | Regressions llegan a `development` | Workflow lint/type-check/test/build |
| R8 | Rate limiter y blacklist pensados para 1 réplica: `express-rate-limit` con store en memoria | [`src/server.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/server.ts), [`src/middleware/rateLimiters.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/middleware/rateLimiters.ts), [`railway.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/railway.json) (`numReplicas: 1`) | Al escalar a 2+ réplicas, los límites se multiplican | Documentar el límite; store en Postgres/Redis si se escala |
| R9 | Expand/contract a medias: columnas `Float` de dinero y `occurredAt` nullable | [`prisma/schema.prisma`](https://github.com/fintools-lab/api-gamification-finances/blob/development/prisma/schema.prisma) | Doble escritura y riesgo de desincronía | Migraciones *contract* cuando todos los caminos escriban cents/`occurredAt` |
| R10 | `POST /transactions` sin `Idempotency-Key`: un reintento de red en mobile duplica el gasto (y con gamificación, el XP) | finances-mcp [`CLAUDE.md`](https://github.com/fintools-lab/finances-mcp/blob/main/CLAUDE.md) lo señala como bloqueante para `create_transaction` | Duplicados en redes móviles | Soportar `Idempotency-Key` (roadmap F5) |
| R11 | Sin request id, error tracking ni readiness | §4.7 | Diagnóstico lento | §4.7 |
| R12 | Versiones desalineadas: release v2.0.0 vs [`package.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/package.json) 1.0.1 vs spec 1.0.0; `/health` "API de Gamificación…" | [`package.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/package.json), [`openapi-schema.json`](https://github.com/fintools-lab/api-gamification-finances/blob/development/openapi-schema.json), [`src/server.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/server.ts) | Clientes no pueden razonar sobre compatibilidad | Versión del spec = versión de la API (release-please como en el web) |
| R13 | Restos de tipado débil: `as any` en servicios (8), `BaseRepository` con `@ts-expect-error`, [`src/models/BlacklistedToken.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/models/BlacklistedToken.ts) fuera de la arquitectura de capas | [`src/services/auth.service.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/auth.service.ts), [`src/repositories/base.repository.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/repositories/base.repository.ts) | Errores que el compilador no ve | Limpieza oportunista al tocar esos archivos |
| R14 | Tres gestores de paquetes (yarn 1 en API/web, npm en mobile, pnpm en MCP) | `package.json` de cada repo | Complica compartir paquetes y scripts | Elegir uno al montar [`fintools-lab/design-system`](https://github.com/fintools-lab/design-system) (ver [ADR-07](./decisions/adr-07-design-system-repo-propio.md)) |
| R15 | Copy de UI en inglés con `TODO(i18n)` mientras la persona usuaria escribe en español | web [`LevelProgressCard.tsx`](https://github.com/fintools-lab/gamification-finances/blob/main/src/features/profile/components/LevelProgressCard.tsx) | Los textos de logros necesitarán i18n | Los logros se devuelven con `code`; el texto vive en el cliente con i18n |
