# Bitácora del experimento

Cada corrida real queda registrada aquí: qué esperábamos, qué pasó, qué observamos y qué cambiamos antes de volver a correr. Los archivos de cada corrida están en `docs/runs/<run_id>/` (`results/` no se versiona).

---

## Corrida 1 · `20261228-212623_3101e10`

**Configuración:** `claude-sonnet-5-5`, anthropic 2.25.0, `max_steps=8`, `max_tokens=700` por llamada, 5 secuencias, autenticación con `ant auth login` (sin clave de API).

**Esperábamos:** que `seq_002`, la única secuencia con `truth = repeat_array`, sobreviviera a la crítica.

**Pasó:** las 5 secuencias terminaron en `DESCARTADO`, `seq_002` incluida. Costo aproximado: 0,12 USD (17.816 tokens de entrada, 9.352 de salida).

**Observaciones** (datos de `events.jsonl`):

1. De 15 llamadas al modelo, 8 terminaron con exactamente 700 tokens de salida, que es el valor de `max_tokens`. Entre ellas están las 5 llamadas del Explorer, una por secuencia.
2. En 3 de las 5 secuencias (`seq_001`, `seq_003`, `seq_004`) el texto del Explorer llegó vacío. En `seq_002` y `seq_005` quedó cortado a media frase.
3. El Critic sí usó sus herramientas: llamó a `check_alphabet` y a `count_motif` en las 5 secuencias. En `seq_002` contó `GATTACA` 5 veces, en las posiciones 5, 15, 25, 35 y 46.
4. Después de ese conteo, la última llamada del Critic en `seq_002` terminó con 700 tokens y texto vacío. El veredicto nunca se escribió, y el harness lo registró como `DESCARTADO`.
5. En los 5 casos, `summary.json` dice `critic_stopped: end_turn`. El registro no guarda el `stop_reason` real de la API, así que desde `summary.json` no se distingue un veredicto de un corte.

**Lo que no sabemos:** si el texto vacío del Explorer se debe solo al límite de 700 tokens o si el modelo gastó parte del presupuesto en razonamiento que `events.jsonl` no registra. Tampoco sabemos qué habría decidido el Critic en `seq_002` y `seq_004` con espacio para terminar.

**Conclusión:** el resultado de esta corrida mide el límite de `max_tokens`, no la capacidad del Critic. Las 5 etiquetas `DESCARTADO` no se pueden interpretar como juicios.

**Cambio antes de la corrida 2:** subir `max_tokens` de 700 a 2000 en `bin/agent_loop.py`. Es un solo cambio, para que la diferencia entre corridas tenga una sola causa. Con las respuestas cerca de 700 tokens, 2000 deja un margen de casi tres veces.

**Pendiente para el post 02** (no se toca ahora): tratar `stop_reason == "max_tokens"` como error visible en lugar de como un final normal, y guardar el `stop_reason` real en `events.jsonl`.

---

## Corrida 2

*Pendiente.* Se registra aquí tras correr con `max_tokens=2000`. Comprobaciones que haremos: cuántas llamadas llegan al tope, qué veredicto da el Critic en `seq_002` y en `seq_004`, y cuántos tokens usa cada llamada.
