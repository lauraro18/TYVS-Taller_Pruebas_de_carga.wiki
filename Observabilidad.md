# Observabilidad del servidor

k6 dice cuánto tardó cada petición vista desde afuera. Actuator dice cuánto tardó el servidor en atenderla y cómo estaban sus recursos. `run_escenario.py` recoge las dos cosas en la misma corrida.

## p95 de k6 contra p95 de Actuator

| Variante | Escenario | p95 k6 | p95 servidor | Diferencia |
|---|---|---:|---:|---:|
| Sin pool | Baseline | 1,89 ms | 0,43 ms | 1,46 ms |
| Sin pool | Carga | 2,31 ms | 0,24 ms | 2,07 ms |
| Sin pool | Estrés | 4,10 ms | 0,17 ms | 3,93 ms |
| Con pool | Baseline | 1,64 ms | 0,31 ms | 1,33 ms |
| Con pool | Carga | 1,93 ms | 0,15 ms | 1,78 ms |
| Con pool | Estrés | 3,77 ms | 0,13 ms | 3,64 ms |

El p95 del servidor se calcula con el histograma de `http.server.requests` de toda la corrida.

**Lo que muestra esta tabla:** el servidor atiende cada petición en menos de medio milisegundo y ese tiempo no sube con la carga. Todo lo que crece al pasar de 20 a 600 VUs está fuera del código de negocio: red local, cola y el propio k6. Por eso el p95 de k6 se duplica en estrés mientras el del servidor se mantiene.

## Recursos del servidor en el pico

| Variante | Escenario | Hilos vivos (máx.) | Hilos Tomcat ocupados (máx.) | CPU del proceso (máx.) | Conexiones del pool activas / pendientes |
|---|---|---:|---:|---:|---|
| Sin pool | Baseline | 61 | 2 | 11,5 % | – |
| Sin pool | Carga | 100 | 4 | 9,2 % | – |
| Sin pool | Estrés | 173 | 8 | 23,6 % | – |
| Con pool | Baseline | 63 | 1 | 7,9 % | 0 / 0 |
| Con pool | Carga | 95 | 4 | 8,3 % | 1 / 0 |
| Con pool | Estrés | 171 | 6 | 19,9 % | 1 / 0 |

Muestras cada 5 s de `jvm.threads.live`, `tomcat.threads.busy`, `process.cpu.usage` y `hikaricp.connections.*`.

![Hilos durante estrés](https://raw.githubusercontent.com/lauraro18/TYVS-Taller_Pruebas_de_carga/master/perf/results/graficas/hilos-estres.png)

- **Hilos en el pico de carga:** 100 sin pool y 95 con pool (`jvm.threads.live`, escenario load).
- **Los hilos crecen con los VUs y no bajan durante la rampa de bajada.** En estrés llegan a 171–173.
- **Tomcat nunca estuvo cerca de su límite:** en las muestras hubo como máximo 8 de 200 hilos ocupados, y la CPU del servicio no pasó de 24 %. No se vio cola dentro del servidor.
- **El pool de 20 conexiones está sobrado:** en las muestras nunca hubo más de 1 conexión activa ni peticiones esperando conexión.

## Diagnóstico

El defecto del pool (PERF-01) sí se ve desde el servidor: sin pool, el p95 de Actuator es 24–38 % más alto en los tres escenarios, porque cada registro válido abre y cierra dos conexiones. Desde k6 la mejora se ve más pequeña (8–17 %) porque ese tiempo queda mezclado con lo que pasa fuera del servidor.

Sin Actuator habríamos visto solo que el p95 de k6 sube en estrés y la tentación sería culpar al código. Con Actuator se ve que el servidor no se está saturando y que la degradación viene de afuera.

## Por qué este defecto no aparece en los otros talleres

Las pruebas unitarias (con mock o con H2) y las de integración hacen pocas peticiones y de a una, y una conexión nueva por operación funciona perfectamente con un usuario. El costo solo existe cuando se multiplica por miles de peticiones por segundo, y para medirlo hay que mirar el tiempo del servidor, no si la respuesta fue correcta.
