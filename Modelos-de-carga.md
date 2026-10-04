# Modelos de carga

## VUs vs. RPS

- **VUs (usuarios virtuales):** cuántos clientes hay enviando peticiones al mismo tiempo. Cada uno envía una, espera la respuesta, hace una pausa de 100 ms y repite.
- **RPS (peticiones por segundo):** cuántas peticiones llegan por segundo, sin importar cuánto tarde cada una.

## Cerrado vs. abierto

| | Modelo cerrado | Modelo abierto |
|---|---|---|
| Qué se fija | Número de VUs | Tasa de llegada (req/s) |
| Ejecutor de k6 | `constant-vus`, `ramping-vus` | `constant-arrival-rate` |
| Si el servicio se pone lento | Llegan **menos** peticiones, porque cada VU espera su respuesta | Las peticiones se siguen enviando y se acumulan en cola |
| Escenarios del taller | baseline, load, stress, spike, soak | arrival |

Nuestros tres escenarios usan el modelo cerrado. Eso tiene una consecuencia que hay que tener en cuenta al leer los resultados: cuando el servicio se degrada, el propio k6 baja el ritmo, así que el throughput deja de crecer aunque haya más VUs. En un sistema real, donde los usuarios no esperan a que el anterior termine, la degradación sería peor que la que medimos.

## Cómo elegimos la carga

- 20 VUs para baseline: una carga baja que el servicio atiende sin esfuerzo.
- 200 VUs para carga: la demanda esperada que propone el taller.
- 600 VUs para estrés: tres veces la carga esperada.
- La pausa de 100 ms entre iteraciones simula el tiempo entre una acción y la siguiente de un usuario.
