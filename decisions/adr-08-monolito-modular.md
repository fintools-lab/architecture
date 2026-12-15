# ADR-08 · Seguimos con un monolito modular

[← Decisiones](./README.md) · [Índice](../README.md)

**Estado:** Propuesta

- **Decisión:** la gamificación es un módulo dentro de la API, con su propio servicio, repositorio y rutas, comunicado con el resto vía `recordInTx` (un puerto interno).
- **Alternativa:** microservicio de gamificación con eventos: duplica auth, deploy y BD para un sistema con 1 réplica y pocos usuarios, y rompe la atomicidad transacción + XP.
- **Consecuencias:** si algún día hace falta separarlo, el puerto `recordInTx` es la costura (se cambiaría por un outbox).
