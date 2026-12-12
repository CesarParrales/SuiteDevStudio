# Multi-tenant — Tenancy for Laravel

```
last_updated: 2026-12-12
revisar_cada: 90 días
fuente: https://tenancyforlaravel.com
paquete: stancl/tenancy (MIT, gratis)
```

Herramienta **factible** para stacks Laravel de la suite cuando el producto es SaaS multi-tenant de verdad: cada tenant tiene sus propios usuarios y recursos, servidos desde **una** instancia de la app.

No es default. Un CRUD de un solo cliente, o “las tareas del usuario logueado”, no lo necesita.

## Cuándo sí / cuándo no

| Situación | Decisión |
|-----------|----------|
| Cada cliente (empresa) tiene usuarios, datos, archivos y colas propios | `stancl/tenancy` |
| Solo filtrar filas del usuario actual (`user_id`) | Relación / policy. Sin paquete |
| Un deploy Laravel por cliente | No; unificar en tenancy si el coste de N deploys ya duele |
| Greenfield sin requisito de aislamiento | No añadir la dependencia “por si acaso” |

El scope global `where user_id = auth()->id()` de `eloquent.md` **no** es multi-tenant. No copiarlo como sustituto de este paquete.

## Qué cubre el OSS (no hace falta el boilerplate de pago)

- Contexto central vs tenant: `tenancy()->initialize($tenant)` / `tenancy()->end()`.
- Aislamiento de queries, caché, discos, colas, sesiones, mail y broadcasting según el modo.
- Identificación por dominio, subdominio, path, cookie, header o query (middleware en rutas tenant).
- CLI: `php artisan tenants:run …`, tinker por tenant.
- Modos: **una base** (scope en aplicación), **una base por tenant**, o **PostgreSQL RLS** (una base, aislamiento en el motor).

El SaaS boilerplate, el libro y el contenido de sponsors son de pago. No son requisito. Filament puede vivir en el contexto central (admin de tenants) y/o en el tenant; la guía “Filament integration” de sponsors no se copia: se lee la docs vigente del paquete.

## Cómo elegir el modo (stack suite)

Default de la skill: **PostgreSQL**.

1. **Pocos tenants, datos chicos, un solo equipo opera todo** → una base + `tenant_id` o RLS. Menos ops.
2. **Aislamiento fuerte, backups por cliente, o el cliente lo exige por contrato** → base por tenant.
3. **Muchos tenants y miedo a olvidar un `where`** → RLS o base por tenant. El `where` manual se olvida; el olvido filtra datos de otro cliente.

Declarar el modo en `project-memory` antes de la primera migración tenant. Cambiar de una base a N bases a mitad de producto es una migración de datos, no un flag.

## Reglas al implementar

- Rutas centrales (landing, alta de tenant, billing de la plataforma) **sin** middleware de tenancy. Rutas del producto del cliente **con** él.
- Jobs, schedulers y comandos que toquen datos de un tenant corren **dentro** de ese contexto (`tenants:run` o inicializar en el job). Un job en contexto central que lea `Order::all()` mezcla clientes.
- Tests Pest: un caso en contexto tenant y uno que falle si el contexto no está (no asumir que el global scope “ya filtra”).
- No instalar el paquete si `composer.json` no lo tiene y el pedido no es multi-tenant. Si ya está, respetar la major del lock y la docs de esa versión (no fijar v3 ni v4 en el código generado).
- Verificar compatibilidad con la Laravel del repo (`composer.json`) antes de proponer `composer require stancl/tenancy`.

## Gates

```bash
composer show stancl/tenancy   # existe y coincide con lo documentado en project-memory
php artisan test --filter=Tenant
```

Si no hay tenant de prueba en el test, el feature multi-tenant no está cerrado.
