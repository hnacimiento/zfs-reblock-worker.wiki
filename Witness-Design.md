# Diseño — `zrw-witness.sh`, el compañero de observabilidad del worker

**[Leer en español ↓](#español)** · **[Read in English ↓](#english)**

---

# Español

**Estado: pendiente de construcción. No ejecutar todavía.** Este documento
es el plan y la especificación, para retomar cuando el trabajo sobre
`zfs-reblock-worker.sh` en sí (el script principal) se dé por terminado —
es decir, después de cerrar lo que quede del `TEST-PLAN.md`, incluida la
ronda de consola en vivo ([Live Console Protocol](Live-Console-Protocol)).

## Qué es y qué no es

`zrw-witness.sh` es una herramienta **paralela y de solo lectura**: se
engancha a un `zfs-reblock-worker.sh` que ya está corriendo (por nombre de
proceso y PID, sin necesitar que se le pase de antemano), y produce
evidencia estructurada — visual en vivo y also un registro reproducible
para analizar después — de lo que el proceso y sus hijos están haciendo
realmente a nivel del sistema. No es parte del worker, no lo modifica, no
influye en su comportamiento ni en su timing de forma significativa (todo
apoyado en lecturas de `/proc`, igual que su predecesor `zrw-deep-observe.sh`).

No reemplaza `events.log`/`journal.tsv` (lo que el worker *dice* que hizo):
los complementa con lo que el kernel *sabe* que pasó, y cruza ambas fuentes
para señalar discrepancias.

## Taxonomía — todo lo que ya existe y que esta herramienta debe conocer/usar

### Herramientas ya construidas, para reusar o evolucionar
- **[`remote/zrw-deep-observe.sh`](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/remote/zrw-deep-observe.sh)** (ronda 10, verificada contra un worker
  real): `tree`, `io`, `fds`, `mem`, `cgroup`, `disk`, `snapshot`, `watch`.
  Es la base directa de `zrw-witness.sh` — mismo enfoque 100% `/proc`, sin
  `strace` (no instalado en el NAS de referencia; no instalarlo por cuenta
  propia, es una modificación al host). `zrw-witness.sh` debería absorber
  estos subcomandos y agregar auto-descubrimiento de PID + estructuración +
  correlación con el log del worker.
- **[`remote/zrw-lab-dataset.sh`](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/remote/zrw-lab-dataset.sh)** (ronda 9): patrón de dataset descartable
  para pruebas que necesitan propiedades ZFS que la producción no tiene.
  Relevante como referencia de estilo (seguridad, confirmación, limpieza),
  no funcionalmente parte de `zrw-witness.sh`.
- **[Live Console Protocol](Live-Console-Protocol)** (ronda de consola en vivo): el
  protocolo humano que `zrw-witness.sh` debería automatizar/estructurar del
  lado de la observación — hoy ese protocolo indica correr `snapshot` de
  forma manual en momentos puntuales; `zrw-witness.sh` debería saber solo,
  por el contenido del log, cuándo esos momentos ocurren (ver
  "Disparadores" más abajo).

### Hallazgos reales de las rondas 1-10 que `zrw-witness.sh` debería saber vigilar
- **Ronda 5**: `hash_of()` no quitaba la barra invertida que `sha256sum`
  antepone a nombres con salto de línea/backslash — corregido en 4.2.3.
  `zrw-witness.sh` podría, al ver un nombre de archivo con esos caracteres
  en el inventario, marcarlo como "caso límite conocido" y confirmar el
  hash calculado contra un cálculo independiente propio.
- **Ronda 5**: `xattr_equal()`/`acl_equal_posix()` asumían encabezados de
  tamaño fijo en `getfattr`/`getfacl` — mismo origen que el anterior,
  corregido en la misma versión.
- **Ronda 6**: pausa protectiva bajo presión sostenida — el worker sale con
  código 13 por defecto. Con `--auto-resume` (4.3.0, confirmado con carga
  sintética real en la ronda 10) espera y retoma solo. `zrw-witness.sh`
  debería resaltar visualmente la transición `HEALTHY → PRESSURE → CRITICAL
  → EMERGENCY → PAUSA PROTECTIVA → (recuperación o timeout)` como una línea
  de tiempo propia, coloreada por severidad.
- **Ronda 7**: temporal `.zrw-*` de OTRO job → se dejaba intacto, sin tocar
  (no va a cuarentena; eso es solo para huérfanos del mismo job). Corromper
  el temporal antes de verificar → `FAILED` limpio, sin commit. `DONE`
  forzado a mano + modificación → `RECOVERED`. `zrw-witness.sh` podría
  vigilar el directorio `quarantine/` del job y marcar en su línea de
  tiempo cualquier `QUARANTINE`/`RECOVERED` en el journal, con el archivo
  involucrado.
- **Ronda 9**: causa raíz de `zdb -O` fallando en archivos recién escritos
  — no es un bug, es el ciclo de sincronización de TXG (`zfs_txg_timeout`,
  ~5-10s de retraso). `zrw-witness.sh`, si alguna vez ofrece un modo de
  inspección `zdb -O` bajo demanda sobre un archivo recién comprometido,
  **debe** esperar ese ciclo antes de reportar `UNKNOWN` como si fuera un
  fallo real.
- **Ronda 9**: error metodológico propio — generar archivos de prueba con
  `/dev/urandom` contamina la medición de "servidor ocioso" que se está
  tratando de hacer. `zrw-witness.sh` debería, si alguna vez genera carga
  de prueba, usar `/dev/zero` y esperar a que el sistema se asiente antes
  de tomar una baseline — la misma lección, aplicada de una vez por todas
  en la herramienta en vez de tener que recordarla cada ronda.
- **Ronda 10**: `--auto-resume` con presión sintética real (`fio`)
  confirmado end-to-end: pausa (35s), sigue vivo, corta la presión,
  reanuda solo (40s después), termina con código 0 (no 13). El log de esa
  corrida es la referencia de qué patrón de eventos debe reconocer
  `zrw-witness.sh` como "ciclo de auto-resume exitoso" vs uno que se
  rindió por timeout.

### Puntos del contrato de seguridad que valen la pena instrumentar
Del README, "Contrato de seguridad" (11 invariantes) — los que más se
benefician de evidencia en vivo en vez de solo confiar en el log:
- **#2/#6 (temporal + rename atómico)**: capturar la transición de fd en
  el commit (visto en la ronda 10: el momento exacto en que el descriptor
  de escritura al `.tmp` desaparece y el archivo final tiene un inode
  nuevo).
- **#4 (hash pre/post-commit)**: correlacionar el algoritmo real usado
  (`$HASH_ALGO`, ahora con cascada `b2→b3→sha256` desde 4.4.0) contra el
  hijo (`b2sum`/`sha256sum`/etc.) realmente invocado, visible en el árbol
  de procesos.
- **#9 (ancla de rollback)**: confirmar vía `fds`/`stat` que el hardlink de
  ancla existe con el mismo inode que el original, durante la ventana
  entre commit y verificación post-commit.

## Arquitectura propuesta

1. **Auto-descubrimiento**: `pgrep -f zfs-reblock-worker.sh` (con manejo de
   múltiples jobs corriendo a la vez, `--workers N>1`, o dos jobs distintos
   en simultáneo) en vez de requerir un PID a mano como
   `zrw-deep-observe.sh` hoy.
2. **Dos salidas, no una**:
   - **Vivo/visual**: un dashboard de terminal (reutilizando el color/
     formato que ya usa el propio worker) que se actualiza en el lugar,
     no una sucesión de bloques como `watch` hoy.
   - **Estructurado/reproducible**: un log JSONL (una línea JSON por
     evento/muestra), para poder reconstruir la sesión completa después,
     graficarla, o compararla entre corridas.
3. **Motor de correlación**: lee `events.log`/`journal.tsv` del job en
   paralelo a las muestras de `/proc`, y en vez de mostrar dos streams
   separados, los intercala por timestamp y **señala discrepancias** (ej.
   el log dice `bw=20M` pero `iostat` muestra sostenidamente menos/más).
4. **Disparadores conocidos** (en vez de que el operador tenga que decidir
   cuándo mirar): reconoce en el log las líneas `[PROCESS]`, `[VERIFY]`,
   `[OK]`, `[AUTO] PAUSA PROTECTIVA`, `[AUTO] Presion liberada`,
   `[RECOVERY]`, `QUARANTINE`, `[OPERATOR]` — y en esos momentos exactos
   toma una foto más detallada (equivalente a `snapshot` hoy) en vez de
   solo la muestra periódica liviana.
5. **Capa de anomalías**: reglas simples, basadas en los hallazgos de
   arriba — un fd abierto sin cambio de posición por más de N segundos
   durante una copia activa (posible estancamiento), RSS creciendo sin
   bajar entre archivos (posible fuga), I/O real que no coincide con el BW
   configurado por más de cierto margen.
6. **Cero dependencias nuevas**: todo con lo que ya está instalado
   (`/proc`, `ps`, `ionice`, `iostat`, `zpool iostat`, `pstree` — todos
   confirmados presentes). `strace` queda documentado como mejora opcional
   si el operador decide instalarlo, nunca un requisito.

## Mejoras propuestas (para revisar, no decididas)

- **Reporte final en HTML/Artifact**: dado que ya se genera un JSONL
  estructurado, convertirlo en una línea de tiempo visual (parecido a un
  timeline de performance de navegador) sería un buen cierre para una
  sesión de consola en vivo — algo para publicar como Artifact al terminar
  una ronda, no algo que corra en el NAS.
- **Modo "solo anomalías"**: para una corrida larga desatendida (como la
  ronda 6, 3h20m), un modo de `zrw-witness.sh` que no imprima nada salvo
  cuando detecta algo fuera de lo esperado, para no generar ruido en una
  corrida de producción real.
- **Integración con `--auto-resume`**: cuando `zrw-witness.sh` ve una
  `PAUSA PROTECTIVA`, podría automáticamente aumentar su frecuencia de
  muestreo (de cada 10s a cada 2s) durante la ventana de espera, para
  capturar el momento exacto de la recuperación con más resolución que en
  el resto de la corrida.
- **Verificación cruzada de hash independiente**: para el caso límite de
  nombres con caracteres especiales (ronda 5), que `zrw-witness.sh` calcule
  su propio hash del archivo en cuestión con una herramienta distinta a la
  que usa el worker, como segunda fuente de verdad, sin depender de que el
  worker esté "bien" para confiar en el resultado.

## Cuándo retomar esto

Cuando se cierre [Live Console Protocol](Live-Console-Protocol) (secciones I y H del
`TEST-PLAN.md`) y el resto de los pendientes autónomos que quedan del
worker principal. En ese momento, este documento es el punto de partida:
no hace falta releer todo el historial de rondas, la taxonomía de arriba
ya extrae lo que importa.

---

# English

**Status: not yet built. Do not run it yet.** This document is the plan
and specification, to be picked up once the work on
`zfs-reblock-worker.sh` itself (the main script) is considered finished —
that is, after closing out whatever remains of `TEST-PLAN.md`, including
the live-console round ([Live Console Protocol](Live-Console-Protocol)).

## What it is and what it isn't

`zrw-witness.sh` is a **parallel, read-only** tool: it attaches to a
`zfs-reblock-worker.sh` that's already running (by process name and PID,
without needing to be told in advance which one), and produces structured
evidence — live/visual, and also a reproducible record to analyze
afterward — of what the process and its children are actually doing at
the system level. It's not part of the worker, doesn't modify it, and
doesn't meaningfully influence its behavior or timing (everything is based
on reads from `/proc`, the same as its predecessor `zrw-deep-observe.sh`).

