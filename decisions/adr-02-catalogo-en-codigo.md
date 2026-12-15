# ADR-02 · Catálogo de logros y retos en código, no en BD

[← Decisiones](./README.md) · [Índice](../README.md)

**Estado:** Propuesta

- **Decisión:** `catalog.ts` con `code` estable, predicado, rareza y XP; la BD guarda solo desbloqueos y progreso. Los textos viven en los clientes por `code` (i18n).
- **Alternativas:** tablas `Achievement`/`Badge` con criterios genéricos (`criteriaType`, `criteriaValue`), como el esquema borrado: piden un intérprete de criterios y un panel de admin que no existe.
- **Consecuencias:** un logro nuevo = PR + deploy (aceptable con un solo equipo); los predicados se testean como funciones puras.
