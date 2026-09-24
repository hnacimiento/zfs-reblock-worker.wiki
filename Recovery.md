# Recuperación

**[Leer en español ↓](#español)** · **[Read in English ↓](#english)**

---

# Español

El contrato del worker es que el proceso puede morir en cualquier instrucción —incluido un corte de energía— y la siguiente ejecución debe reconstruir de forma segura qué estaba haciendo.

## Después de un corte o un reinicio

Simplemente reanude:

```bash
./zfs-reblock-worker.sh --job ZRW-... --resume
```

o ejecute el worker sin argumentos: el wizard detecta el trabajo anterior, su progreso y sus temporales huérfanos, y ofrece continuar.

Al arrancar un job, el worker:

1. busca temporales `.zrw-*.tmp` en el árbol;
2. los suyos los mueve a `quarantine/`; los de otro job los reporta y **no los toca**;
3. pasa los estados `PROCESSING` y `VERIFYING` a `PENDING`;
4. reanuda usando el inventario snapshot, sin volver a escanear.

Un temporal huérfano **nunca** se promueve a original ni se borra a ciegas.

## Por qué la cuarentena

Existe un escenario poco frecuente pero importante: `rsync` terminó, el `mv` todavía no se ejecutó, y en ese instante se cortó la luz. El `.tmp` podría contener una copia completa y válida.

Borrarlo sería destruir trabajo. Promoverlo automáticamente sería reemplazar un original con algo que nadie verificó. Por eso va a `quarantine/`, donde una persona puede decidir.

Para inspeccionar uno:

```bash
ls -la jobs/ZRW-*/quarantine/
sha256sum jobs/ZRW-*/quarantine/.zrw-XXXX.tmp
```

Si su hash coincide con el del original, el temporal era una copia buena y puede borrarse: el archivo original está intacto y el worker lo reprocesará normalmente.

## Estados terminales y cómo salir de ellos

### FAILED

El archivo falló tras agotar los reintentos. **El original quedó intacto**: un error nunca convierte el temporal en el archivo original.

Un resume normal conserva el estado `FAILED` para que no se pierda de vista. Para reprocesarlos:

```bash
./zfs-reblock-worker.sh --job ZRW-... --retry-failed
```

Antes de reintentar, mire el motivo en `journal.tsv`. Si dice `SHA-256 no coincide`, no es un problema de reintentos: es un problema del almacenamiento o del archivo, y conviene investigarlo.

### STALE

El tamaño, el inode o el mtime del origen no coinciden con lo registrado: el archivo cambió, ya sea entre el inventario y su turno, o durante la propia operación. El original **no** se reemplazó.

Esto es lo esperable si algo estaba escribiendo ese archivo. Una vez que se estabilizó:

```bash
./zfs-reblock-worker.sh --job ZRW-... --retry-stale
```

### MISSING

Estaba en el inventario y ya no existe. Si vuelve a aparecer, el siguiente resume lo detecta y lo reevalúa.

### RECOVERED

El estado guardado decía `DONE` o `SKIPPED`, pero el archivo ya no coincide con lo registrado. El estado se descarta y el archivo se reevalúa desde cero: el checkpoint acelera, el filesystem manda.

## Pausa por falta de espacio

Si no hay espacio para el archivo más su margen, el worker **no** marca nada como `FAILED`: detiene el lote dejando el archivo en `PENDING`.

Un problema del pool no debe convertirse en cientos de fallos falsos. Libere espacio y reanude:

```bash
./zfs-reblock-worker.sh --job ZRW-... --resume
```

## Pausa protectiva del governor

Ante presión crítica sostenida del servidor, el worker se pausa después del archivo actual y espera. Cuando el estado vuelve a `HEALTHY` de forma consistente, reanuda solo.

Una pausa **manual** (`P`) no se reanuda sola: fue una decisión del operador.

## Dos workers sobre el mismo job

El segundo avisa y sale. Nunca se mata automáticamente al proceso anterior:

```bash
tmux ls          # buscar la sesión que lo está ejecutando
```

Si está seguro de que el proceso anterior ya no existe (por ejemplo, tras un reinicio), el lock se libera solo: `flock` no sobrevive al reinicio.

## Verificar manualmente un archivo

```bash
./zfs-reblock-worker.sh --explain /mnt/pool/dataset/archivo.mkv
```

Explica si el archivo entraría al inventario, qué garantías se le aplicarían y qué dice la inspección advisory de ZFS, sin modificar nada.

---

# English

The worker's contract is that the process can die at any instruction — including a power outage — and the next run must safely reconstruct what it was doing.

## After an outage or a reboot

Simply resume:

```bash
./zfs-reblock-worker.sh --job ZRW-... --resume
```

or run the worker with no arguments: the wizard detects the previous job, its progress, and its orphaned temp files, and offers to continue.

When a job starts, the worker:

1. looks for `.zrw-*.tmp` temp files across the tree;
2. moves its own to `quarantine/`; temp files belonging to another job are reported and **left untouched**;
3. moves `PROCESSING` and `VERIFYING` states back to `PENDING`;
4. resumes using the snapshot inventory, without rescanning.

An orphaned temp file is **never** promoted to original nor blindly deleted.

## Why quarantine

There's an infrequent but important scenario: `rsync` finished, the `mv` hadn't run yet, and power was cut at that exact instant. The `.tmp` file could contain a complete, valid copy.

Deleting it would destroy work. Automatically promoting it would replace an original with something nobody verified. That's why it goes to `quarantine/`, where a person can decide.

To inspect one:

```bash
ls -la jobs/ZRW-*/quarantine/
sha256sum jobs/ZRW-*/quarantine/.zrw-XXXX.tmp
```

If its hash matches the original's, the temp file was a good copy and can be deleted: the original file is intact and the worker will reprocess it normally.

## Terminal states and how to get out of them

### FAILED

The file failed after exhausting its retries. **The original was left intact**: an error never turns the temp file into the original file.

A normal resume keeps the `FAILED` state so it isn't lost track of. To reprocess them:

```bash
./zfs-reblock-worker.sh --job ZRW-... --retry-failed
```

Before retrying, check the reason in `journal.tsv`. If it says `SHA-256 no coincide` (SHA-256 mismatch), it's not a retry problem: it's a storage or file problem, and it's worth investigating.

### STALE

The source's size, inode, or mtime doesn't match what was recorded: the file changed, either between the inventory and its turn, or during the operation itself. The original **was not** replaced.

This is expected if something was writing to that file. Once it's stabilized:

```bash
./zfs-reblock-worker.sh --job ZRW-... --retry-stale
```

### MISSING

It was in the inventory and no longer exists. If it reappears, the next resume detects it and re-evaluates it.

### RECOVERED

The saved state said `DONE` or `SKIPPED`, but the file no longer matches what was recorded. The state is discarded and the file is re-evaluated from scratch: the checkpoint speeds things up, the filesystem has the final say.

## Pause due to insufficient space

If there isn't enough space for the file plus its margin, the worker does **not** mark anything as `FAILED`: it stops the batch, leaving the file in `PENDING`.

A pool problem shouldn't turn into hundreds of false failures. Free up space and resume:

```bash
./zfs-reblock-worker.sh --job ZRW-... --resume
```

## Governor protective pause

Under sustained critical pressure on the server, the worker pauses after the current file and waits. Once the state consistently returns to `HEALTHY`, it resumes on its own.

A **manual** pause (`P`) does not resume on its own: it was the operator's decision.

## Two workers on the same job

The second one reports and exits. The previous process is never killed automatically:

```bash
tmux ls          # buscar la sesión que lo está ejecutando
```

If you're sure the previous process no longer exists (for example, after a reboot), the lock releases itself: `flock` doesn't survive a reboot.

## Manually checking a file

```bash
./zfs-reblock-worker.sh --explain /mnt/pool/dataset/archivo.mkv
```

Explains whether the file would enter the inventory, what guarantees would apply to it, and what the advisory ZFS inspection says, without modifying anything.
