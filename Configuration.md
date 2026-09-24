# Configuración

**[Leer en español ↓](#español)** · **[Read in English ↓](#english)**

---

# Español

Los parámetros configurables tienen una **única fuente de definición**. CLI y
wizard alimentan exactamente el mismo objeto de configuración, de modo que no
puede ocurrir que `--cooldown 20` signifique una cosa y el wizard guarde otra.

```
             DEFAULTS
                │
       ┌────────┴────────┐
      CLI             WIZARD
       └────────┬────────┘
                ▼
        CONFIGURACIÓN FINAL
                ▼
           CORE WORKER
```

## Configuración operativa

Estos seis son los que normalmente se tocan. Los defaults son literalmente los
del V2.

| Parámetro | CLI | Default |
|---|---|---:|
| Umbral de candidatos | `--threshold` | 2 GiB |
| Recordsize esperado | `--recordsize` | 1M |
| Límite de I/O | `--bwlimit` | 35M |
| Prioridad de CPU | `--nice` | 19 |
| Prioridad de I/O | `--ionice` | 3 (idle) |
| Cooldown entre archivos | `--cooldown` | 30 s |

## Configuración avanzada

| Parámetro | CLI | Default |
|---|---|---:|
| Margen de espacio | `--space-margin` | 20 % (mínimo absoluto 1 GiB) |
| Reintentos por archivo | `--retries` | 2 |
| Nivel de integridad | `--integrity` | `maximum` |
| Modo del governor | `--adaptive` | `auto` |
| BW mínimo del governor | `--bw-min` | 10M |
| BW máximo del governor | `--bw-max` | 80M |
| Período de muestreo | `--health-interval` | 10 s |
| Perfil | `--profile` | `default` |
| Modo de cooldown | `--cooldown-mode` | `fixed` |
| Parar tras N archivos | `--stop-after` | 0 (sin límite) |
| Parar a una hora | `--stop-at` | — |

## Contrato de seguridad: no configurable

Nada de esto tiene interruptor, ni en CLI ni en el wizard.

| Garantía | Estado |
|---|---|
| Lock exclusivo por job | SIEMPRE |
| Copia a temporal + rename atómico | SIEMPRE |
| Verificación de tamaño | SIEMPRE |
| Verificación de identidad del origen | SIEMPRE |
| Preservación de atime | SIEMPRE |
| Preservación de mtime | SIEMPRE |
| Preservación de ACL | SIEMPRE — verificada con la herramienta que exige la `acltype` del dataset |
| Preservación de xattr | SIEMPRE |
| Preservación de mode / UID / GID | SIEMPRE |
| Preservación de sparse (`rsync -S`) | SIEMPRE |
| Inventario snapshot | SIEMPRE |
| `sync` después de cada archivo | SIEMPRE |
| El recordsize del dataset no se modifica | SIEMPRE |
| Un dataset que no se puede verificar no se procesa | SIEMPRE |

Esa última fila es un cambio de contrato en 4.2.0, y conviene decirlo sin
rodeos: si este host no tiene con qué comprobar la `acltype` de un dataset, sus
archivos **no se tocan**, y si eso vale para todo el árbol el worker sale con
`20` (`EX_DEP_MISSING`). Antes seguía adelante comparando con
`rsync --itemize-changes`, que sobre `acltype=nfsv4` no comprueba nada.

En un TrueNAS SCALE con datasets NFSv4 eso significa `nfs4xdr_getfacl` y `jq`
presentes. El preflight los nombra uno por uno.

## Por qué el margen de espacio es un parámetro deliberado

Durante la operación coexisten el original y el temporal. Comprobar
`disponible > tamaño del archivo`, como hacía el V2, es demasiado justo: no
deja lugar para el overhead de ZFS ni para ninguna otra escritura concurrente.

```
requerido = tamaño del archivo + máx(porcentaje de seguridad, mínimo absoluto)
```

Con los defaults, un archivo de 100 GiB requiere 120 GiB libres; uno de 2 GiB
requiere 3 GiB, porque el 20 % de 2 GiB queda por debajo del mínimo de 1 GiB.

## Umbral y recordsize son políticas independientes

Están relacionados conceptualmente, pero no acoplados en el código. Eso permite
usar el mismo worker para:

| recordsize | umbral razonable |
|---|---|
| 1M | > 2 GiB |
| 512K | > 1 GiB |
| 128K | > 256 MiB |

sin reescribir nada.

Ambos definen el universo del job. Cambiarlos desde el menú `[C]` durante una
ejecución no altera el inventario en curso: se preparan para el próximo job o
el próximo inventario, y el dashboard lo dice explícitamente.

## Perfiles

Son puntos de partida, no benchmarks de hardware.

| Perfil | BW | min–max | cooldown | governor |
|---|---:|---:|---:|---|
| `default` | 35M | 10M–80M | 30 s | auto |
| `slow-hdd` | 20M | 8M–40M | 45 s | guarded |
| `fast-storage` | 80M | 20M–160M | 10 s | auto |
| `night` | 35M | 10M–80M | 30 s | auto |
| `conservative` | 15M | 8M–30M | 60 s | guarded |

Ajústelos a su hardware en `examples/profiles.conf`; el worker no presume qué
es "normal" para su NAS.

## Autoridad en tiempo de ejecución

Cambiar el BW desde `[C]` crea un techo manual. AUTO puede bajar de ahí, nunca
superarlo. Para devolver el permiso:

```
[C] → 9) Devolver autoridad de BW a AUTO
```

Cada modificación manual queda registrada en el journal, de modo que después se
puede responder "¿por qué el worker estaba trabajando a 20M?".

## Cooldown fijo o adaptativo

`fixed` es el comportamiento del V2: la pausa entre archivos es siempre la
misma. Es el default, porque es predecible.

`adaptive` mueve la pausa con el estado del servidor, tomando como base el
valor configurado:

| Servidor | Cooldown |
|---|---|
| `HEALTHY` | mitad de la base |
| `BUSY` | la base |
| `PRESSURE` | el doble |
| `CRITICAL` | el triple |

Es el mismo criterio que el governor aplica al ancho de banda, pero sobre la
presión sostenida en lugar de la instantánea.

## Condiciones de parada

Para ventanas de mantenimiento sin supervisión:

```bash
--stop-after 50      # detenerse tras reescribir 50 archivos
--stop-at 06:00      # detenerse al llegar esa hora
```

La parada ocurre **entre** archivos, nunca a mitad de una copia. El job queda
reanudable con `--resume`. `--stop-at` solo se dispara si la hora indicada es
posterior al arranque del job, para no detenerse al cruzar la medianoche.

## Lo que deliberadamente no es configurable

Hubo dos parámetros que se evaluaron y se decidió no exponer:

- **Concurrencia (`WORKERS`).** Paralelizar contradice el objetivo del worker:
  minimizar el impacto sobre el almacenamiento. Con archivos delicados, dos
  reescrituras simultáneas sobre el mismo pool son justamente lo que no se
  quiere. Un archivo por vez.
- **`nice` e `ionice` bajo control del governor.** Son los airbags del worker.
  Que el servidor esté tranquilo ahora no significa que lo siga estando dentro
  de treinta segundos. Se cambian a mano, nunca solos.

---

# English

Configurable parameters have a **single source of definition**. The CLI and
the wizard feed exactly the same configuration object, so it can never happen
that `--cooldown 20` means one thing and the wizard saves another.

```
             DEFAULTS
                │
       ┌────────┴────────┐
      CLI             WIZARD
       └────────┬────────┘
                ▼
        CONFIGURACIÓN FINAL
                ▼
           CORE WORKER
```

## Operational configuration

These six are the ones normally touched. The defaults are literally V2's.

| Parameter | CLI | Default |
|---|---|---:|
| Candidate threshold | `--threshold` | 2 GiB |
| Expected recordsize | `--recordsize` | 1M |
| I/O limit | `--bwlimit` | 35M |
| CPU priority | `--nice` | 19 |
| I/O priority | `--ionice` | 3 (idle) |
| Cooldown between files | `--cooldown` | 30 s |

## Advanced configuration

| Parameter | CLI | Default |
|---|---|---:|
| Space margin | `--space-margin` | 20% (absolute minimum 1 GiB) |
| Retries per file | `--retries` | 2 |
| Integrity level | `--integrity` | `maximum` |
| Governor mode | `--adaptive` | `auto` |
| Governor minimum BW | `--bw-min` | 10M |
| Governor maximum BW | `--bw-max` | 80M |
| Sampling period | `--health-interval` | 10 s |
| Profile | `--profile` | `default` |
| Cooldown mode | `--cooldown-mode` | `fixed` |
| Stop after N files | `--stop-after` | 0 (no limit) |
| Stop at a time | `--stop-at` | — |

## Safety contract: not configurable

None of this has a switch, not in the CLI and not in the wizard.

| Guarantee | State |
|---|---|
| Exclusive lock per job | ALWAYS |
| Copy to temp file + atomic rename | ALWAYS |
| Size verification | ALWAYS |
| Source identity verification | ALWAYS |
| atime preservation | ALWAYS |
| mtime preservation | ALWAYS |
| ACL preservation | ALWAYS — verified with the tool the dataset's `acltype` requires |
| xattr preservation | ALWAYS |
| mode / UID / GID preservation | ALWAYS |
| Sparse preservation (`rsync -S`) | ALWAYS |
| Inventory snapshot | ALWAYS |
| `sync` after every file | ALWAYS |
| The dataset's recordsize is not modified | ALWAYS |
| A dataset that can't be verified isn't processed | ALWAYS |

That last row is a contract change in 4.2.0, and it's worth stating plainly:
if this host has no way to check a dataset's `acltype`, its files are **not
touched**, and if that's true for the entire tree, the worker exits with `20`
(`EX_DEP_MISSING`). Previously it would carry on comparing with
`rsync --itemize-changes`, which checks nothing at all on `acltype=nfsv4`.

On a TrueNAS SCALE with NFSv4 datasets that means `nfs4xdr_getfacl` and `jq`
must be present. The preflight names each one individually.

## Why the space margin is a deliberate parameter

During the operation, the original and the temp file coexist. Checking
`available > file size`, as V2 did, is too tight: it leaves no room for ZFS
overhead or for any other concurrent write.

```
required = file size + max(safety percentage, absolute minimum)
```

With the defaults, a 100 GiB file requires 120 GiB free; a 2 GiB file
requires 3 GiB, because 20% of 2 GiB falls below the 1 GiB minimum.

## Threshold and recordsize are independent policies

They're conceptually related, but not coupled in the code. That lets the same
worker be used for:

| recordsize | reasonable threshold |
|---|---|
| 1M | > 2 GiB |
| 512K | > 1 GiB |
| 128K | > 256 MiB |

without rewriting anything.

Both define the job's universe. Changing them from the `[C]` menu during a
run doesn't alter the inventory in progress: they're prepared for the next
job or the next inventory, and the dashboard says so explicitly.

## Profiles

They're starting points, not hardware benchmarks.

| Profile | BW | min–max | cooldown | governor |
|---|---:|---:|---:|---|
| `default` | 35M | 10M–80M | 30 s | auto |
| `slow-hdd` | 20M | 8M–40M | 45 s | guarded |
| `fast-storage` | 80M | 20M–160M | 10 s | auto |
| `night` | 35M | 10M–80M | 30 s | auto |
| `conservative` | 15M | 8M–30M | 60 s | guarded |

Adjust them to your hardware in `examples/profiles.conf`; the worker doesn't
assume what's "normal" for your NAS.

## Runtime authority

Changing BW from `[C]` creates a manual ceiling. AUTO can go lower than that,
never higher. To give the authority back:

```
[C] → 9) Devolver autoridad de BW a AUTO
```

Every manual change is recorded in the journal, so later you can answer "why
was the worker running at 20M?".

## Fixed or adaptive cooldown

`fixed` is V2's behavior: the pause between files is always the same. It's
the default, because it's predictable.

`adaptive` moves the pause with the server's state, using the configured
value as a base:

| Server | Cooldown |
|---|---|
| `HEALTHY` | half the base |
| `BUSY` | the base |
| `PRESSURE` | double |
| `CRITICAL` | triple |

It's the same criterion the governor applies to bandwidth, but based on
sustained pressure rather than the instantaneous reading.

## Stop conditions

For unattended maintenance windows:

```bash
--stop-after 50      # detenerse tras reescribir 50 archivos
--stop-at 06:00      # detenerse al llegar esa hora
```

The stop happens **between** files, never mid-copy. The job stays resumable
with `--resume`. `--stop-at` only fires if the given time is later than the
job's start time, so it doesn't stop when crossing midnight.

## What is deliberately not configurable

Two parameters were evaluated and it was decided not to expose them:

- **Concurrency (`WORKERS`).** Parallelizing contradicts the worker's goal:
  minimizing impact on the storage. With sensitive files, two simultaneous
  rewrites on the same pool are exactly what's not wanted. One file at a
  time.
- **`nice` and `ionice` under governor control.** They're the worker's
  airbags. The server being quiet right now doesn't mean it will still be
  quiet in thirty seconds. They're changed by hand, never on their own.
