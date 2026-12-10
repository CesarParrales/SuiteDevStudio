# Testing de carga con Grafana k6

Simular tráfico contra un proyecto web y convertir los SLO en un **gate con
exit code**. k6 es un binario único (motor Go, scripts JS/TS) — el script vive
en el repo del proyecto, versionado.

```bash
brew install k6            # macOS
docker run --rm -i grafana/k6 run - <script.js   # sin instalar
```

## Regla de oro — dónde apuntar

- **Target: staging o entorno aislado.** Nunca producción sin acuerdo escrito
  (ventana, avisos, plan de aborto). Nunca hosting compartido de terceros
  (p. ej. planes shared de Hostinger): el tráfico sintético afecta a vecinos y
  puede violar ToS.
- Avisar al equipo antes de un stress/spike aunque sea staging (alertas, autoscaling).
- Si no existe staging, el load test es un `Falta` del gate de release, no una
  excusa para disparar contra prod.

## Cuándo

| Situación | Perfil |
|-----------|--------|
| Cada PR que toca endpoints críticos (CI) | smoke |
| Antes de go-live o campaña con tráfico esperado | load |
| Capacity planning / "¿cuántos usuarios aguanta?" | stress |
| Evento puntual (lanzamiento, Black Friday) | spike |
| Sospecha de fugas de memoria o degradación lenta | soak |

Perfiles (en `stages`): **smoke** 1-5 VUs ~1 min · **load** tráfico esperado
5-15 min · **stress** escalar hasta degradar · **spike** salto brusco y caída ·
**soak** carga media 1-4 h.

## Script plantilla (thresholds = SLO = gate)

```javascript
// k6/load.js — ejecutar: k6 run -e BASE_URL=https://staging.app.com k6/load.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 20 },  // ramp-up
    { duration: '5m', target: 20 },  // meseta: tráfico esperado
    { duration: '30s', target: 0 },  // ramp-down
  ],
  thresholds: {
    http_req_duration: ['p(95)<400'],   // SLO de latencia
    http_req_failed: ['rate<0.01'],     // SLO de errores
    checks: ['rate>0.99'],
  },
};

export default function () {
  const res = http.get(`${__ENV.BASE_URL}/api/products`);
  check(res, {
    'status 200': (r) => r.status === 200,
    'respuesta con datos': (r) => r.json('data.length') > 0,
  });
  sleep(1);
}
```

Si un threshold no se cumple, `k6 run` **sale con exit ≠ 0** → sirve de gate
en CI igual que la suite de tests. Los thresholds no se relajan para conseguir
un pass (ver `comprobacion-produccion/references/gate-integrity.md`, GI-9):
primero medición, después mover el umbral con evidencia.

## CI (gate opcional de release)

```yaml
# job en .github/workflows/ — solo contra staging
load-test:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: grafana/setup-k6-action@v1
    - run: k6 run -e BASE_URL=${{ vars.STAGING_URL }} k6/load.js
```

Smoke en cada PR si el pipeline lo tolera; load completo como gate manual o
programado pre-release, no en cada push.

## Browser module (Web Vitals bajo carga)

`import { browser } from 'k6/browser'` lanza Chromium y expone métricas
`browser_web_vital_lcp`, `_cls`, `_inp` como thresholds — une este gate con los
umbrales de `references/metrics.md`. Consume un orden de magnitud más por VU:
usarlo con pocos usuarios (1-5) para medir experiencia, mientras el modo
protocolo genera la carga de fondo.

## Resultados

- Baseline: guardar el summary (`k6 run --summary-export=k6-baseline.json`) en
  el repo o `docs/`, y el delta en el informe de la tarea (mismo patrón
  medir → optimizar → re-medir del SKILL.md).
- Export continuo: Prometheus/Datadog/InfluxDB vía extensiones xk6 (los outputs
  built-in de InfluxDB y Prometheus remote-write quedan deprecados hacia k6 v3);
  Grafana Cloud k6 tiene free tier (500 VUh/mes) — opt-in, los datos salen de
  la máquina.
- Los thresholds que queden acordados son la fuente de los SLO/alertas de
  `monitoring-observability` en producción: mismo número, dos contextos.

---

Herramienta: [Grafana k6](https://github.com/grafana/k6) (AGPL-3.0 — uso CLI,
no afecta la licencia del proyecto). Verificado con k6 v2.4.0.

`last_updated: 2026-11-12` · `revisar_cada: 90 días`
