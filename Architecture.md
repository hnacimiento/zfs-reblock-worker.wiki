# Arquitectura

**[Leer en español ↓](#español)** · **[Read in English ↓](#english)**

---

# Español

## Separación motor / interfaz

Aunque es un único `.sh`, internamente está organizado en capas. El wizard no
tiene lógica propia de reblock: solo recopila opciones. Así no puede pasar que
la CLI y el wizard terminen con dos comportamientos distintos.

```
            WIZARD                 CLI
               │                    │
               └─────────┬──────────┘
                         ▼
                  CONFIG RESOLVER      ← una única fuente de defaults
                         ▼
                  SYSTEM PREFLIGHT
                         ▼
                   ZFS PREFLIGHT
                         ▼
          ┌──────────────┴──────────────┐
       NEW JOB                      EXISTING JOB
          │                              │
      INVENTORY                      RECOVERY
          └──────────────┬──────────────┘
                         ▼
                    AUTO-BASELINE
                         ▼
                    WORKER CORE ──┬── STATE
                         │        ├── LOG
                         │        └── JOURNAL
                         ▼
                      REPORT
```

## Pipeline por archivo

```
carga de estado
   └─ ¿terminal y coherente con el filesystem? → saltar
snapshot del archivo (size, inode, mtime, atime, mode, uid, gid, nlink)
   └─ nlink > 1 → SKIPPED
   └─ tamaño distinto del inventario → STALE
inspección zdb (advisory, solo se registra)
comprobación de espacio (tamaño + margen)
   └─ insuficiente → PAUSA DEL LOTE (no FAILED)
─────────────────────────── por cada intento ───────────────────────────
verificar identidad del origen                        → STALE si cambió
SHA-256 del origen  →  restaurar su atime de inmediato
rsync -aAXS --no-compress --bwlimit=<KiB>
────────────────────────────────────────────────────────────────────────
verificar identidad del origen                        → STALE si cambió
comparar tamaño origen / temporal
SHA-256 del temporal y comparación                    → FAILED si difiere
verificar ACL/xattr con el verificador que exige la acltype del dataset
restaurar atime y mtime capturados
verificar mode / uid / gid / atime / mtime
verificar identidad del origen (última ventana)       → STALE si cambió
══════════════════════ FRONTERA DE COMMIT: mv ═════════════════════════
SHA-256 post-commit (nivel maximum)
restaurar timestamps y reverificar invariantes
sync
DONE + journal
cooldown
```

## ACL y xattr: tres preguntas, no una

Verificar que la copia conserva los permisos extendidos del original parece una
sola pregunta, y no lo es. Colapsarlas en un único método global es lo que
permitía que el preflight informara READY y después fallara cada archivo, ya
copiado y hasheado.

| Capa | Pregunta | Dónde se responde |
|---|---|---|
| **Capacidades** | ¿Qué herramientas de ACL hay en este host? | `probe_acl_capabilities`, una vez en el preflight |
| **Política del dataset** | ¿Qué exige este dataset? | `acltype`, leído junto con `recordsize` en el mapa de datasets |
| **Verificador efectivo** | ¿Qué corrió para *este* archivo? | `acl_verifier_for`: política × capacidades |

```
acltype=nfsv4  →  nfs4xdr_getfacl -j | jq -S -c 'del(.path,.fhandle)'
acltype=posix  →  getfacl + getfattr
acltype=off    →  getfattr
```

`fhandle` se excluye de la comparación NFSv4 porque **tiene** que cambiar: el
archivo reescrito es un inode nuevo, por diseño. `path` también, por razones
obvias. Todo lo demás debe ser idéntico.

El cruce se resuelve **antes** de copiar. Un dataset cuya `acltype` no tiene
verificador en este host queda fuera del inventario, con el nombre de la
herramienta que falta; si ningún dataset del árbol es verificable, el worker
sale con `20` sin tocar un archivo. No hay fallback: hasta 4.1 había uno a
`rsync --itemize-changes`, que no sabe leer ACL NFSv4 y daba una respuesta
tranquilizadora y falsa.

## Frontera de commit

El único punto en que el nombre original pasa a apuntar a otro contenido es:

```
mv -f TEMPORAL ORIGINAL
```

El temporal se crea en el mismo directorio precisamente para que ese `mv` sea
un rename dentro del mismo filesystem, y por lo tanto atómico. Un error en
cualquier paso previo nunca convierte el temporal en el archivo original.

## Frontera de integridad

La **identidad** del origen se define como `size + inode + mtime`, y se
comprueba tres veces: antes de copiar, después de copiar y justo antes del
commit. Esa última comprobación es la que reduce al mínimo la ventana entre
"lo que verifiqué" y "lo que estoy reemplazando".

El **contenido** se comprueba por SHA-256, no por tamaño. Dos archivos del
mismo tamaño pueden diferir en un byte; para un video quizá nunca se note,
para un archivo delicado no alcanza.

## atime: por qué el orden importa

En un dataset con `atime` activo, **leer** un archivo modifica su atime. De ahí
dos consecuencias que definen el orden de las operaciones:

1. El atime se captura **antes** de cualquier lectura, incluido el hash. Un
   `touch -r` aplicado después de leer copiaría un atime ya contaminado: ese
   era el error del V2.
2. El hash del temporal se calcula **antes** de restaurarle los timestamps, y
   el hash post-commit se calcula **antes** de la restauración final. Si no,
   la propia verificación rompería la invariante que intenta verificar.

## Concurrencia

Un `flock` por job. Nunca se mata automáticamente la instancia anterior: se
informa y se sale. El lock protege contra dos workers sobre el mismo job, pero
no contra aplicaciones externas que modifiquen el árbol; para eso está la
detección de `STALE`.

## Recuperación tras reinicio

El `trap` de limpieza solo corre en salidas ordenadas. Un corte de energía no
ejecuta traps, así que la recuperación no depende del shell: al arrancar un
job se inspeccionan los temporales en disco y los estados persistidos.

## Hardlinks

Se omiten de forma conservadora: reemplazar el inode rompería el enlace con el
resto de los nombres. Una versión futura podría procesar grupos de hardlinks
de manera explícita; hacerlo implícitamente sería destructivo.

## Adaptive Resource Governor

Solo gobierna ancho de banda y cooldown. No toca recordsize, umbral,
integridad, preservación de metadatos, estrategia de commit ni concurrencia:
esos son parámetros funcionales, no aceleradores.

`nice` e `ionice` tampoco se ajustan automáticamente. Son los airbags del
worker: aunque el servidor esté tranquilo ahora, otro servicio puede empezar a
trabajar en cualquier momento.

La autoridad del operador es absoluta:

```
effective_bw ≤ operator_ceiling
```

AUTO puede ser más conservador que el operador, nunca más agresivo.

---

# English

## Engine / interface separation

Although it's a single `.sh`, internally it's organized in layers. The wizard
has no reblock logic of its own: it only collects options. That way the CLI
and the wizard can never end up with two different behaviors.

```
            WIZARD                 CLI
               │                    │
               └─────────┬──────────┘
                         ▼
                  CONFIG RESOLVER      ← a single source of defaults
                         ▼
                  SYSTEM PREFLIGHT
                         ▼
                   ZFS PREFLIGHT
                         ▼
          ┌──────────────┴──────────────┐
       NEW JOB                      EXISTING JOB
          │                              │
      INVENTORY                      RECOVERY
          └──────────────┬──────────────┘
                         ▼
                    AUTO-BASELINE
                         ▼
                    WORKER CORE ──┬── STATE
                         │        ├── LOG
                         │        └── JOURNAL
                         ▼
                      REPORT
```

## Per-file pipeline

```
carga de estado
   └─ ¿terminal y coherente con el filesystem? → saltar
snapshot del archivo (size, inode, mtime, atime, mode, uid, gid, nlink)
   └─ nlink > 1 → SKIPPED
   └─ tamaño distinto del inventario → STALE
inspección zdb (advisory, solo se registra)
comprobación de espacio (tamaño + margen)
   └─ insuficiente → PAUSA DEL LOTE (no FAILED)
─────────────────────────── por cada intento ───────────────────────────
verificar identidad del origen                        → STALE si cambió
SHA-256 del origen  →  restaurar su atime de inmediato
rsync -aAXS --no-compress --bwlimit=<KiB>
────────────────────────────────────────────────────────────────────────
verificar identidad del origen                        → STALE si cambió
comparar tamaño origen / temporal
SHA-256 del temporal y comparación                    → FAILED si difiere
verificar ACL/xattr con el verificador que exige la acltype del dataset
restaurar atime y mtime capturados
verificar mode / uid / gid / atime / mtime
verificar identidad del origen (última ventana)       → STALE si cambió
══════════════════════ FRONTERA DE COMMIT: mv ═════════════════════════
SHA-256 post-commit (nivel maximum)
restaurar timestamps y reverificar invariantes
sync
DONE + journal
cooldown
```

Stage by stage:

- Load state → is it terminal and consistent with the filesystem? → skip.
- Snapshot the file (size, inode, mtime, atime, mode, uid, gid, nlink).
  - `nlink > 1` → `SKIPPED`.
  - Size different from the inventory → `STALE`.
- `zdb` inspection (advisory only, just logged).
- Space check (size + margin).
  - Insufficient → `BATCH PAUSE` (not `FAILED`).
- For every attempt:
  - Verify the source's identity → `STALE` if it changed.
  - SHA-256 of the source → restore its atime immediately.
  - `rsync -aAXS --no-compress --bwlimit=<KiB>`.
  - Verify the source's identity again → `STALE` if it changed.
  - Compare source / temp file size.
  - SHA-256 of the temp file and comparison → `FAILED` if it differs.
  - Verify ACL/xattr with the verifier the dataset's `acltype` requires.
  - Restore the captured atime and mtime.
  - Verify mode / uid / gid / atime / mtime.
  - Verify the source's identity (last window) → `STALE` if it changed.
- **COMMIT BOUNDARY: `mv`**
  - Post-commit SHA-256 (maximum level).
  - Restore timestamps and re-verify invariants.
  - `sync`.
  - `DONE` + journal.
  - cooldown.

## ACL and xattr: three questions, not one

Verifying that the copy preserves the original's extended permissions looks
like a single question, and it isn't. Collapsing them into one global method
is exactly what let the preflight report READY and then have every file fail
afterward, already copied and hashed.

| Layer | Question | Where it's answered |
|---|---|---|
| **Capabilities** | What ACL tools does this host have? | `probe_acl_capabilities`, once during preflight |
| **Dataset policy** | What does this dataset require? | `acltype`, read together with `recordsize` in the dataset map |
| **Effective verifier** | What actually ran for *this* file? | `acl_verifier_for`: policy × capabilities |

```
acltype=nfsv4  →  nfs4xdr_getfacl -j | jq -S -c 'del(.path,.fhandle)'
acltype=posix  →  getfacl + getfattr
acltype=off    →  getfattr
```

`fhandle` is excluded from the NFSv4 comparison because it **has to** change:
the rewritten file is a new inode, by design. So is `path`, for obvious
reasons. Everything else must be identical.

The cross-check is resolved **before** copying. A dataset whose `acltype` has
no verifier on this host is left out of the inventory, along with the name of
the missing tool; if no dataset in the tree is verifiable, the worker exits
with `20` without touching a single file. There's no fallback: up through
4.1 there was one, to `rsync --itemize-changes`, which doesn't know how to
read NFSv4 ACLs and gave a reassuring but false answer.

## Commit boundary

The only point where the original name starts pointing at different content
is:

```
mv -f TEMPORAL ORIGINAL
```

The temp file is created in the same directory precisely so that `mv` is a
rename within the same filesystem, and therefore atomic. A failure in any
earlier step never turns the temp file into the original file.

## Integrity boundary

The source's **identity** is defined as `size + inode + mtime`, and it's
checked three times: before copying, after copying, and right before the
commit. That last check is what minimizes the window between "what I
verified" and "what I'm about to replace."

The **content** is checked by SHA-256, not by size. Two files of the same
size can differ by a single byte; for a video you might never notice, for a
sensitive file that's not good enough.

## atime: why order matters

On a dataset with `atime` enabled, **reading** a file modifies its atime.
That leads to two consequences that dictate the order of operations:

1. atime is captured **before** any read, including the hash. A `touch -r`
   applied after reading would copy an already-contaminated atime: that was
   the V2 bug.
2. The temp file's hash is computed **before** restoring its timestamps, and
   the post-commit hash is computed **before** the final restoration.
   Otherwise the verification itself would break the invariant it's trying
   to verify.

## Concurrency

One `flock` per job. The previous instance is never killed automatically: it
reports and exits. The lock protects against two workers on the same job,
but not against external applications modifying the tree; that's what
`STALE` detection is for.

## Recovery after a restart

The cleanup `trap` only runs on orderly exits. A power outage doesn't run
traps, so recovery doesn't depend on the shell: when a job starts, it
inspects the temp files on disk and the persisted states.

## Hardlinks

They're skipped conservatively: replacing the inode would break the link
with the rest of the names. A future version could process hardlink groups
explicitly; doing it implicitly would be destructive.

## Adaptive Resource Governor

It only governs bandwidth and cooldown. It doesn't touch recordsize,
threshold, integrity, metadata preservation, commit strategy, or
concurrency: those are functional parameters, not throttles.

`nice` and `ionice` also aren't adjusted automatically. They're the worker's
airbags: even if the server is quiet right now, another service can start
working at any moment.

The operator's authority is absolute:

```
effective_bw ≤ operator_ceiling
```

AUTO can be more conservative than the operator, never more aggressive.
