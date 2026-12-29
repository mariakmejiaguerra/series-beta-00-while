# Series Beta · idea 000 . mini harness 

Minimo ejemplo.

| Pieza | Archivo | Qué es |
|---|---|---|
| El while | `bin/agent_loop.py` | llama al modelo, ejecuta herramientas, repite |
| Roles | `assets/explorer.txt`, `assets/critic.txt` | prompts versionados |
| Herramientas | `bin/mini_harness.py` | el Critic calcula (count_motif, check_alphabet) |
| Memoria | `results/<run>/notebook.md` | cuaderno por corrida |
| Datos | `data/toy_sequences.json` | patrón real (seq_002) y patrón por azar (seq_004); `truth` no se muestra a los agentes |
| Vista | `bin/tui_harness.py` | solo pinta eventos |

## Correr
```
conda env create -f bin/environment.yaml && conda activate series-beta
export ANTHROPIC_API_KEY=...   # ver .env.example
python bin/tui_harness.py      # o: python bin/mini_harness.py
```
Cada corrida crea `results/<fecha>_<hash>/` con `meta.json`, `events.jsonl`, `notebook.md`, `summary.json`.

### ¿Sin API key?
- Cómo conseguir una: [`docs/api-key.md`](docs/api-key.md).
- Para probar todo sin API ni costo: `python bin/tests/test_offline.py` (usa un cliente falso; comprueba que las piezas funcionan juntas, no cómo razona el modelo real).

## Pendiente
- Pinear `anthropic` en `bin/environment.yaml` y exportar `bin/environment.lock.yml`.
- Citar
- Confirmar el string del modelo (`HARNESS_MODEL`).
