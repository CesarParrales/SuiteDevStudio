# Learnings — laravel-backend

Registro de lecciones de uso. `skill-evolution` consolida las pendientes en el SKILL.md y las mueve a Consolidadas.

## Pendientes

<!-- Formato de entrada:
### YYYY-MM-DD · contexto breve
- Tipo: gap | corrección | mejora
- Hallazgo: ...
- Cambio propuesto: ...
-->

## Consolidadas

### 2026-12-12 · Tenancy for Laravel
- **Tipo:** mejora
- **Hallazgo:** la skill no tenía herramienta para SaaS multi-tenant; el scope `user_id` se leía como si lo fuera
- **Acción:** → `references/tenancy.md` (stancl/tenancy MIT, opt-in). Sin boilerplate de pago

### 2026-10-21 · Fallos tardíos del código generado
- **Tipo:** mejora
- **Hallazgo:** N+1 en accessors, validación en el controlador y escrituras sin transacción pasan el merge y fallan después
- **Acción:** → aplicado 2026-10-21 en `references/vibe-fallos.md`
