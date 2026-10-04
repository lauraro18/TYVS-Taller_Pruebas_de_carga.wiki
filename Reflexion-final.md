# Reflexión final

## ¿Qué métrica fue más sensible y por qué?

El **p99** medido por k6. Pasó de 2,59 ms en baseline a 10,12 ms en estrés mientras el p95 apenas se duplicaba y el throughput seguía exactamente lo que pedía k6. Los primeros síntomas de que algo se está apretando aparecen en la cola: unas pocas peticiones que esperan más que el resto. El promedio y el p50 casi no se movieron.

Del lado del servidor, la métrica que más reaccionó fue el p95 de `http.server.requests`, que es donde se vio con claridad el efecto del pool (−38 % en carga).

## ¿Cuál fue el principal cuello de botella y cómo lo mitigaste?

En el código, la **conexión JDBC nueva en cada operación** (PERF-01). Lo mitigamos con un pool HikariCP de 20 conexiones y lo validamos repitiendo los tres escenarios: el p95 del servidor bajó entre 24 % y 38 %.

En la prueba, el límite no fue el servicio sino el entorno: k6 y el servicio comparten la misma máquina y el servidor nunca pasó de 24 % de CPU. Por eso no llegamos a un punto de saturación.

## ¿Qué cambiarías del diseño para mejorar el rendimiento?

- Registrar en **una sola operación** contra la base en vez de dos (`existsById` y luego `save`): menos viajes y sin la ventana en la que dos peticiones con el mismo id podrían pasar la verificación al mismo tiempo.
- Usar una **base de datos real** desde el principio en las pruebas de carga, porque H2 en memoria hace que problemas como el del pool se vean mucho más pequeños de lo que son.
- Separar el **generador de carga del servicio** y sumar un escenario con **modelo abierto**, para encontrar el punto de quiebre en vez de quedarnos con "aguanta 600 VUs".
