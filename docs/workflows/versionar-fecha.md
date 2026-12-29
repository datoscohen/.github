# Versionar por fecha

Workflow: [`versionar-fecha.yml`](../../.github/workflows/versionar-fecha.yml).

En cada push a `master`, crea un tag `<prefijo>-AAAA-MM-DD.N` y una release que registra el
commit, el PR y la corrida. Sirve para repos donde `master` avanza sin publicar una versión
funcional nueva, como apps o pipelines.

El tag registra el push, **no confirma que se haya desplegado**. Si cada merge a `master` es una
versión, usá [Versionar con SemVer](versionar-semver.md). Cada repo usa uno solo.

## Cuándo corre

Solo en `master`, desde un `push` o una ejecución manual (`workflow_dispatch`). En otra rama o
evento falla con `Versioná desde un push o una ejecución manual en master.`

## Llamador

`.github/workflows/autotag.yml` en el repo consumidor:

```yaml
name: Registrar publicación por fecha
on:
  push:
    branches: [master]
permissions:
  contents: write
  pull-requests: read
jobs:
  publicar:
    uses: datoscohen/.github/.github/workflows/versionar-fecha.yml@master
    with:
      prefijo: prod
      notas: Revisá el resumen de la corrida para el detalle.
```

- **Sin filtro `paths:`.**
- **Permisos:** `contents: write` y `pull-requests: read`. Usa el `GITHUB_TOKEN`, sin PAT ni
  `secrets: inherit`.
- La organización tiene que permitir el workflow reutilizable, y las reglas del repo, que
  GitHub Actions cree tags y releases.

## Entradas

| Input | Default | Qué hace |
| --- | --- | --- |
| `prefijo` | `prod` | Inicio del tag. Empieza con una letra o un número y solo admite letras ASCII, números, `-` y `_` |
| `notas` | vacío | Texto Markdown que se suma al final de la release |

## Reglas

- **Formato del tag:** `<prefijo>-AAAA-MM-DD.N`. La fecha es la de la corrida en hora de
  Argentina, y `N` empieza en `1` cada día y para cada prefijo.
- **Notas de la release:** el commit, el PR mergeado a `master` que lo trajo (o
  `sin PR (push directo)`), la corrida y, si se pasaron, las `notas`.
- **Reintentos idempotentes.** El tag guarda el ID de la corrida. Un reintento de la misma
  corrida reutiliza su tag, aunque haya cambiado el día o el prefijo, y solo completa la release
  si faltaba.
- **No toca `Version:`.** Si ese valor identifica una versión funcional, se lo mantiene alineado
  con `NEWS.md` a mano. Un deploy a testing no requiere subirlo.
- **Cola por repo.** Comparte el grupo de concurrencia `versionado-<repo>` con
  [Versionar con SemVer](versionar-semver.md): las corridas no se pisan y esperan en cola, hasta
  100 pendientes. No repitas ese grupo en el llamador.
- Los tags y releases creados con `GITHUB_TOKEN` no disparan otros workflows por `push` o
  `release`.
- Si el repo genera su changelog a partir de tags numéricos, revisá ese flujo antes de migrar.

## Ejemplos

| Situación (hora de Argentina) | Tag |
| --- | --- |
| Primer push del 29/12/2026 | `prod-2026-12-29.1` |
| Segundo push del mismo día | `prod-2026-12-29.2` |
| Primer push del día siguiente | `prod-2026-12-30.1` |
| Push del 29/12 con `prefijo: datos` | `datos-2026-12-29.1` |
| Reintento de la corrida de `prod-2026-12-29.2` el 30/12 | Reutiliza `prod-2026-12-29.2` |

## Errores frecuentes

| Mensaje | Causa | Qué hacer |
| --- | --- | --- |
| `Versioná desde un push o una ejecución manual en master.` | Llamador con otra rama o evento | Disparar solo con `push` a `master` |
| `El prefijo debe empezar con una letra o un número…` | Prefijo con espacios, puntos u otros caracteres | Usar solo letras ASCII, números, `-` y `_` |
| `Hay más de un tag asociado a este run.` | Se crearon tags a mano con la misma anotación | Borrar el tag sobrante y reintentar |
| `El tag … asociado a este run apunta a otro commit.` | Se movió el tag a mano | Revisar el tag antes de reintentar |
| `No se pudo consultar la release …` | Error de la API de GitHub | Reintentar la corrida |
