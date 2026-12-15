# ADR-06 · El OpenAPI es el único contrato y los clientes lo generan

[← Decisiones](./README.md) · [Índice](../README.md)

**Estado:** Propuesta

- **Decisión:** completar el spec (F2 del [roadmap](../roadmap.md)) y generar: web con Orval (ya), mobile con Orval (A8b), MCP con zod generado cuando convenga. CI de drift en cada cliente, como [`api-contract.yml`](https://github.com/fintools-lab/gamification-finances/blob/main/.github/workflows/api-contract.yml) del web.
- **Alternativas:** paquete npm de tipos compartidos (otra copia que publicar y versionar); tRPC/ts-rest (reescritura de la API y acopla a TypeScript); seguir copiando a mano (el estado actual del mobile y MCP).
- **Consecuencias:** cada cambio de API exige `@openapi` JSDoc correcto; la CI del web ya avisa del drift.
