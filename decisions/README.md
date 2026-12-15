# 8. Decisiones (estilo ADR)

[← Volver al índice](../README.md)

Estado: **Propuesta** en todas, hasta que el dueño las acepte. Formato: contexto → decisión → alternativas → consecuencias. Un archivo por decisión.

| ADR | Decisión |
|---|---|
| [ADR-01](./adr-01-gamificacion-en-la-api.md) | La gamificación se calcula en la API, al escribir, sobre un ledger de XP |
| [ADR-02](./adr-02-catalogo-en-codigo.md) | Catálogo de logros y retos en código, no en BD |
| [ADR-03](./adr-03-racha-por-dia-de-actividad.md) | La racha cuenta días de actividad (hora local), no fechas de transacción |
| [ADR-04](./adr-04-recompensa-en-la-respuesta.md) | La recompensa viaja en la respuesta de la mutación |
| [ADR-05](./adr-05-sesiones-por-dispositivo.md) | Sesiones por dispositivo en lugar de sesión única |
| [ADR-06](./adr-06-openapi-como-contrato.md) | El OpenAPI es el único contrato y los clientes lo generan |
| [ADR-07](./adr-07-design-system-repo-propio.md) | Design system: repo propio ([`fintools-lab/design-system`](https://github.com/fintools-lab/design-system)) con tokens DTCG; componentes por plataforma |
| [ADR-08](./adr-08-monolito-modular.md) | Seguimos con un monolito modular |
| [ADR-09](./adr-09-gamificacion-no-bloquea-finanzas.md) | Gamificación nunca bloquea lo financiero |

Preguntas que el dueño debe responder antes de algunos pasos del roadmap: [open-questions.md](./open-questions.md) (P1–P10).

Para añadir una decisión: nuevo archivo `adr-NN-<tema>.md` con el mismo formato y una fila en esta tabla.
