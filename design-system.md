# 5. Design system compartido

[← Volver al índice](./README.md)

> Esto es una recomendación para el siguiente paso. Se construye en [`fintools-lab/design-system`](https://github.com/fintools-lab/design-system) (repo ya creado, todavía vacío); este documento es su diseño de partida.

## 5.1 Punto de partida

| | Web ([`gamification-finances`](https://github.com/fintools-lab/gamification-finances)) | Mobile ([`gamification-finances-mobile`](https://github.com/fintools-lab/gamification-finances-mobile), [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1)) |
|---|---|---|
| Tokens de color | Variables CSS HSL en dos capas en [`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css): primitivas `--p-*` (zinc, emerald, mint, rose, amber, sky, violet) y semánticas (`--income`, `--expense`, `--savings`, `--xp`, `--level`, `--streak`, `--success`…), con tema `.dark` "deep space" | [`src/theme/colors.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/colors.ts): **copia a mano en hex** de las mismas primitivas y semánticas, light + dark |
| Puente a estilos | [`tailwind.config.js`](https://github.com/fintools-lab/gamification-finances/blob/main/tailwind.config.js) mapea cada token a `hsl(var(--x) / <alpha-value>)`; [`src/lib/tokens.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/lib/tokens.ts) para charts/SVG; tokens de layout bento (`sidebar`, `gutter`, `card`) | `ThemeProvider` + `useTheme()`; [`spacing.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/spacing.ts), [`typography.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/typography.ts) |
| Tipografía | Hanken Grotesk + JetBrains Mono (`@fontsource/*`) | Mismas fuentes como TTF en [`assets/fonts`](https://github.com/fintools-lab/gamification-finances-mobile/tree/main/assets/fonts) |
| Movimiento | `duration` en [`src/lib/tokens.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/lib/tokens.ts) (75/150/200/300 ms) | — |
| Componentes | shadcn/Radix + capa de dominio documentada en [`docs/design-system.md`](https://github.com/fintools-lab/gamification-finances/blob/main/docs/design-system.md): `Money`, `Stat`, `EmptyState`, `ErrorState`, `PageHeader`, `TxTypePill`, `TransactionRow`, `MoneyInput`, `Inline*`, `FieldError`, `LevelBadge`, `XPProgressBar` | `AppText`, `Badge`, `Button`, `Card`, `Money`, `ProgressBar`, `Screen`, `SegmentedControl`, `StatTile`, `StateViews`, `TextField`, `TransactionRow`, `XPProgressBar` |
| Contrato | [`docs/design-system.md`](https://github.com/fintools-lab/gamification-finances/blob/main/docs/design-system.md) (implementación) + [`docs/brand-brief.md`](https://github.com/fintools-lab/gamification-finances/blob/main/docs/brand-brief.md) (intención) | Ninguno propio; "mirrored from the web" |

Conclusión: el **vocabulario ya es el mismo** en las dos plataformas (mismos nombres semánticos, mismas fuentes, componentes casi gemelos). Lo que falta es una fuente única para no copiar valores a mano.

## 5.2 Dónde debe vivir

**Recomendación ([ADR-07](./decisions/adr-07-design-system-repo-propio.md)): un repo propio, [`fintools-lab/design-system`](https://github.com/fintools-lab/design-system) (ya creado, vacío), con un workspace pnpm y paquetes publicados en GitHub Packages bajo el scope de la org.**

```
fintools-lab/design-system
├─ tokens/                       ← fuente única, formato DTCG (W3C Design Tokens JSON)
│  ├─ color.primitive.json
│  ├─ color.semantic.light.json
│  ├─ color.semantic.dark.json
│  ├─ typography.json · space.json · radius.json · motion.json · elevation.json
├─ packages/
│  ├─ tokens/        @fintools/tokens        build con Style Dictionary v4
│  │    dist/css/tokens.css              :root{--income: 153 74% 32%;…} .dark{…}  (tripletas HSL, compatibles con shadcn)
│  │    dist/tailwind/preset.js          colors/spacing/radius/fontFamily → hsl(var(--x) / <alpha-value>)
│  │    dist/native/index.ts             { light: {income:'#158e58',…}, dark: {…}, space, radius, font, motion }
│  │    dist/ts/index.ts                 tipos: SemanticColor, etc. (reemplaza src/lib/tokens.ts)
│  ├─ icons/         @fintools/icons         (opcional) set de iconos de gamificación como SVG fuente
│  └─ ui-contracts/  @fintools/ui-contracts  (fase 2) tipos de props compartidos: XPProgressBarProps, AchievementCardProps…
├─ docs/                         catálogo, reglas de uso, brand brief (movido desde el web)
└─ .github/workflows/            build, tests de contraste (WCAG AA), publish con changesets
```

Los **componentes** se quedan en cada app, por plataforma (DOM/Tailwind en web, `View`/`StyleSheet` en RN), pero implementan los mismos contratos de props de `@fintools/ui-contracts` y los mismos tokens. Cuando un componente se estabilice en ambas apps se puede promover a `@fintools/ui-web` / `@fintools/ui-native` dentro del mismo repo.

Por qué un repo aparte y no un monorepo de apps:

- Los cuatro repos ya están separados, con CI, releases y gestores de paquetes distintos (yarn 1, npm, pnpm). Unir web + mobile en un monorepo es una migración grande (Metro + Vite en un workspace, hoisting de React 18 vs 19) que no aporta más que compartir tokens.
- Un paquete versionado permite que web y mobile adopten cambios de tokens a su ritmo (semver; un cambio de color es *minor*, renombrar un token es *major*).
- Ya existe un precedente: los paquetes `@aglaya/*` (api-core, logger, hooks, eslint-config) se consumen desde npm.

Alternativas descartadas en [ADR-07](./decisions/adr-07-design-system-repo-propio.md): monorepo, componentes universales (react-native-web / Tamagui) y seguir copiando.

## 5.3 Cómo llegan los tokens a cada plataforma

```mermaid
flowchart LR
  src["tokens/*.json<br/>(DTCG, hex)"] --> sd["Style Dictionary v4<br/>+ transforms propios"]
  sd --> css["tokens.css<br/>--income: 153 74% 32%"]
  sd --> tw["tailwind preset<br/>bg-income/10"]
  sd --> rn["native/index.ts<br/>colors.light.income = '#158e58'"]
  sd --> ts["types.ts<br/>SemanticColor"]
  css --> web["Web: @import en src/index.css"]
  tw --> web2["Web: presets: [fintoolsPreset] en tailwind.config.js"]
  rn --> mob["Mobile: ThemeProvider lee light/dark"]
  ts --> web
  ts --> mob
```

- **Web (Tailwind 3 con [`tailwind.config.js`](https://github.com/fintools-lab/gamification-finances/blob/main/tailwind.config.js) hoy):** `presets: [require('@fintools/tokens/tailwind')]` y `@import '@fintools/tokens/css'` al inicio de [`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css). Las clases (`bg-income`, `text-xp`) no cambian, así que el primer PR es un no-op visual. Si el web pasa a la configuración CSS-first de Tailwind 4, el paquete añade `dist/css/theme.css` con `@theme`.
- **React Native:** `import { colors, space, radius, font, motion } from '@fintools/tokens/native'`; [`src/theme/colors.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/colors.ts) se borra. El modo oscuro sigue resolviéndose en el `ThemeProvider` (RN no tiene variables CSS).
- **Fuente de verdad en hex** (lo que diseño suele manejar); el transform genera la tripleta HSL que necesita shadcn. Un test compara el CSS generado con los valores actuales de [`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css) en el primer PR.

## 5.4 Tokens iniciales

| Grupo | Tokens | Origen actual |
|---|---|---|
| Color primitivo | `zinc.{50,100,200,500,700,900,950}`, `emerald.{50,500,600,700}`, `mint.{400,500,600,950}`, `rose.{50,500,600,700}`, `amber.{50,400,500,600}`, `sky.{50,500,600}`, `violet.{500,600}`, `obsidian`, `surface`, `surfaceHigh`, `edge`, `sage` | [`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css) (`--p-*`), mobile `palette` |
| Superficies | `background`, `foreground`, `card(+fg)`, `popover(+fg)`, `muted(+fg)`, `border`, `input`, `ring`, `primary(+fg)`, `secondary(+fg)`, `accent(+fg)` | shadcn en [`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css) |
| Intención | `success`, `warning`, `info`, `danger` (cada uno `+foreground`, `+subtle`) | [`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css) |
| Finanzas | `income`, `expense`, `savings`, `amount-neutral` (+fg, +subtle) | [`src/index.css`](https://github.com/fintools-lab/gamification-finances/blob/main/src/index.css) |
| Estado de presupuesto | `budget.pending`, `budget.ok`, `budget.warning`, `budget.exceeded` → alias de muted/success/warning/danger | **Nuevo**; mapea `ItemStatus` de [`src/services/ledgerRules.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/ledgerRules.ts) |
| Gamificación | `xp`, `level`, `streak` (+fg, +subtle), `xp-gradient.{from,to}` (mint-400 → mint-600), `rarity.{common,rare,epic,legendary}` | `xp/level/streak` existen; gradiente en comentarios de `--p-mint-*`; rareza **nueva** |
| Charts | `chart.1…5`, `chart.income/expense/savings` | [`src/lib/tokens.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/lib/tokens.ts) |
| Tipografía | `font.sans` (Hanken Grotesk), `font.mono` (JetBrains Mono, cifras tabulares), escala `xs…4xl` con line-height, pesos 400/500/600/700 | `@fontsource/*`, mobile [`typography.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/typography.ts) |
| Espaciado | escala 4 pt (`0, 1=4, 2=8, 3=12, 4=16, 6=24, 8=32…`) + semánticos `gutter`, `card`, `stack`, `inline`, `container-pad` | [`tailwind.config.js`](https://github.com/fintools-lab/gamification-finances/blob/main/tailwind.config.js) (bento), mobile [`spacing.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/spacing.ts) |
| Radio | `radius.sm/md/lg` (base 0.5rem), `radius.full` | `--radius` |
| Elevación | `elevation.0…3` (sombra web; `elevation` Android / `shadow*` iOS) | [`docs/design-system.md`](https://github.com/fintools-lab/gamification-finances/blob/main/docs/design-system.md) › Elevation |
| Movimiento | `duration.{instant 75, fast 150, base 200, slow 300}`, `easing.{standard, emphasized}`, `celebration` (≈600 ms, para recompensas) | [`src/lib/tokens.ts`](https://github.com/fintools-lab/gamification-finances/blob/main/src/lib/tokens.ts) |

## 5.5 Componentes iniciales (contratos compartidos, implementación por plataforma)

| Capa | Componente | Notas |
|---|---|---|
| Primitivos | `Text`, `Button`, `Card`, `Badge`, `TextField`, `Select`/`SegmentedControl`, `ProgressBar`, `Skeleton`, `Toast`, `Modal`/`Sheet` | En web siguen siendo shadcn/Radix |
| Estados | `EmptyState`, `ErrorState`, `LoadingState` | Existen en ambos (`StateViews` en mobile) |
| Finanzas | `Money` (cifras tabulares, signo por tipo, "ocultar montos"), `MoneyInput`, `Stat`/`StatTile`, `TxTypePill`, `TransactionRow`, `BudgetUsageBar` (usa `budget.*`), `AccountCard` | `Money`/`TransactionRow` ya existen en ambos |
| **Gamificación** | `XPProgressBar` (`current`, `max`, `level`, animación de ganancia) | Existe en ambos |
| | `LevelBadge` (`level`, `tone`, `size`) | Existe en web |
| | `StreakFlame` (`days`, `atRisk`, `size`; llama apagada si `atRisk`) | Nuevo |
| | `AchievementCard` (`code`, `title`, `description`, `rarity`, `unlockedAt?`, `progress?`; bloqueado en gris) | Nuevo |
| | `AchievementGrid` | Nuevo |
| | `XpGainChip` ("+15 XP", flota y se desvanece) | Nuevo |
| | `RewardToast` / `LevelUpSheet` (consume `rewards` de la API; respeta `prefers-reduced-motion` / `AccessibilityInfo.isReduceMotionEnabled`) | Nuevo |
| | `ChallengeCard` (`title`, `progress`, `target`, `endsAt`) | Nuevo (fase 2) |

Reglas comunes: contraste AA comprobado en CI del repo de tokens, nada de color como único portador de significado (iconos + texto en estados de presupuesto y rareza), tamaño táctil ≥ 44 pt en mobile.
