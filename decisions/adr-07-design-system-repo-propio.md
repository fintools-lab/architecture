# ADR-07 · Design system: repo propio con tokens DTCG; componentes por plataforma

[← Decisiones](./README.md) · [Índice](../README.md)

**Estado:** Propuesta · El repo [`fintools-lab/design-system`](https://github.com/fintools-lab/design-system) ya existe (creado, vacío); el diseño de partida está en [design-system.md](../design-system.md).

- **Decisión:** [`fintools-lab/design-system`](https://github.com/fintools-lab/design-system) con `@fintools/tokens` (Style Dictionary → CSS, preset de Tailwind, objeto RN, tipos) y `@fintools/ui-contracts`; los componentes se implementan en cada app. pnpm en el repo nuevo (como el MCP).
- **Alternativas:** (a) monorepo web + mobile: comparte más, pero es una migración grande (Vite + Metro, React 18 vs 19, tres gestores de paquetes); (b) componentes universales con react-native-web o Tamagui: el web ya está en shadcn/Radix y Tailwind y habría que reescribirlo; (c) seguir copiando ([`src/theme/colors.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/theme/colors.ts)): ya hay deriva potencial.
- **Consecuencias:** un paso de publicación más; los cambios de tokens llegan por versión. Se puede revisar si el número de componentes compartidos crece mucho.
