# ADR-04 · La recompensa viaja en la respuesta de la mutación

[← Decisiones](./README.md) · [Índice](../README.md)

**Estado:** Propuesta

- **Decisión:** clave opcional `rewards` en el sobre de `POST/PUT/DELETE /transactions` y de las importaciones; `data` no cambia. Respaldo: `achievements.unseen` en `GET /gamification/me` + `POST …/seen`.
- **Alternativas:** volver a pedir `/gamification/me` y comparar (doble petición, condición de carrera); WebSocket/SSE (infraestructura nueva para un evento que siempre sigue a una petición del mismo cliente); push notifications (útiles después para "racha en riesgo", no para la celebración inmediata).
- **Consecuencias:** compatible hacia atrás; los clientes generados necesitan el tipo `rewards` en el schema del sobre.
