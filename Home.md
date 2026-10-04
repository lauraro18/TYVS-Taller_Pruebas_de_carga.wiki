# Pruebas de carga y rendimiento — Registraduría

**Curso:** Testing y Validación de Software · **Equipo:** [Nombre del equipo] · **Integrantes:** [Integrantes]

## El sistema

La Registraduría es un servicio Spring Boot con un solo endpoint, `POST /register`, que recibe los datos de una persona y decide si puede quedar registrada como votante. Responde `VALID` o el motivo del rechazo (`UNDERAGE`, `DEAD`, `INVALID_AGE`, `DUPLICATED`, `INVALID`). Por debajo guarda los registros en una base H2 en memoria.

## Qué queríamos saber

- Si el servicio cumple los SLO con la carga esperada (200 usuarios concurrentes).
- Dónde se satura cuando la carga sube a 600 usuarios.
- Por qué se degrada, usando las métricas del servidor (Actuator) y no solo lo que ve k6.
- Cuánto mejora al agregar un pool de conexiones.

## Objetivos de rendimiento

| Métrica | Objetivo |
|---|---|
| p95 de latencia | < 300 ms |
| p99 de latencia | < 800 ms |
| Error HTTP | < 1 % |
| Resultado de negocio incorrecto | < 1 % |
| Throughput de referencia | ≥ 100 req/s |

## Páginas

1. [[Tipos de pruebas|Tipos-de-pruebas]]
2. [[Modelos de carga|Modelos-de-carga]]
3. [[Plan de pruebas|Plan-de-pruebas]]
4. [[Ejecución|Ejecucion]]
5. [[Resultados|Resultados]]
6. [[Observabilidad del servidor|Observabilidad]]
7. [[Conclusiones técnicas|Conclusiones-tecnicas]]
8. [[Mejoras propuestas|Mejoras-propuestas]]
9. [[Reflexión final|Reflexion-final]]
