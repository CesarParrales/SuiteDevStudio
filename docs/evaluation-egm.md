# Evaluación Elephant-Goldfish Model → integración Suite Dev

**Fecha:** 2026-12-10 · **Decisión:** adoptar pasada “goldfish” + drift doc↔código; no instalar el plugin

## Origen

[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) (Apache-2.0) — Elephant redacta con contexto; Goldfish revisa el documento **sin** la conversación previa. Flujo brainstorm → draft → review → resolve; también `egm-drift-report`.

## Por qué no instalarlo tal cual

| Riesgo | Mitigación suite |
|--------|------------------|
| Plugin multi-host (Claude/Codex/Antigravity) + orquestación pesada | Suite ya en Cursor; verifier opt-in |
| 5 etapas + muchos agentes/personas | Destilar a checklist corta en `work-spec` + `verifier` |
| Duplica Kiro/`work-spec` y Vibe verifier | Extender artefactos existentes; no segunda pipeline |
| Artefactos `concepts_brief.md` / `design_draft.md` fijos | Mantener fases de `work-spec.md`; nombres del proyecto |

## Qué se integró

| Artefacto | Ruta |
|-----------|------|
| Pasada goldfish (ojos frescos) | `skills/harness-template/references/work-spec.md` § Goldfish |
| Drift diseño↔código | `skills/harness-template/references/drift-report.md` |
| Verifier ampliado | `templates/cursor/agents/verifier.md` |
| Vigilancia | `skills/skill-evolution/references/upstream-watch.md` |
| ADR | `docs/harness-decisions.md` (ADR-H021) |

## Crédito

Ideas de revisión sin contexto de chat, comprehension check y drift report inspiradas en EGM (Google, Apache-2.0). Protocolo y gates son de Suite Dev Studio.
