# Evaluación Unslop → integración Suite Dev

**Fecha:** 2026-12-10 · **Decisión:** destilar señales y pasadas de pulido; no instalar el plugin

## Origen

[heydamir/unslop](https://github.com/heydamir/unslop) — skill CC BY 4.0 que audita UI “vibecoded”, fija dirección desde el producto y corrige en pasadas (spacing → color → icons → copy → type → layout → details → visuals → motion).

## Por qué no instalarlo tal cual

| Riesgo | Mitigación suite |
|--------|------------------|
| Plugin/CLI + Playwright/ffmpeg/story video | Fuera de alcance; IronBee/browser solo cuando toque verificar runtime |
| Generación de héroes (fal, Replicate, OpenAI images) | No default; `ui-web-modern` ya define dirección tipográfica/color |
| Skill grande always-on que redesigna pantallas buenas | Conservar dirección de `project-memory`; modo “light slop” = solo señales |
| Duplica Impeccable + `ui-audit` | Un solo lugar: `ai-slop.md` + `polish-passes.md` |
| CC BY 4.0 exige crédito | Crédito en evaluation + references |

## Qué se integró

| Artefacto | Ruta |
|-----------|------|
| Señales ampliadas | `skills/ui-audit/references/ai-slop.md` |
| Pasadas de pulido | `skills/ui-audit/references/polish-passes.md` |
| Enlace en skill | `skills/ui-audit/SKILL.md` |
| Vigilancia | `skills/skill-evolution/references/upstream-watch.md` |
| ADR | `docs/harness-decisions.md` (ADR-H020) |

## Crédito

Ideas de señales, “quiet chrome / one bright moment” y orden de pasadas inspiradas en Unslop (Damir Sokolovsky, CC BY 4.0). Implementación y gates propios de Suite Dev Studio.