It doesn't replace `events.log`/`journal.tsv` (what the worker *says* it
did): it complements them with what the kernel *knows* happened, and
cross-checks both sources to flag discrepancies.

## Taxonomy — everything that already exists and that this tool should know about/use

### Tools already built, to reuse or evolve
- **[`remote/zrw-deep-observe.sh`](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/remote/zrw-deep-observe.sh)** (round 10, verified against a real
  worker): `tree`, `io`, `fds`, `mem`, `cgroup`, `disk`, `snapshot`,
  `watch`. It's the direct base for `zrw-witness.sh` — the same 100%
  `/proc` approach, no `strace` (not installed on the reference NAS; not
  to be installed on one's own, since that's a modification to the host).
  `zrw-witness.sh` should absorb these subcommands and add PID
  auto-discovery + structuring + correlation with the worker's log.
- **[`remote/zrw-lab-dataset.sh`](https://github.com/hnacimiento/zfs-reblock-worker/blob/master/remote/zrw-lab-dataset.sh)** (round 9): the disposable-dataset pattern
  for tests that need ZFS properties production doesn't have. Relevant as
  a style reference (safety, confirmation, cleanup), not functionally
  part of `zrw-witness.sh`.
- **[Live Console Protocol](Live-Console-Protocol)** (live-console round): the human
  protocol that `zrw-witness.sh` should automate/structure on the
  observation side — today that protocol calls for running `snapshot`
  manually at specific moments; `zrw-witness.sh` should know on its own,
  from the log's content, when those moments occur (see "Triggers" below).

### Real findings from rounds 1-10 that `zrw-witness.sh` should know to watch for
- **Round 5**: `hash_of()` didn't strip the backslash `sha256sum` prepends
  to names containing a newline/backslash — fixed in 4.2.3.
  `zrw-witness.sh` could, on seeing a filename with those characters in
  the inventory, flag it as a "known edge case" and confirm the computed
  hash against its own independent computation.
- **Round 5**: `xattr_equal()`/`acl_equal_posix()` assumed fixed-size
  headers in `getfattr`/`getfacl` output — same root cause as the
  previous item, fixed in the same version.
- **Round 6**: protective pause under sustained pressure — the worker
  exits with code 13 by default. With `--auto-resume` (4.3.0, confirmed
  with real synthetic load in round 10) it waits and resumes on its own.
  `zrw-witness.sh` should visually highlight the transition `HEALTHY →
  PRESSURE → CRITICAL → EMERGENCY → PROTECTIVE PAUSE → (recovery or
  timeout)` as its own timeline, color-coded by severity.
- **Round 7**: a `.zrw-*` temp file from ANOTHER job → left intact,
  untouched (it doesn't go to quarantine; that's only for orphans of the
  same job). Corrupting the temp file before verification → clean
  `FAILED`, no commit. A `DONE` forced by hand + modification →
  `RECOVERED`. `zrw-witness.sh` could watch the job's `quarantine/`
  directory and flag any `QUARANTINE`/`RECOVERED` in the journal on its
  timeline, along with the file involved.
- **Round 9**: root cause of `zdb -O` failing on freshly written files —
  it's not a bug, it's the TXG sync cycle (`zfs_txg_timeout`, ~5-10s of
  delay). `zrw-witness.sh`, if it ever offers an on-demand `zdb -O`
  inspection mode for a just-committed file, **must** wait out that cycle
  before reporting `UNKNOWN` as if it were a real failure.
- **Round 9**: a methodological error of its own — generating test files
  with `/dev/urandom` contaminates the "idle server" measurement that's
  being attempted. `zrw-witness.sh` should, if it ever generates test
  load, use `/dev/zero` and wait for the system to settle before taking a
  baseline — the same lesson, applied once and for all in the tool
  instead of having to remember it every round.
- **Round 10**: `--auto-resume` with real synthetic pressure (`fio`)
  confirmed end-to-end: pauses (35s), stays alive, pressure is cut,
  resumes on its own (40s later), finishes with exit code 0 (not 13). The
  log from that run is the reference for the event pattern
  `zrw-witness.sh` should recognize as a "successful auto-resume cycle"
  versus one that gave up on a timeout.

### Safety-contract points worth instrumenting
From the README's "Safety contract" (11 invariants) — the ones that
benefit most from live evidence instead of just trusting the log:
- **#2/#6 (temp file + atomic rename)**: capture the fd transition at
  commit time (seen in round 10: the exact moment the write descriptor to
  the `.tmp` file disappears and the final file has a new inode).
- **#4 (pre/post-commit hash)**: correlate the actual algorithm used
  (`$HASH_ALGO`, now with a `b2→b3→sha256` cascade since 4.4.0) against
  the child process (`b2sum`/`sha256sum`/etc.) that's actually invoked,
  visible in the process tree.
- **#9 (rollback anchor)**: confirm via `fds`/`stat` that the anchor
  hardlink exists with the same inode as the original, during the window
  between commit and post-commit verification.

## Proposed architecture

1. **Auto-discovery**: `pgrep -f zfs-reblock-worker.sh` (handling multiple
   jobs running at once, `--workers N>1`, or two distinct jobs
   simultaneously) instead of requiring a manual PID like
   `zrw-deep-observe.sh` does today.
2. **Two outputs, not one**:
   - **Live/visual**: a terminal dashboard (reusing the same color/format
     the worker itself already uses) that updates in place, not a
     succession of blocks like `watch` does today.
   - **Structured/reproducible**: a JSONL log (one JSON line per
     event/sample), so the full session can be reconstructed afterward,
     charted, or compared between runs.
3. **Correlation engine**: reads the job's `events.log`/`journal.tsv` in
   parallel with the `/proc` samples, and instead of showing two separate
   streams, interleaves them by timestamp and **flags discrepancies**
   (e.g., the log says `bw=20M` but `iostat` sustains a lower/higher
   value).
4. **Known triggers** (instead of leaving it to the operator to decide
   when to look): recognizes the log lines `[PROCESS]`, `[VERIFY]`,
   `[OK]`, `[AUTO] PAUSA PROTECTIVA`, `[AUTO] Presion liberada`,
   `[RECOVERY]`, `QUARANTINE`, `[OPERATOR]` — and at those exact moments
   takes a more detailed snapshot (equivalent to today's `snapshot`)
   instead of just the light periodic sample.
5. **Anomaly layer**: simple rules, based on the findings above — an fd
   open without a position change for more than N seconds during an
   active copy (possible stall), RSS growing without dropping between
   files (possible leak), real I/O that doesn't match the configured BW
   by more than a certain margin.
6. **Zero new dependencies**: everything with what's already installed
   (`/proc`, `ps`, `ionice`, `iostat`, `zpool iostat`, `pstree` — all
   confirmed present). `strace` remains documented as an optional
   improvement if the operator decides to install it, never a
   requirement.

## Proposed improvements (for review, not decided)

- **Final report in HTML/Artifact**: since a structured JSONL is already
  generated, turning it into a visual timeline (similar to a browser
  performance timeline) would make a good close-out for a live-console
  session — something to publish as an Artifact at the end of a round,
  not something that runs on the NAS.
- **"Anomalies only" mode**: for a long unattended run (like round 6,
  3h20m), a `zrw-witness.sh` mode that prints nothing except when it
  detects something out of the ordinary, so it doesn't generate noise
  during a real production run.
- **Integration with `--auto-resume`**: when `zrw-witness.sh` sees a
  `PROTECTIVE PAUSE`, it could automatically increase its sampling
  frequency (from every 10s to every 2s) during the waiting window, to
  capture the exact moment of recovery with higher resolution than the
  rest of the run.
- **Independent cross-hash verification**: for the edge case of names
  with special characters (round 5), have `zrw-witness.sh` compute its
  own hash of the file in question with a tool different from the one the
  worker uses, as a second source of truth, without depending on the
  worker being "correct" to trust the result.

## When to pick this up again

Once [Live Console Protocol](Live-Console-Protocol) is closed (sections I and H of
`TEST-PLAN.md`) along with the rest of the standalone items still pending
on the main worker. At that point, this document is the starting point:
there's no need to re-read the entire round history — the taxonomy above
already extracts what matters.
