# Señales de interfaz genérica

Complementa `visual-consistency.md` y `accessibility.md`. El contraste y el teclado se auditan allí. Aquí se marcan los defaults que un modelo repite aunque el producto ya tenga otra voz.

Fuentes: [Impeccable](https://impeccable.style) (2026-10-09); señales ampliadas inspiradas en [Unslop](https://github.com/heydamir/unslop) (CC BY 4.0, Damir Sokolovsky, 2026-12-10). No se instalan plugins externos. La dirección visual del proyecto, si existe en `.cursor/project-memory.md`, se conserva.

Pasadas de corrección: [polish-passes.md](polish-passes.md).

## Qué marcar

### Jerarquía y chrome

- El título y el botón principal compiten. Uno solo conduce la vista.
- Todos los bloques pesan igual. No hay una acción primaria.
- Hay una tarjeta dentro de otra tarjeta sin una función distinta.
- Cada elemento lleva acento/highlight: nada destaca.
- Glass cards con brillo interior y sombra coloreada.

### Color y superficies

- Gradientes purple→blue / violet→pink en fondos, cards, botones o nav activa.
- Texto en gradiente o shimmer en headings/números/logo.
- Glows (`shadow-[0_0_…rgba(…)]`), orbes, blobs o washes radiales detrás del contenido.
- Bordes neón o de alto contraste coloreados.
- Muchas tintas casi iguales del mismo hue para texto (cinco lavandas) en vez de tres roles.
- Fondo beige genérico o gradiente suave fuera de la paleta acordada.

### Tipo e iconos

- Itálica serif solo como adorno, no como voz de marca.
- Labels en MAYÚSCULAS con tracking amplio (`NAVIGATION`, `PAID THIS MONTH`).
- Demasiados pesos/tamaños; headings al 800–900.
- Emoji como icono de nav, estado o decoración de label (`✨`, `🚀`, `🔥`).
- Iconos en muchos tamaños/colores o fuera de columna.

### Copy y componentes

- Hype: supercharge, seamless, unlock, magic, revolutionize; `!!` y saludos con emoji.
- Badges de relleno: `New ✨`, `PRO`, `Beta 🚀` en todas partes.
- Todo pill: search, botones y cards con el mismo radio “full”.
- Sparklines o mini-barras en cada stat card; cards hermanas idénticas.
- Un punto que pulsa como única señal de estado; pendiente = resuelto visualmente.
- Radio, borde y color de acento cambian de un bloque al siguiente.

### Landing / hero

- Pill “Introducing X” encima del headline.
- Headline que vale para cualquier producto.
- Todo centrado y apilado (texto + botones + imagen debajo) sin ancla.
- Tres o más CTAs; filas de avatares / “Trusted by 10k” sin fuente.
- Visual de héroe: blob 3D, orb, cerebro brillante, circuito o “IA” stock.

### Motion

- `animate-pulse` / `animate-ping` / glows respirando en elementos que no están vivos.
- `transition-all` y `hover:scale` en cards; springs elásticos en UI simple.
- Entradas desde todas las direcciones; parallax / floating en scroll sin propósito.

## Vocabulario de la pasada

Estas palabras nombran el trabajo. No son comandos de un producto externo.

| Palabra | Qué hace esta suite |
|---|---|
| Pulir | Corregir las señales de arriba dentro de la dirección ya elegida (`polish-passes.md`) |
| Destilar | Quitar detalle que no ayuda a la acción de la pantalla |
| Tipografía | Revisar escala y longitud de línea con `ui-web-modern` |
| Auditar | Informe de `audit-report.md`, con estas señales como sección extra |

## Crédito

Impeccable (señales iniciales). Unslop / Damir Sokolovsky — CC BY 4.0 — grupos de señales y criterio “chrome quieto / un momento brillante”. Adaptación Suite Dev Studio.
