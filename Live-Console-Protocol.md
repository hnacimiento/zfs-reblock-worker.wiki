# Protocolo — pruebas de consola interactiva en vivo

**[Leer en español ↓](#español)** · **[Read in English ↓](#english)**

---

# Español

Esta sección cubre la única parte del plan de pruebas ([`docs/TEST-PLAN.md`](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/docs/TEST-PLAN.md)) que no puede automatizarse: todo lo que depende de un operador frente a una terminal real del NAS, presionando teclas mientras el worker corre. Cubre la sección **I** completa y el ciclo `[C]` de la sección **H**.

## Por qué se necesita una terminal real

`poll_keys()` solo actúa cuando `(( TTY ))` es verdadero — requiere una terminal interactiva real (`-t 0 && -t 1`). Una sesión SSH no interactiva no cuenta como tty aunque el proceso remoto la vea abierta, y una automatización que "escriba" teclas por SSH no reproduce de forma confiable el mismo camino de código que un operador tecleando en su propia consola. Por eso este bloque de pruebas no se puede automatizar: requiere un operador con una terminal real abierta contra el NAS (SSH propio, o la shell web de TrueNAS) siguiendo los pasos de abajo.

## Cómo se organiza la sesión

1. El operador abre su propia sesión SSH al NAS (o la shell web), como root.
2. En paralelo, se abren dos sesiones de solo lectura para monitoreo: una que sigue `events.log`/`journal.tsv` del job en vivo, y otra que corre `zrw-deep-observe.sh` (ver más abajo) para observar, a nivel de kernel, qué está haciendo realmente el proceso — no solo lo que el log reporta.
3. El operador sigue los pasos de cada sección, uno por uno; cada acción queda reflejada tanto en el log como en la instrumentación en paralelo.
4. Cada ítem se marca como confirmado, o se señala si algo falló o se vio anómalo, y al final se arma un resumen ítem por ítem, igual que en las rondas anteriores.

No es necesario cubrir todo en una sola sesión: cada sección es independiente y puede repetirse si algo no sale como se esperaba.

## Observabilidad profunda en paralelo

Además de leer `events.log`/`journal.tsv` (lo que el worker *dice* que hace), la sesión de monitoreo observa directamente lo que el kernel *sabe* que está pasando, apoyándose enteramente en `/proc` — sin `strace` (no está instalado en este NAS, y no se instala como parte de este protocolo: sería una modificación al host, no al script). `/proc` de hecho encaja mejor con el espíritu de "todo es un archivo" que un trazador de syscalls: son archivos reales, de solo lectura, sin ningún efecto sobre el proceso que observan.

La herramienta es [`remote/zrw-deep-observe.sh`](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/remote/zrw-deep-observe.sh), ya desplegada en
`/mnt/toolbox/scripts/zrw/zrw-deep-observe.sh` y verificada contra un
worker real corriendo (ronda 10). Subcomandos:

```
zrw-deep-observe.sh tree     <PID>            árbol de procesos: pstree -p, más
                                               estado/nice/prioridad real/RSS/
                                               clase de I/O de cada uno
zrw-deep-observe.sh io       <PID>             /proc/<pid>/io de cada proceso:
                                               rchar/wchar/read_bytes/write_bytes
zrw-deep-observe.sh fds      <PID>             descriptores abiertos, resueltos a
                                               su ruta real, con flags y posición
                                               (confirma EXACTAMENTE qué archivo
                                               tiene abierto cada proceso, y si es
                                               de lectura o escritura)
zrw-deep-observe.sh mem      <PID>             RSS y PSS (memoria realmente
                                               atribuible) de cada proceso
zrw-deep-observe.sh cgroup   <PID>             io.stat/cpu.stat/memory.current del
                                               cgroup v2 de la sesión completa
zrw-deep-observe.sh disk     [DEVICE]          iostat -x del disco real + zpool
                                               iostat -v, una muestra
zrw-deep-observe.sh snapshot <PID>              todo lo anterior junto, con timestamp
zrw-deep-observe.sh watch    <PID> [INTERVAL]   snapshot en loop (default 5s)
```

Ejemplo real, capturado contra el worker de la ronda 10 mientras corría
(`fd`s reales del proceso, no un resumen):

```
fd=0    flags=0100000  pos=258     -> .../jobs/ZRW-.../inventory.tsv
fd=1    flags=0102001  pos=5615    -> .../round10-worker.log
fd=200  flags=0100001  pos=0       -> .../jobs/ZRW-.../job.lock
```

y `zpool iostat -v toolbox 1 1` mostrando el ancho de banda real que el pool
estaba entregando en ese instante, no el que el log dice que pidió.

Durante cada paso de este protocolo, la sesión de monitoreo corre `snapshot`
(o `watch` con intervalo corto) en los momentos que más importan:

- **Justo antes y justo después de cada tecla que el operador presiona**
  (`[P]`, `[Q]`, `[C]` con cada sub-opción): para confirmar que el cambio se
  reflejó de verdad en el proceso del sistema (nice real vía
  `/proc/<pid>/stat`, no solo lo que el menú dice que puso), y no solo en
  una variable interna del script.
- **En el momento de una copia activa**: para ver el hijo `rsync` con sus
  descriptores abiertos — el origen (lectura) y el temporal `.zrw-*.tmp`
  (escritura) — confirmando en vivo, a nivel de archivo abierto, que el
  worker escribe donde dice que escribe.
- **En el instante del commit** (rename atómico + ancla de rollback): un
  `snapshot` justo antes y justo después del `[VERIFY]`/`[OK]` del log, para
  capturar el cambio de fd de "escribiendo el temporal" a "temporal ya no
  existe, el archivo final tiene el nuevo inode" — el equivalente, solo con
  `/proc`, a ver el `rename()` sin necesitar `strace`.
- **Durante la presión real** (paso 2 de la sección H): `zrw-deep-observe.sh
  disk` en loop, para correlacionar el I/O generado con `fio` contra lo que
  el governor ve y contra lo que el pool realmente entrega.

Todo esto queda guardado (redirigido a archivo en el NAS, después traído al
repo) para el resumen final, igual que los logs de las rondas anteriores.

### Sobre sumar trazado con `strace`

No está instalado. Si se instala más adelante (`apt install strace` o el
paquete equivalente de TrueNAS SCALE), puede sumarse una traza acotada
(`-f -e trace=openat,rename,link,unlink,fsync -p <PID>`, unos segundos,
alrededor del commit específicamente) para ver la secuencia exacta de
syscalls del rename atómico. No es necesario para este protocolo — lo que
ya aporta `/proc` alcanza para confirmar todo lo que hace falta — pero
queda como opción si en algún momento se necesita ese nivel adicional.

## Preparación (una sola vez, antes de empezar)

En la terminal del operador, en el NAS:

```bash
# Un directorio de prueba descartable, igual que en todas las rondas anteriores
mkdir -p /mnt/toolbox/media/ZRW-PRUEBAS-TEMPORAL-20260919
cd /mnt/toolbox/media/ZRW-PRUEBAS-TEMPORAL-20260919

# Unos cuantos archivos, ni muy chicos (para que el job no termine antes de
# poder presionar una tecla) ni tan grandes como para hacer esperar de más.
for i in 1 2 3 4 5 6; do
  head -c 2000000000 /dev/urandom > "archivo-$i.bin"   # 2 GiB cada uno, 12 GiB total
done
```

Antes de arrancar, se confirma el estado del NAS (espacio disponible, que
no haya un job previo colgado, y el PID de la shell que se va a usar para
poder apuntar `zrw-deep-observe.sh` ahí) — el mismo chequeo previo de
siempre.

---

## Sección I — controles e interfaz

### I.1 — `[P]` pausa después del archivo actual

```bash
/mnt/toolbox/scripts/zrw/zfs-reblock-worker.sh /mnt/toolbox/media/ZRW-PRUEBAS-TEMPORAL-20260919 --new-job
```

Con el job corriendo (se verá la copia del primer archivo en curso),
presione `p` (minúscula) una sola vez.

**Qué mirar:** el archivo que se está copiando en ese momento **debe
terminar de copiarse y verificarse normal** — no se corta a mitad de la
copia. Recién después de que ese archivo termine, el job se detiene con
`JOB PAUSADO` (código de salida 13). Si se corta la copia a mitad de camino
en vez de esperar a que termine ese archivo, es un fallo real.

**Instrumentación en paralelo:** `zrw-deep-observe.sh fds <PID del rsync>`
justo antes de presionar `p`, y de nuevo cuando el job ya salió —
confirmando que el fd de escritura al temporal se cerró limpio (commit
completo) y no quedó un fd huérfano apuntando a un archivo a medio
escribir.

### I.2 — `[Q]` termina seguro y deja el job reanudable

Reanude el job (`--resume`), y esta vez presione `q` mientras un archivo se
está copiando.

**Qué mirar:** igual que `[P]` — el archivo en curso termina normal,
después sale. Ejecute `--status` después: el job tiene que quedar en un
estado consistente (no `FAILED` por el `[Q]` en sí), listo para `--resume`
de nuevo.

**Instrumentación en paralelo:** mismo chequeo de `fds` que en I.1, más
`zrw-deep-observe.sh tree <PID>` para confirmar que no queda ningún proceso
hijo (rsync, hash) huérfano después de que el worker principal ya terminó.

### I.3 — `[C]` cambia BW, nice, ionice y cooldown en caliente

Reanude el job otra vez. Presione `c`; aparece un menú. Cambie el BW
(opción `1`) a algo notoriamente distinto de lo que estaba (por ejemplo, si
estaba en 35M, poner 15M), y confirme que se aplique al próximo archivo.

**Qué mirar:** en `journal.tsv` debe aparecer una línea `OPERATOR` con
`bw_manual=15M`, y en el dashboard/log el archivo *siguiente* debe copiarse
notoriamente más lento (o más rápido si se subió el BW) que el anterior. El
archivo que ya estaba copiándose en el momento de presionar `[C]` **no**
debe cambiar de velocidad a mitad de camino — el cambio aplica desde el
próximo.

Repita lo mismo con nice (opción `2`) e ionice (opción `3`).

**Instrumentación en paralelo:** en vez de confiar en lo que el menú dice,
`zrw-deep-observe.sh tree <PID>` lee el nice/ionice **real** del proceso
vía `ps`/`ionice -p` directamente del kernel, antes y después de cada
cambio — confirmando que no es solo una variable interna del script la que
cambió, sino el scheduling real del proceso. Y `zrw-deep-observe.sh disk`
antes/después del cambio de BW, para ver la diferencia real en `wkB/s` del
dispositivo.

### I.4 — `recordsize`/`threshold` cambiados desde `[C]` no afectan al job en curso

Con el mismo job corriendo, entre a `[C]`, opción `8` (recordsize) y
cámbielo a un valor distinto del que tiene el dataset.

**Qué mirar:** el menú mismo dice "Applies: NEXT JOB" — confirme que el job
actual sigue evaluando archivos contra el recordsize *original*, no el que
se acaba de escribir. Lo mismo con `threshold` (opción `9`, dice "Applies:
NEXT INVENTORY"): el inventario ya congelado de este job no debe cambiar
aunque se cambie el threshold ahora.

### I.5 — Wizard sin argumentos detecta el job previo

Deje que el job de arriba termine (o páuselo con `[Q]`). Ejecute el worker
**sin ningún argumento**:

```bash
/mnt/toolbox/scripts/zrw/zfs-reblock-worker.sh
```

**Qué mirar:** el wizard tiene que arrancar mostrando que encontró un
trabajo anterior, en qué quedó (cuántos hechos, pendientes, fallidos), y
ofrecer opciones que tengan sentido para ese estado (reanudar, ver detalle,
empezar uno nuevo) — no debe ofrecer crear un job nuevo como si nada
hubiera pasado antes.

### I.6 — Explorador `whiptail` y su fallback

Dentro del wizard (paso anterior), llegue hasta la parte que pide elegir un
directorio. Debería abrir el explorador visual (`whiptail`, ya confirmado
como instalado). Navegue un par de niveles y confirme que selecciona bien
la ruta.

Después, para probar el fallback, mueva `whiptail` momentáneamente fuera
del PATH:

```bash
sudo mv /usr/bin/whiptail /usr/bin/whiptail.bak   # o donde esté
/mnt/toolbox/scripts/zrw/zfs-reblock-worker.sh
# ... navegar el selector de directorios ...
sudo mv /usr/bin/whiptail.bak /usr/bin/whiptail   # restaurarlo apenas termine
```

**Qué mirar:** sin `whiptail`, el wizard debe caer al selector integrado en
Bash puro (mencionado en el `--check` como "siempre disponible") y seguir
siendo usable, no romperse ni fallar.

---

## Sección H — el ciclo completo de autoridad del governor

Este es un solo flujo continuo, con un job corriendo bajo `--adaptive auto`
(el default) durante varios minutos, para dar tiempo a ver los cuatro
pasos.

```bash
/mnt/toolbox/scripts/zrw/zfs-reblock-worker.sh /mnt/toolbox/media/ZRW-PRUEBAS-TEMPORAL-20260919 --new-job
```

1. **`[C]` → `1` → `20M`, confirmar "aplicar al próximo archivo".** El log
   debe mostrar `[OPERATOR] BW manual=20M. Techo absoluto: AUTO solo podra
   REDUCIR.` Dejar el servidor tranquilo (sin generar carga) un par de
   minutos. **Qué mirar:** AUTO **no** debe subir el BW por encima de 20M
   por su cuenta, aunque el servidor esté ocioso — el techo manual manda.

2. **Presión real.** En otra terminal, ejecutar algo que genere carga real
   de I/O, por ejemplo:
   ```bash
   fio --name=stress --filename=/mnt/toolbox/media/.stress-tmp --size=8G \
       --rw=randrw --bs=64k --iodepth=32 --numjobs=4 --runtime=120 --time_based
   ```
   **Qué mirar:** con el techo manual puesto en 20M, AUTO **sí** debe poder
   bajar el BW por debajo de 20M ante esa presión — el techo manual es un
   límite superior, no un piso. Debe verse `[AUTO] THROTTLE` en el log
   bajando desde 20M.

3. **Detener la presión** (`Ctrl+C` al `fio`, o dejar que termine el
   `--runtime`). El servidor vuelve a estar tranquilo.

4. **`[C]` → `a`** (devolver autoridad a AUTO). El log debe mostrar
   `[OPERATOR] Autoridad de BW devuelta explicitamente a AUTO.`
   **Qué mirar:** con la autoridad devuelta y el servidor sano, AUTO debe
   volver a subir el BW gradualmente, como en la ronda 9 (hasta `--bw-max`
   si se le da tiempo).

Todos estos cambios (techo manual, throttle, devolución de autoridad)
quedan confirmados en `journal.tsv` en cada paso.

**Instrumentación en paralelo, en loop durante todo este flujo:**
`zrw-deep-observe.sh watch <PID> 10` — una foto completa (árbol, I/O por
proceso, fds, memoria, cgroup, disco real) cada 10 segundos, para tener la
serie temporal completa de los cuatro pasos y poder correlacionar, minuto a
minuto, la acción del operador, lo que el log reporta, y lo que el kernel
realmente hizo. Esto también sirve para detectar cualquier cosa que el log
no mencione — una fuga de memoria lenta, un fd que no se cierra, I/O que no
coincide con lo que el BW configurado debería permitir.

---

## Al terminar

Una vez cubiertos los pasos deseados en la sesión (no es necesario hacer
todo de una vez), se revisan `events.log`/`journal.tsv` y la instrumentación
de `/proc`, se arma el resumen ítem por ítem igual que en las rondas
anteriores, se actualiza [`docs/TEST-PLAN.md`](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/docs/TEST-PLAN.md),
y se limpia el directorio de prueba, cualquier job residual, y los archivos
de captura de `zrw-deep-observe.sh` (después de incorporar al repositorio
la evidencia relevante) — mismo protocolo de siempre.

---

# English

This section covers the only part of the test plan ([`docs/TEST-PLAN.md`](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/docs/TEST-PLAN.md)) that cannot be automated: everything that depends on an operator sitting in front of a real terminal on the NAS, pressing keys while the worker runs. It covers all of section **I** and the `[C]` cycle from section **H**.

## Why a real terminal is required

`poll_keys()` only acts when `(( TTY ))` is true — it requires a genuine interactive terminal (`-t 0 && -t 1`). A non-interactive SSH session doesn't count as a tty even if the remote process sees it as open, and automation that "types" keys over SSH doesn't reliably reproduce the same code path a real operator typing on their own console goes through. That's why this block of tests can't be automated: it requires an operator with a real terminal open against the NAS (their own SSH session, or the TrueNAS web shell) following the steps below.

## How the session is organized

1. The operator opens their own SSH session to the NAS (or the web shell), as root.
2. In parallel, two read-only monitoring sessions are opened: one that follows the live job's `events.log`/`journal.tsv`, and another that runs `zrw-deep-observe.sh` (see below) to observe, at the kernel level, what the process is actually doing — not just what the log reports.
3. The operator follows the steps in each section, one by one; every action is reflected both in the log and in the parallel instrumentation.
4. Each item is marked as confirmed, or flagged if something failed or looked anomalous, and at the end an item-by-item summary is put together, the same way as in previous rounds.

There's no need to cover everything in one session: each section is independent and can be repeated if something doesn't go as expected.

## Deep observability in parallel

Besides reading `events.log`/`journal.tsv` (what the worker *says* it's doing), the monitoring session watches directly what the kernel *knows* is actually happening, relying entirely on `/proc` — without `strace` (it's not installed on this NAS, and it isn't installed as part of this protocol: that would be a modification to the host, not to the script). `/proc` actually fits the "everything is a file" spirit better than a syscall tracer: these are real, read-only files, with no effect whatsoever on the process being observed.

The tool is [`remote/zrw-deep-observe.sh`](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/remote/zrw-deep-observe.sh), already deployed at
`/mnt/toolbox/scripts/zrw/zrw-deep-observe.sh` and verified against a real
running worker (round 10). Subcommands:

```
zrw-deep-observe.sh tree     <PID>            process tree: pstree -p, plus
                                               each one's real state/nice/
                                               priority/RSS/I/O class
zrw-deep-observe.sh io       <PID>             /proc/<pid>/io per process:
                                               rchar/wchar/read_bytes/write_bytes
zrw-deep-observe.sh fds      <PID>             open descriptors, resolved to
                                               their real path, with flags and
                                               position (confirms EXACTLY which
                                               file each process has open, and
                                               whether for reading or writing)
zrw-deep-observe.sh mem      <PID>             RSS and PSS (actually attributable
                                               memory) per process
zrw-deep-observe.sh cgroup   <PID>             io.stat/cpu.stat/memory.current of
                                               the whole session's cgroup v2
zrw-deep-observe.sh disk     [DEVICE]          iostat -x of the real disk + zpool
                                               iostat -v, one sample
zrw-deep-observe.sh snapshot <PID>              all of the above together, timestamped
zrw-deep-observe.sh watch    <PID> [INTERVAL]   snapshot in a loop (default 5s)
```

Real example, captured against the round 10 worker while it was running
(the process's actual fds, not a summary):

```
fd=0    flags=0100000  pos=258     -> .../jobs/ZRW-.../inventory.tsv
fd=1    flags=0102001  pos=5615    -> .../round10-worker.log
fd=200  flags=0100001  pos=0       -> .../jobs/ZRW-.../job.lock
```

and `zpool iostat -v toolbox 1 1` showing the actual bandwidth the pool was
delivering at that instant, not what the log says was requested.

During each step of this protocol, the monitoring session runs `snapshot`
(or `watch` with a short interval) at the moments that matter most:

- **Right before and right after every key the operator presses** (`[P]`,
  `[Q]`, `[C]` with each sub-option): to confirm the change was actually
  reflected in the system process (the real nice value via
  `/proc/<pid>/stat`, not just what the menu says it set), and not only in
  an internal script variable.
- **During an active copy**: to see the child `rsync` process with its
  open descriptors — the source (read) and the temp `.zrw-*.tmp` file
  (write) — confirming live, at the open-file level, that the worker
  writes where it says it writes.
- **At the instant of the commit** (atomic rename + rollback anchor): a
  `snapshot` right before and right after the log's `[VERIFY]`/`[OK]`, to
  capture the fd transitioning from "writing the temp file" to "the temp
  file no longer exists, the final file has the new inode" — the
  equivalent, using only `/proc`, of seeing the `rename()` without needing
  `strace`.
- **During real pressure** (step 2 of section H): `zrw-deep-observe.sh
  disk` in a loop, to correlate the I/O generated by `fio` against what
  the governor sees and against what the pool actually delivers.

All of this is saved (redirected to a file on the NAS, then brought back
into the repo) for the final summary, the same as the logs from previous
rounds.

### On adding an `strace` layer

It's not installed. If it gets installed later (`apt install strace` or
the equivalent TrueNAS SCALE package), a bounded trace can be added
(`-f -e trace=openat,rename,link,unlink,fsync -p <PID>`, a few seconds,
specifically around the commit) to see the exact syscall sequence of the
atomic rename. It's not needed for this protocol — what `/proc` already
provides is enough to confirm everything that matters — but it remains an
option if that extra level is ever needed.

## Setup (once, before starting)

On the operator's terminal, on the NAS:

```bash
# A disposable test directory, same as in every previous round
mkdir -p /mnt/toolbox/media/ZRW-PRUEBAS-TEMPORAL-20260919
cd /mnt/toolbox/media/ZRW-PRUEBAS-TEMPORAL-20260919

# A handful of files: not so small that the job finishes before a key can
# be pressed, not so large that it becomes a long wait.
for i in 1 2 3 4 5 6; do
  head -c 2000000000 /dev/urandom > "archivo-$i.bin"   # 2 GiB each, 12 GiB total
done
```

Before starting, the NAS state is confirmed (available space, no previous
job left hanging, and the PID of the shell that will be used so
`zrw-deep-observe.sh` can be pointed at it) — the same preflight as before
every round.

---

## Section I — controls and interface

### I.1 — `[P]` pauses after the current file

```bash
/mnt/toolbox/scripts/zrw/zfs-reblock-worker.sh /mnt/toolbox/media/ZRW-PRUEBAS-TEMPORAL-20260919 --new-job
```

With the job running (the first file's copy will be visible in progress),
press `p` (lowercase) once.

**What to look for:** the file being copied at that moment **must finish
copying and verifying normally** — it doesn't get cut off mid-copy. Only
after that file finishes does the job stop with `JOB PAUSADO` (exit code
13). If the copy is cut off partway through instead of waiting for that
file to finish, that's a real failure.

**Parallel instrumentation:** `zrw-deep-observe.sh fds <rsync PID>` right
before pressing `p`, and again once the job has exited — confirming the
write fd to the temp file closed cleanly (commit complete) and no orphaned
fd was left pointing at a half-written file.

### I.2 — `[Q]` ends safely and leaves the job resumable

Resume the job (`--resume`), and this time press `q` while a file is being
copied.

**What to look for:** same as `[P]` — the file in progress finishes
normally, then it exits. Run `--status` afterward: the job must be left in
a consistent state (not `FAILED` because of the `[Q]` itself), ready for
`--resume` again.

**Parallel instrumentation:** the same `fds` check as in I.1, plus
`zrw-deep-observe.sh tree <PID>` to confirm no child process (rsync, hash)
is left orphaned after the main worker has already exited.

### I.3 — `[C]` changes BW, nice, ionice, and cooldown live

Resume the job again. Press `c`, a menu appears. Change BW (option `1`) to
something noticeably different from what it was (e.g. if it was 35M, set
15M), and confirm it applies to the next file.

**What to look for:** an `OPERATOR` line with `bw_manual=15M` shows up in
`journal.tsv`, and in the dashboard/log the *next* file must copy
noticeably slower (or faster if BW was raised) than the previous one. The
file that was already being copied at the moment `[C]` was pressed must
**not** change speed mid-way — the change applies starting with the next
one.

Repeat the same with nice (option `2`) and ionice (option `3`).

**Parallel instrumentation:** instead of trusting what the menu says,
`zrw-deep-observe.sh tree <PID>` reads the process's **actual** nice/ionice
via `ps`/`ionice -p` directly from the kernel, before and after each
change — confirming it's not just an internal script variable that
changed, but the process's real scheduling. And `zrw-deep-observe.sh disk`
before/after the BW change, to see the real difference in the device's
`wkB/s`.

### I.4 — `recordsize`/`threshold` changed from `[C]` don't affect the current job

With the same job running, go into `[C]`, option `8` (recordsize) and
change it to a value different from the one the dataset has.

**What to look for:** the menu itself says "Applies: NEXT JOB" — confirm
the current job keeps evaluating files against the *original* recordsize,
not the one just entered. Same with `threshold` (option `9`, which says
"Applies: NEXT INVENTORY"): this job's already-frozen inventory must not
change even if the threshold is changed now.

### I.5 — Wizard with no arguments detects the previous job

Let the job above finish (or pause it with `[Q]`). Run the worker **with no
arguments at all**:

```bash
/mnt/toolbox/scripts/zrw/zfs-reblock-worker.sh
```

**What to look for:** the wizard must start by showing that it found a
previous job, its state (how many done, pending, failed), and offer options
that make sense for that state (resume, view details, start a new one) —
it must not offer to create a new job as if nothing had happened before.

### I.6 — `whiptail` browser and its fallback

Inside the wizard (previous step), get to the part that asks for a
directory to be chosen. It should open the visual browser (`whiptail`,
already confirmed to be installed). Navigate a couple of levels and
confirm it selects the path correctly.

Then, to test the fallback, temporarily move `whiptail` out of the PATH:

```bash
sudo mv /usr/bin/whiptail /usr/bin/whiptail.bak   # or wherever it is
/mnt/toolbox/scripts/zrw/zfs-reblock-worker.sh
# ... navigate the directory selector ...
sudo mv /usr/bin/whiptail.bak /usr/bin/whiptail   # restore it as soon as done
```

**What to look for:** without `whiptail`, the wizard must fall back to the
pure-Bash built-in selector (mentioned in `--check` as "always available")
and remain usable, without breaking or failing.

---

## Section H — the governor's full authority cycle

This is a single continuous flow, with a job running under `--adaptive
auto` (the default) for several minutes, so there's time to see all four
steps.

```bash
/mnt/toolbox/scripts/zrw/zfs-reblock-worker.sh /mnt/toolbox/media/ZRW-PRUEBAS-TEMPORAL-20260919 --new-job
```

1. **`[C]` → `1` → `20M`, confirm "apply to next file".** The log will show
   `[OPERATOR] BW manual=20M. Techo absoluto: AUTO solo podra REDUCIR.`
   Leave the server quiet (no generated load) for a couple of minutes.
   **What to look for:** AUTO must **not** raise BW above 20M on its own,
   even if the server is idle — the manual ceiling rules.

2. **Real pressure.** In another terminal, run something that generates
   real I/O load, for example:
   ```bash
   fio --name=stress --filename=/mnt/toolbox/media/.stress-tmp --size=8G \
       --rw=randrw --bs=64k --iodepth=32 --numjobs=4 --runtime=120 --time_based
   ```
   **What to look for:** with the manual ceiling set at 20M, AUTO **must**
   still be able to drop BW below 20M under that pressure — the manual
   ceiling is an upper bound, not a floor. `[AUTO] THROTTLE` will show up
   in the log, dropping from 20M.

3. **Stop the pressure** (`Ctrl+C` on `fio`, or let `--runtime` finish).
   The server goes quiet again.

4. **`[C]` → `a`** (return authority to AUTO). The log will show
   `[OPERATOR] Autoridad de BW devuelta explicitamente a AUTO.` **What to
   look for:** with authority returned and the server healthy, AUTO should
   start raising BW gradually again, as in round 9 (up to `--bw-max` given
   enough time).

All of these changes (manual ceiling, throttle, authority handback) are
confirmed in `journal.tsv` at every step.

**Parallel instrumentation, looping through this whole flow:**
`zrw-deep-observe.sh watch <PID> 10` — a full snapshot (tree, per-process
I/O, fds, memory, cgroup, real disk) every 10 seconds, to have the complete
time series across the four steps and be able to correlate, minute by
minute, the operator's action, what the log reports, and what the kernel
actually did. This also helps catch anything the log doesn't mention — a
slow memory leak, an fd that never closes, I/O that doesn't match what the
configured BW should allow.

---

## When finished

Once the desired steps for the session are covered (no need to do
everything in one go), `events.log`/`journal.tsv` and the `/proc`
instrumentation are reviewed, an item-by-item summary is put together the
same way as in previous rounds, [`docs/TEST-PLAN.md`](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/docs/TEST-PLAN.md)
gets updated, and the test directory, any leftover job, and
`zrw-deep-observe.sh`'s capture files get cleaned up (after bringing the
relevant evidence into the repository) — the same protocol as always.
