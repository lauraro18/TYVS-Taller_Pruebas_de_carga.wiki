# Mejoras propuestas

## Ya aplicada

- **Pool de conexiones HikariCP** (PERF-01). Configurable con `registry.pool.max-size`, con métricas en Actuator.

## Sobre el servicio

| Mejora | Por qué | Cómo la mediríamos |
|---|---|---|
| Probar contra PostgreSQL o MySQL en un contenedor | Con H2 en memoria el costo de conexión es mínimo; con una base real el efecto del pool debería ser mayor | Repetir `todos` con un servicio de base de datos en el workflow |
| Hacer `existsById` + `save` en una sola operación (por ejemplo `INSERT` y capturar la llave duplicada) | Hoy son dos viajes a la base por registro válido. Además, si llegaran dos peticiones con el mismo id al mismo tiempo, las dos podrían pasar la verificación y la segunda fallaría con un error en vez de responder `DUPLICATED` | Un escenario con ids repetidos a propósito y comparar errores y p95 |
| Ajustar el tamaño del pool | Nunca se usó más de 1 conexión de 20 | Repetir con 5 y con 50 y ver si cambia el p95 |

## Sobre las pruebas

| Mejora | Por qué |
|---|---|
| Correr k6 en una máquina distinta a la del servicio | Para separar el tiempo del servidor del tiempo de k6 y confirmar la causa de PERF-02 |
| Estrés más allá de 600 VUs o con el modelo abierto (`arrival`) a tasas crecientes | No encontramos el punto de saturación; con el modelo abierto se vería cuándo empieza a crecer la cola |
| Ejecutar el soak (2 h) on-demand | Es la única forma de ver si los hilos que crecen en estrés se estabilizan o siguen subiendo con el tiempo |
| Medir la CPU de k6 durante la prueba | Para saber si el generador de carga es el que limita |
