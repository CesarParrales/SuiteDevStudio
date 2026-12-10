# Drift report — diseño/docs ↔ código

Protocolo opt-in para detectar divergencias entre documentos de diseño (o README de arquitectura) y el código actual. Ideas adaptadas de [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model) (Apache-2.0); no se instala el plugin.

## Cuándo usar

- El usuario pide “drift”, “¿el doc está al día?”, “comparar diseño con código”.
- Tras merge de feature grande con `docs/architecture/` o `docs/designs/` (o equivalente del proyecto).
- Antes de un release si hay ADRs/specs que deberían seguir siendo verdad.

No sustituye tests, code review ni `comprobacion-produccion`.

## Entrada

Un directorio o lista de docs (ej. `docs/architecture/`, `docs/designs/`, un `work-spec` aprobado).

## Pasos

1. Listar los documentos del alcance.
2. Por cada doc: leer intención, cambios propuestos y nombres de archivos/símbolos citados.
3. Localizar el código (rutas explícitas o búsqueda). Si faltan enlaces, pedirlo o anotar “sin ancla”.
4. Comparar y reportar **solo diferencias**:
   - Feature descrita y ausente en código
   - Modelo/campos incompletos
   - Atajos (hardcodes donde el diseño pedía lógica)
   - Patrón/librería distinta a la acordada
   - Código relevante sin mención en el doc (drift inverso)
5. Si coincide: una línea `No drift detected` para ese doc.

## Salida

Archivo sugerido: `docs/YYYY-MM-DD_DRIFT_REPORT.md` (o ruta que indique el usuario).

```markdown
# Drift report · YYYY-MM-DD

## <nombre-del-doc>

- …
- o: No drift detected

## Resumen
- N docs · M con drift · P hallazgos
```

Solo lectura respecto al producto: el informe no edita código ni docs. Quién implementa decide si actualiza el doc o el código.
