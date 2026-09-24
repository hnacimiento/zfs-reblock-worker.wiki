# ZFS Reblock Worker — Wiki

**[🇦🇷 Español](#español)** · **[🇺🇸 English](#english)**

---

# Español

Manual de referencia del proyecto. El repositorio en sí — el script, el contrato de seguridad, el historial de pruebas contra un servidor real, el changelog — vive en [github.com/hnacimiento/zfs-reblock-worker](https://github.com/hnacimiento/zfs-reblock-worker); esta Wiki reúne las guías de uso y diseño que no necesitan estar versionadas junto al código.

- **[Architecture](Architecture)** — cómo está organizado el `.sh` por dentro: pipeline por archivo, frontera de commit, ACL/xattr, concurrencia.
- **[Configuration](Configuration)** — todos los parámetros y perfiles.
- **[Operations](Operations)** — operación diaria, antes de producción, logs, monitoreo.
- **[Recovery](Recovery)** — qué hacer después de un corte, un fallo o una cuarentena.
- **[Live Console Protocol](Live-Console-Protocol)** — protocolo turno por turno para las pruebas que necesitan una consola interactiva real.
- **[Witness Design](Witness-Design)** — diseño de un compañero de observabilidad más profundo (agendado, no construido).

Documentación que **no** está acá porque necesita quedar versionada junto al código que certifica, o porque mezcla prosa con evidencia cruda real: `docs/TEST-PLAN.md`, `docs/AUDIT-*.md`, `docs/testing/`, `analisis-disco-usb-zfs/`, `CHANGELOG.md`, `certificate/`, `document/` — todos en el repositorio principal.

---

# English

The project's reference manual. The repository itself — the script, the safety contract, the round-by-round testing history against a real server, the changelog — lives at [github.com/hnacimiento/zfs-reblock-worker](https://github.com/hnacimiento/zfs-reblock-worker); this Wiki holds the usage and design guides that don't need to be versioned alongside the code.

- **[Architecture](Architecture)** — how the `.sh` is organized internally: per-file pipeline, commit boundary, ACL/xattr, concurrency.
- **[Configuration](Configuration)** — every parameter and profile.
- **[Operations](Operations)** — day-to-day operation, before production, logs, monitoring.
- **[Recovery](Recovery)** — what to do after a power loss, a failure, or a quarantine.
- **[Live Console Protocol](Live-Console-Protocol)** — turn-by-turn protocol for the tests that need a real interactive console.
- **[Witness Design](Witness-Design)** — design for a deeper observability companion (scheduled, not built).

Documentation that is **not** here because it needs to stay versioned alongside the code it certifies, or because it mixes prose with real raw evidence: `docs/TEST-PLAN.md`, `docs/AUDIT-*.md`, `docs/testing/`, `analisis-disco-usb-zfs/`, `CHANGELOG.md`, `certificate/`, `document/` — all in the main repository.
