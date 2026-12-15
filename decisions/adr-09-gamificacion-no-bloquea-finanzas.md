# ADR-09 · Gamificación nunca bloquea lo financiero

[← Decisiones](./README.md) · [Índice](../README.md)

**Estado:** Propuesta

- **Decisión:** `recordInTx` corre en un savepoint; si falla se registra el error y `rewards: null`; flag `GAMIFICATION_ENABLED`.
- **Alternativa:** que un fallo haga rollback de todo: más simple, pero un bug en un logro impediría registrar gastos.
