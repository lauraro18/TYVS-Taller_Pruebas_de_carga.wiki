# Resultados

Corrida [37227231392](https://github.com/lauraro18/TYVS-Taller_Pruebas_de_carga/actions/runs/37227231392) de GitHub Actions. Los archivos completos están en `perf/results/` y la tabla generada en [`comparacion.md`](https://github.com/lauraro18/TYVS-Taller_Pruebas_de_carga/blob/master/perf/results/comparacion.md).

## Resumen por corrida

| Variante | Escenario | Peticiones | req/s | p95 k6 | p99 k6 | p95 servidor | Error HTTP | Negocio incorrecto | SLO |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| Sin pool | Baseline | 58.849 | 196,1 | 1,89 ms | 2,59 ms | 0,43 ms | 0 % | 0 % | Cumple |
| Sin pool | Carga | 1.417.247 | 1.687,1 | 2,31 ms | 3,75 ms | 0,24 ms | 0 % | 0 % | Cumple |
| Sin pool | Estrés | 2.581.317 | 4.301,6 | 4,10 ms | 10,12 ms | 0,17 ms | 0 % | 0 % | Cumple |
| Con pool | Baseline | 59.040 | 196,8 | 1,64 ms | 2,29 ms | 0,31 ms | 0 % | 0 % | Cumple |
| Con pool | Carga | 1.419.388 | 1.689,7 | 1,93 ms | 3,06 ms | 0,15 ms | 0 % | 0 % | Cumple |
| Con pool | Estrés | 2.583.177 | 4.305,2 | 3,77 ms | 10,05 ms | 0,13 ms | 0 % | 0 % | Cumple |

![p95 cliente vs servidor](https://raw.githubusercontent.com/lauraro18/TYVS-Taller_Pruebas_de_carga/master/perf/results/graficas/p95-cliente-vs-servidor.png)

## Qué muestran los números

**Los seis escenarios cumplen todos los SLO, y con mucho margen.** El peor p95 fue 4,10 ms contra un límite de 300 ms, y no hubo ni un error HTTP ni una respuesta de negocio incorrecta en más de 8 millones de peticiones.

**El throughput lo pone el modelo, no el servicio.** Cada VU hace una petición y espera 100 ms, así que cada uno genera unas 10 req/s. Con 20 VUs salen las ~196 req/s de baseline. En carga y estrés el promedio es más bajo de lo que daría el pico (1.687 y 4.302 req/s) porque la rampa de subida y de bajada también cuenta. Por eso el throughput casi no cambia entre sin pool y con pool: los dos atienden todo lo que k6 les manda.

**El pool mejora la latencia en los tres escenarios.** En el servidor el p95 bajó entre 24 % y 38 %; en k6, entre 8 % y 17 %. El detalle está en [[Observabilidad del servidor|Observabilidad]].

**La latencia sube con la carga, pero poco.** Contra baseline, el p95 de k6 sube 22 % en carga y 117 % en estrés (sin pool). En términos absolutos es pasar de 1,89 a 4,10 ms.

**La cola es lo que más se mueve.** El p99 pasa de 2,59 ms en baseline a 10,12 ms en estrés, y el máximo llega a 69,6 ms. Está registrado como [PERF-02](https://github.com/lauraro18/TYVS-Taller_Pruebas_de_carga/blob/master/defectos.md).

## Comparación contra baseline

| Variante | Escenario | p95 k6 | vs. baseline | req/s | vs. baseline |
|---|---|---:|---|---:|---|
| Sin pool | Carga | 2,31 ms | +22,2 % | 1.687,1 | +760 % |
| Sin pool | Estrés | 4,10 ms | +116,9 % | 4.301,6 | +2.094 % |
| Con pool | Carga | 1,93 ms | +17,7 % | 1.689,7 | +759 % |
| Con pool | Estrés | 3,77 ms | +129,9 % | 4.305,2 | +2.088 % |

## Matriz de pruebas de rendimiento (servicio con pool)

| Escenario | Modelo | Duración | SLO | Resultado | Artefactos |
|---|---|---|---|---|---|
| Baseline | Cerrado, 20 VUs | 5 min | p95 < 300 ms, p99 < 800 ms, error < 1 % | Cumple | `perf/results/con-pool/summary-voters-baseline.json` |
| Carga | Cerrado, 0 → 200 VUs | 14 min | p95 < 300 ms, p99 < 800 ms, error < 1 % | Cumple | `perf/results/con-pool/summary-voters-load.json` |
| Estrés | Cerrado, 200 → 600 VUs | 10 min | p95 < 300 ms, p99 < 800 ms, error < 1 % | Cumple | `perf/results/con-pool/summary-voters-stress.json` |
