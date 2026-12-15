# ADR-01 · La gamificación se calcula en la API, al escribir, sobre un ledger de XP

[← Decisiones](./README.md) · [Índice](../README.md)

**Estado:** Propuesta

- **Contexto:** hoy no hay backend (la API borró sus tablas en [`20260119000139_remove_gamification_models`](https://github.com/fintools-lab/api-gamification-finances/tree/development/prisma/migrations/20260119000139_remove_gamification_models)); el web muestra ceros y el mobile calcula en el cliente con reglas fáciles de falsificar ([`src/features/gamification/model.ts`](https://github.com/fintools-lab/gamification-finances-mobile/blob/main/src/features/gamification/model.ts)).
- **Decisión:** módulo `src/services/gamification/` en la API. `recordInTx(tx, event)` corre dentro de la misma `prisma.$transaction` que la transacción financiera, escribe un `XpEvent` con clave única y actualiza `UserProgress`. Lo que depende del calendario (cierre de mes, retos) se evalúa de forma lazy al leer.
- **Alternativas:** (a) calcular al leer desde `Transaction`: sin historial ni "momento" de desbloqueo y cada vez más caro; (b) en el cliente: tres verdades distintas y falsificable; (c) outbox + worker: correcto a gran escala, pero hoy hay 1 réplica, sin cola ni worker, y la recompensa no sería inmediata.
- **Consecuencias:** +3–5 queries por escritura de transacción (aceptable a este volumen); tests de integración con Postgres real; el ledger permite auditar y recalcular si cambian las reglas.
