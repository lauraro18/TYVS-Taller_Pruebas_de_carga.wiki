# Tipos de pruebas

| Tipo | Qué busca | Carga | Duración | ¿La ejecutamos? |
|---|---|---|---|---|
| Smoke | Que el entorno responda antes de lanzar algo largo | 50 VUs | 20 s | Sí, como calentamiento antes de cada corrida |
| Baseline | Una referencia estable contra la cual comparar | 20 VUs constantes | 5 min | Sí |
| Carga (load) | El comportamiento con la demanda esperada | 0 → 200 VUs, sostener 10 min | 14 min | Sí |
| Estrés (stress) | El punto en que el servicio deja de cumplir | 200 → 600 VUs, sostener 3 min | 10 min | Sí |
| Pico (spike) | La recuperación después de un salto brusco | 50 → 300 → 50 VUs | 4 min | Disponible on-demand en CI |
| Resistencia (soak) | Fugas de memoria o degradación con el tiempo | 100 VUs constantes | 2 h | Disponible on-demand en CI |

Cada escenario se corrió dos veces: con el servicio como venía (sin pool de conexiones) y con HikariCP. Todo lo demás se dejó igual, para que la diferencia se deba solo al pool.

## Por qué esos tres

- **Baseline** porque sin una referencia no se puede decir si algo mejoró o empeoró.
- **Carga** porque es la que responde la pregunta del negocio: ¿aguanta el día normal?
- **Estrés** porque muestra cómo falla. No es lo mismo un servicio que se vuelve lento que uno que empieza a devolver errores.
