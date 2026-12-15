# Preguntas abiertas para el dueño

[← Decisiones](./README.md) · [Índice](../README.md)

| # | Pregunta | Opciones / recomendación |
|---|---|---|
| P1 | ¿La sesión única fue una decisión de seguridad deliberada o se puede pasar a sesiones por dispositivo ([ADR-05](./adr-05-sesiones-por-dispositivo.md))? ¿Límite de dispositivos? | Recomendado: por dispositivo, máx. 5, con cierre remoto |
| P2 | ¿Los usuarios existentes empiezan en cero o se hace backfill del historial? | Recomendado: backfill de contadores y logros (no de XP por transacción ni de racha) |
| P3 | ¿Monedas (`coins`, que el web ya muestra) sí o no? Sin algo en qué gastarlas no aportan | Recomendado: quitarlas, o usarlas solo para "protector de racha" |
| P4 | ¿Las importaciones (capturas/Excel) cuentan para la racha y el XP? | Recomendado: sí para la racha (día de la importación), XP solo por lote |
| P5 | ¿Las metas de ahorro (hoy locales en mobile) pasan a la API como recurso `Goal`? | Recomendado: sí, después del motor (A13) |
| P6 | Design system: ~~¿repo separado o monorepo?~~ (resuelto: repo separado, [`fintools-lab/design-system`](https://github.com/fintools-lab/design-system)). ¿Paquetes privados (GitHub Packages) o públicos en npm como `@aglaya/*`? ¿Scope `@fintools`? | Recomendado: repo separado, GitHub Packages privado |
| P7 | ¿El MCP puede leer la gamificación (abrir `/gamification/*` a tokens)? | Recomendado: sí, solo lectura |
| P8 | Idioma de la UI: ¿español por defecto con i18n, o inglés? (el web tiene copy en inglés con `TODO(i18n)`) | Afecta a cómo se entregan los textos de logros |
| P9 | ¿La [PR #1](https://github.com/fintools-lab/gamification-finances-mobile/pull/1) de mobile se mergea ya con mocks, o espera a F4 + A4? | Recomendado: mergear ya (aislada), conectarla después |
| P10 | ¿Se mantiene `budgetId` obligatorio en `POST /transactions` o se deriva de la fecha como en la importación por capturas? | Recomendado: derivarlo si no viene (simplifica el registro rápido en mobile) |
