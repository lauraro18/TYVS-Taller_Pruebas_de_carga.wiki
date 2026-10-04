# Conclusiones técnicas

## Hallazgos

1. **El servicio cumple los SLO hasta 600 VUs, con y sin pool.** El peor p95 fue 4,10 ms (límite 300 ms), el peor p99 10,12 ms (límite 800 ms), y no hubo errores HTTP ni resultados de negocio incorrectos.
2. **No encontramos el punto de saturación.** Con 600 VUs el servicio usó como máximo 24 % de CPU y 8 hilos de Tomcat ocupados. El escenario de estrés del taller no alcanza para romperlo en esta máquina.
3. **El pool de conexiones mejora la latencia aunque no cambie el throughput.** El p95 del servidor bajó 24–38 % y el de k6 8–17 %. El throughput es el mismo porque en el modelo cerrado lo fija k6.
4. **Casi todo el tiempo que ve k6 está fuera del servidor.** En carga, el servidor tarda 0,15–0,24 ms y k6 ve 1,9–2,3 ms. Mirar solo k6 habría llevado a buscar el problema en el lugar equivocado.
5. **La cola de latencia es la métrica que más se degrada.** El p99 se multiplica por cuatro entre baseline y estrés, y el pool no la mejora (PERF-02).

## Trade-offs

| Decisión | A favor | En contra |
|---|---|---|
| Medir en GitHub Actions | Mismo entorno para todas las corridas, repetible por cualquiera | k6 y servicio comparten 4 vCPU; no es un entorno de producción |
| Modelo cerrado con pausa de 100 ms | Es lo que pide el taller y es fácil de razonar | Si el servicio se pone lento, llegan menos peticiones; no muestra cómo se acumula una cola real |
| Pool de 20 conexiones | Elimina el costo de abrir conexiones | En estas pruebas nunca se usó más de 1; un pool más grande no aportaría nada aquí |
| H2 en memoria | No hay que montar una base de datos | Abrir conexiones es mucho más barato que en una base real, así que subestima el efecto del pool |
| Reiniciar el servicio en cada corrida | Cada escenario empieza con la base vacía y sin `DUPLICATED` | No mide cómo se comporta el servicio después de horas con datos acumulados (eso es el soak) |
