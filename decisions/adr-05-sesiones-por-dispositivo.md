# ADR-05 · Sesiones por dispositivo en lugar de sesión única

[← Decisiones](./README.md) · [Índice](../README.md)

**Estado:** Propuesta

- **Contexto:** [`auth.service.ts`](https://github.com/fintools-lab/api-gamification-finances/blob/development/src/services/auth.service.ts) bloquea un segundo login (`SESSION_ALREADY_ACTIVE`) o revoca el anterior (440). Con mobile, usar web y teléfono a la vez es imposible; el login del MCP choca igual.
- **Decisión:** tabla `Session`; el `sid` del JWT apunta a una fila; revocar = `revokedAt`. Después, refresh token rotativo y access token corto.
- **Alternativas:** (a) mantener la sesión única: mobile inusable junto al web; (b) que mobile use tokens `fpat_`: mezcla credenciales de automatización con las de una persona y saltaría la política de sesiones; (c) solo refresh tokens sin tabla: no resuelve la convivencia.
- **Consecuencias:** se pierde la garantía de "una sola sesión" (si era un requisito de seguridad deliberado, se sustituye por la lista de dispositivos y el cierre remoto); se puede eliminar `BlacklistedToken`.
