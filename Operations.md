# Operación

**[Leer en español ↓](#español)** · **[Read in English ↓](#english)**

---

# Español

## Antes de la primera corrida en producción

1. Verifique manualmente el `recordsize` del dataset.
2. `./zfs-reblock-worker.sh --check` — confirma el entorno sin tocar nada.
3. `./zfs-reblock-worker.sh /ruta --dry-run` — inventario, espacio y estimación.
4. Ejecute el [plan de pruebas](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/docs/TEST-PLAN.md) sobre un árbol de laboratorio.
5. Recién entonces, producción, y empezando por un subdirectorio acotado.

No apunte la primera corrida a un dataset de 12 TB.

## Secuencia recomendada para un dataset grande

```bash
# 1. Qué habría que hacer y cuánto tardaría
./zfs-reblock-worker.sh /mnt/toolbox/media --dry-run

# 2. Primera ventana controlada: el governor solo puede frenar
./zfs-reblock-worker.sh /mnt/toolbox/media --adaptive guarded

# 3. Observada la carga real, si el NAS lo tolera
./zfs-reblock-worker.sh --job ZRW-... --resume --adaptive auto
```

Conviene lanzarlo dentro de `tmux`, para que la sesión sobreviva a la desconexión del shell:

```bash
tmux new -s reblock
./zfs-reblock-worker.sh /mnt/toolbox/media
# Ctrl-b d  para desconectar;  tmux attach -t reblock  para volver
```

## Durante la ejecución

| Tecla | Efecto |
|---|---|
| `P` | pausa después de terminar el archivo actual |
| `C` | menú de parámetros en caliente |
| `S` | vuelca el estado al log |
| `Q` | termina de forma segura tras el archivo actual |

Ninguna de estas teclas interrumpe una copia a mitad de camino. El archivo en curso siempre se completa o se descarta de forma limpia.

## Interpretar la salida

El dashboard responde en todo momento: dónde estoy, qué estoy haciendo, cuánto hice, cuánto falta, a qué velocidad y en qué estado está el servidor.

Prefijos del log:

| Prefijo | Significado |
|---|---|
| `[PROCESS]` | empieza a trabajar sobre un archivo |
| `[VERIFY]` | verificación de integridad superada |
| `[OK]` | commit hecho y verificado; muestra el cambio de inode |
| `[SKIP]` | no corresponde procesarlo (hardlink) |
| `[STALE]` | el archivo cambió; el original **no** se reemplazó |
| `[FAILED]` | falló; el original quedó intacto |
| `[RECOVERY]` | algo no coincidía con el estado guardado y se reevaluó |
| `[PAUSE]` | el lote se detuvo de forma segura |
| `[AUTO]` | decisión del governor, con su motivo |
| `[OPERATOR]` | cambio manual de parámetros |
| `[ZFS]` | inspección advisory de `zdb` |

Un `[OK]` siempre muestra `inode N -> M`: esa es la evidencia de que hubo un commit por rename y no una escritura en el lugar.

## Archivos de un job

| Archivo | Para qué sirve |
|---|---|
| `events.log` | lectura humana, incluida la salida de rsync |
| `journal.tsv` | análisis: `timestamp, estado, inode, size, resultado, path` |
| `summary.tsv` / `summary.json` | resumen machine-readable del job |
| `state/*.state` | un archivo por candidato; es lo que permite reanudar |
| `inventory.tsv` | el snapshot congelado |
| `quarantine/` | temporales rescatados que requieren decisión humana |

Hay un log por job, no uno global: no hace falta rotación. Para seguir varios jobs a lo largo del tiempo, `summary.json` es el punto de entrada natural.

## Monitoreo sin TTY

Si la salida no es un terminal, el dashboard ANSI se desactiva solo y el log queda en texto plano. Eso hace que `cron`, `tee` y los redirects funcionen sin sorpresas. Con argumentos suficientes el worker nunca abre un prompt.

## TrueNAS

Ejecute desde el Shell de TrueNAS como root. Mantenga el worker y su directorio `jobs/` en una ubicación persistente del pool, **no** en `/tmp`: ahí está el estado que permite reanudar después de un reinicio.

Tras una actualización mayor de TrueNAS, repita el preflight y el plan de pruebas: pueden cambiar versiones de `rsync`, de OpenZFS o el formato de salida de `zdb`.

## Qué no hacer

- No ejecutar sobre un árbol que otro proceso esté moviendo o reescribiendo sin coordinación. El `flock` protege contra dos workers, no contra aplicaciones externas.
- No borrar `jobs/` mientras haya un trabajo pendiente: es el checkpoint.
- No vaciar `quarantine/` sin mirar qué hay dentro.
- No usar `ZRW_TEST_MODE`. Existe solo para `tests/`.

---

# English

## Before the first production run

1. Manually verify the dataset's `recordsize`.
2. `./zfs-reblock-worker.sh --check` — confirms the environment without touching anything.
3. `./zfs-reblock-worker.sh /path --dry-run` — inventory, space, and estimate.
4. Run the [test plan](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/docs/TEST-PLAN.md) against a lab tree.
5. Only then, production, and starting with a bounded subdirectory.

Don't point the first run at a 12 TB dataset.

## Recommended sequence for a large dataset

```bash
# 1. Qué habría que hacer y cuánto tardaría
./zfs-reblock-worker.sh /mnt/toolbox/media --dry-run

# 2. Primera ventana controlada: el governor solo puede frenar
./zfs-reblock-worker.sh /mnt/toolbox/media --adaptive guarded

# 3. Observada la carga real, si el NAS lo tolera
./zfs-reblock-worker.sh --job ZRW-... --resume --adaptive auto
```

It's worth launching it inside `tmux`, so the session survives a shell disconnect:

```bash
tmux new -s reblock
./zfs-reblock-worker.sh /mnt/toolbox/media
# Ctrl-b d  para desconectar;  tmux attach -t reblock  para volver
```

## During execution

| Key | Effect |
|---|---|
| `P` | pauses after the current file finishes |
| `C` | live parameter menu |
| `S` | dumps the state to the log |
| `Q` | ends safely after the current file |

None of these keys interrupt a copy mid-way. The file in progress always either completes or is cleanly discarded.

## Reading the output

The dashboard answers at all times: where am I, what am I doing, how much have I done, how much is left, at what speed, and what state the server is in.

Log prefixes:

| Prefix | Meaning |
|---|---|
| `[PROCESS]` | starts working on a file |
| `[VERIFY]` | integrity verification passed |
| `[OK]` | commit done and verified; shows the inode change |
| `[SKIP]` | not applicable to process (hardlink) |
| `[STALE]` | the file changed; the original **was not** replaced |
| `[FAILED]` | it failed; the original was left intact |
| `[RECOVERY]` | something didn't match the saved state and was re-evaluated |
| `[PAUSE]` | the batch stopped safely |
| `[AUTO]` | governor decision, with its reason |
| `[OPERATOR]` | manual parameter change |
| `[ZFS]` | advisory `zdb` inspection |

An `[OK]` always shows `inode N -> M`: that's the evidence there was a commit via rename, not an in-place write.

## A job's files

| File | What it's for |
|---|---|
| `events.log` | human-readable, including rsync's output |
| `journal.tsv` | analysis: `timestamp, state, inode, size, result, path` |
| `summary.tsv` / `summary.json` | machine-readable summary of the job |
| `state/*.state` | one file per candidate; this is what allows resuming |
| `inventory.tsv` | the frozen snapshot |
| `quarantine/` | rescued temp files that require a human decision |

There's one log per job, not a global one: no rotation is needed. To follow several jobs over time, `summary.json` is the natural entry point.

## Monitoring without a TTY

If the output isn't a terminal, the ANSI dashboard disables itself and the log stays in plain text. That makes `cron`, `tee`, and redirects work without surprises. With enough arguments, the worker never opens a prompt.

## TrueNAS

Run it from the TrueNAS Shell as root. Keep the worker and its `jobs/` directory in a persistent location on the pool, **not** in `/tmp`: that's where the state that allows resuming after a reboot lives.

After a major TrueNAS update, repeat the preflight and the test plan: `rsync` versions, OpenZFS versions, or `zdb`'s output format can change.

## What not to do

- Don't run it against a tree another process is moving or rewriting without coordination. The `flock` protects against two workers, not against external applications.
- Don't delete `jobs/` while there's pending work: it's the checkpoint.
- Don't empty `quarantine/` without looking at what's inside.
- Don't use `ZRW_TEST_MODE`. It exists only for `tests/`.
