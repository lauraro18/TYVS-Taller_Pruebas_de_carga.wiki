# Plan de pruebas

## Alcance

`POST /register`. Es el único endpoint del servicio y el que hace trabajo real: valida reglas de negocio y, si la persona es válida, hace dos operaciones en la base (`existsById` y `save`).

## SLA / SLO

| Métrica | Objetivo | Threshold en k6 |
|---|---|---|
| p95 de latencia | < 300 ms | `http_req_duration{status:200}: p(95)<300` |
| p99 de latencia | < 800 ms | `http_req_duration{status:200}: p(99)<800` |
| Error HTTP | < 1 % | `http_req_failed: rate<0.01` |
| Resultado de negocio incorrecto | < 1 % | `register_failed: rate<0.01` |
| Throughput | ≥ 100 req/s | Se revisa en el análisis |

El último SLO es el que más nos interesa. El servicio responde `200` aunque rechace el registro, así que una prueba que solo mire el código HTTP podría dar 0 % de error con todos los registros rechazados.

## Escenarios

| Escenario | Modelo | Forma | Duración | SLO que se evalúa |
|---|---|---|---|---|
| Baseline | Cerrado | 20 VUs constantes | 5 min | Todos |
| Carga | Cerrado | 0 → 200 VUs, sostener 10 min, bajar | 14 min | Todos |
| Estrés | Cerrado | 200 → 600 VUs, sostener 3 min, bajar | 10 min | Todos |

## Datos de prueba

`perf/data/voters.csv`, 512 filas con la columna `expected`. Cubre las seis clases de equivalencia del dominio, incluidos los bordes de edad 0, 120 (`VALID`) y 121 (`INVALID_AGE`). No tiene datos reales de personas.

El id de cada petición se genera en el script por VU e iteración, para que dos peticiones nunca choquen con la regla de duplicados.

## Ambiente

| Elemento | Valor |
|---|---|
| Máquina | Runner de GitHub Actions `ubuntu-latest` (máquina virtual de 4 vCPU) |
| Java | Temurin 17.0.20 |
| k6 | 2.3.0 |
| Servicio | Spring Boot 2.7.18, Tomcat embebido (200 hilos por defecto), H2 en memoria, heap de 1 GB |
| Variantes | Sin pool (`registry.pool.max-size=0`) y con HikariCP (20 conexiones) |

Todas las corridas se hicieron en GitHub Actions, en una sola ejecución del workflow (corrida 37227231392), para que el antes y el después se midan en la misma máquina. El servicio y k6 corrieron juntos en el runner, así que compiten por CPU: los números sirven para comparar entre corridas, no como capacidad absoluta del servicio.

## Riesgos y cómo los manejamos

| Riesgo | Qué haría | Cómo lo evitamos |
|---|---|---|
| Ids repetidos entre corridas | Todo lo `VALID` volvería `DUPLICATED` | Se reinicia el servicio antes de cada corrida |
| JIT sin calentar | Los primeros segundos inflan el p95 | Calentamiento de 20 s antes de medir |
| k6 y servicio en la misma máquina | Parte del tiempo medido es espera de CPU | Se usa la misma máquina para todas las corridas y se reporta la CPU |
| H2 en memoria | Conexiones mucho más baratas que una base real | Se aclara en las conclusiones: con una base real el efecto del pool sería mayor |
