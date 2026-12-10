# Pasadas de pulido (UI)

Protocolo corto para corregir interfaz genérica **después** de auditar. Inspirado en el orden de Unslop (CC BY 4.0); no se instala el plugin.

Usar con `ai-slop.md` y, si hay dirección visual, con `.cursor/project-memory.md`. No redesñar una pantalla ya buena: si el audit marca poco o nada, sugerir ≤3 refinamientos y parar.

## Antes de editar

1. Inventariar señales en `ai-slop.md` (dónde viven).
2. Escribir dirección en cinco líneas (producto, carácter concreto, mundo/material, 1–2 momentos ricos, una firma). Prohibido: “moderno”, “elegante”, “premium”, “minimal” como único carácter.
3. Mostrar audit + dirección al usuario si el cambio es amplio; luego editar.

## Pasadas (en este orden)

| # | Pasada | Regla mínima |
|---|--------|--------------|
| 1 | Spacing | Grid 4px; mismo tipo → mismo tamaño/gap; más espacio entre grupos que dentro |
| 2 | Color | Una rampa neutra tintada; un acento raro; sin gradientes de hue en chrome; sin glows |
| 3 | Icons | Un set lineal; sin emoji como icono; un tamaño/stroke; color del rol de texto |
| 4 | Copy | Qué hace el producto; sin hype; sin `!!`; sin “New ✨” / badges de relleno |
| 5 | Type | Pocas tallas; pesos 400–600; sentence case; jerarquía por tamaño, no por grito |
| 6 | Layout | Un ancla visual; no todo centrado/apilado; una CTA primaria + como mucho una secundaria |
| 7 | Details | Radios coherentes; hairlines quietas; cards solo si aportan interacción |
| 8 | Visuals | Producto real o metáfora concreta; no blobs/orbs/IA stock; un visual dominante |
| 9 | Motion | Sin pulse/ping decorativo; hover = color/superficie; preferir transform/opacity |

## Intensidad

| Modo | Cuándo |
|------|--------|
| **Full** | Muchas señales en color, type, icons y copy |
| **Light** | Pocas señales: solo esas; conservar paleta/tipo existentes |
| **None** | Sin slop: decirlo y ≤3 sugerencias; no editar sin acuerdo |

## Qué no hacer

- Sustituir brand real del proyecto (salvo que el usuario diga que el gradiente “de marca” es slop).
- Generar imágenes de héroe ni story videos (fuera de suite).
- Animar o “mejorar” lo que el audit no marcó.
