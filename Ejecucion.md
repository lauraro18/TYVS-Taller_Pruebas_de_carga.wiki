# Ejecución

## Requisitos

JDK 17+, Maven, k6 y Python 3. Todos los comandos van desde la raíz del repositorio.

## Paso a paso

```bash
# Construir el servicio
cd registraduria && mvn -DskipTests clean package && cd ..

# Un escenario
python perf/run_escenario.py sin-pool baseline
python perf/run_escenario.py con-pool stress

# Toda la batería (baseline, load y stress, sin y con pool)
python perf/run_escenario.py todos

# Tabla comparativa
python perf/comparar.py
```

## Qué hace `run_escenario.py` en cada corrida

1. Arranca el servicio recién construido, así la base H2 empieza vacía y no aparecen `DUPLICATED` de corridas anteriores.
2. Lo calienta 20 s con 50 VUs en un rango de ids aparte.
3. Corre `register_voter_k6.js` con el escenario pedido.
4. Cada 5 s consulta Actuator: hilos de la JVM, hilos ocupados de Tomcat, CPU, conexiones del pool y p95 del servidor.
5. Al terminar calcula el p95 del servidor de toda la corrida con el histograma de `/actuator/prometheus` y lo guarda junto al de k6.

La variante `sin-pool` arranca con `--registry.pool.max-size=0`; la `con-pool`, con HikariCP de 20 conexiones.

## Pipeline de CI

El workflow está en `.github/workflows/perf.yml`.

| Evento | Qué corre | Gate |
|---|---|---|
| Pull request a `master` | `baseline` (5 min) y `load_pr` (carga corta, 3 min) | Sí: si un SLO falla, el job falla |
| Manual (*Run workflow*) | El escenario que se elija: `load`, `stress`, `spike`, `soak` o `todos` | Sí |

Decisiones del pipeline:

- **Levanta el servicio en el propio runner** y espera a `/actuator/health` antes de cargar.
- **El gate son los thresholds del script.** k6 termina con código 99 si alguno falla, y `run_escenario.py` devuelve ese mismo código.
- **La carga completa no corre en cada PR.** Dura 14 minutos; en el PR va una versión corta con la misma forma.

El gate se probó con el [PR #1](https://github.com/lauraro18/TYVS-Taller_Pruebas_de_carga/pull/1), que agrega esta documentación: el job `perf-pr` corrió baseline y carga corta antes de fusionarlo.

## Dónde corrimos nuestras mediciones

En GitHub Actions, con *Run workflow* → `todos`. El job compila el servicio, corre los seis escenarios uno tras otro (cada uno con el servicio recién arrancado), arma `comparacion.md` y hace commit de los resultados en `perf/results/`. Corrida: [37227231392](https://github.com/lauraro18/TYVS-Taller_Pruebas_de_carga/actions/runs/37227231392), unos 60 minutos.

## Artefactos

Cada corrida deja en `perf/results/<variante>/` el `summary-voters-<escenario>.json` de k6, el `server-<escenario>.json` con cliente y servidor juntos, y el `timeline-<escenario>.csv`. En CI se publican como artefacto del job.
