# ADR-03 · La racha cuenta días de actividad (hora local), no fechas de transacción

[← Decisiones](./README.md) · [Índice](../README.md)

**Estado:** Propuesta

- **Decisión:** `lastActiveDay` = día en `America/Cancun` en que la persona registró o importó. Las importaciones cuentan como actividad del día en que se hacen.
- **Alternativa:** días con `transaction.date` (el mobile hoy): una importación retroactiva fabrica rachas.
- **Consecuencias:** la racha mide el hábito real. Si algún día hay usuarios en otras zonas horarias, hará falta `User.timezone` (hoy todo el sistema asume `America/Cancun`).
