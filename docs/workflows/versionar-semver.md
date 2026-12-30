# Versionar con SemVer

Workflow: [`versionar-semver.yml`](../../.github/workflows/versionar-semver.yml).

En cada push a `master`, lee el campo `Version:` del repo, crea un tag con ese valor y publica
una release con las notas automáticas de GitHub. Sirve para repos donde cada merge a `master` es
una versión nueva, como una librería R o una app que agrupa sus novedades por versión.

Si `master` puede avanzar sin publicar una versión funcional, usá
[Versionar por fecha](versionar-fecha.md). Cada repo usa uno solo.

## Cuándo corre

Solo en `master`, desde un `push` o una ejecución manual (`workflow_dispatch`). En otra rama o
evento falla con `Versioná desde un push o una ejecución manual en master.`

## Llamador

`.github/workflows/autotag.yml` en el repo consumidor:

```yaml
name: Publicar versión
on:
  push:
    branches: [master]
permissions:
  contents: write
  pull-requests: read
jobs:
  publicar:
    uses: datoscohen/.github/.github/workflows/versionar-semver.yml@master
```

- **Sin filtro `paths:`.**
- **Permisos:** `contents: write` y `pull-requests: read`. Usa el `GITHUB_TOKEN`, sin PAT ni
  `secrets: inherit`.
- La organización tiene que permitir el workflow reutilizable, y las reglas del repo, que
  GitHub Actions cree tags y releases.

## Entradas

| Input | Default | Qué hace |
| --- | --- | --- |
| `archivo_version` | `DESCRIPTION` | Archivo del repo con el campo `Version:`, leído del commit del push |

## Reglas

- **Un único `Version:`** con formato `X.Y.Z` o `X.Y.Z.W`, sin `v`. Si falta, se repite o tiene
  otro formato, falla.
- **El tag copia el valor exacto:** `Version: 1.4.2` → tag y release `1.4.2`.
- **No reescribe `DESCRIPTION`.** La versión se sube a mano en el mismo PR de release, junto con
  `NEWS.md` si el repo tiene changelog.
- **No mueve tags.** Si `1.4.2` ya apunta a otro commit, falla sin tocar nada: hay que subir
  `Version:`.
- **Se puede reintentar.** Si el tag ya apunta a este commit, no lo vuelve a crear; si la release
  ya existe, termina sin publicarla de nuevo, y si falta, la crea.
- **Cola por repo.** Comparte el grupo de concurrencia `versionado-<repo>` con
  [Versionar por fecha](versionar-fecha.md): las corridas no se pisan y esperan en cola, hasta
  100 pendientes. El orden es el de entrada a la cola, no el de los pushes. No repitas ese grupo
  en el llamador.
- Los tags y releases creados con `GITHUB_TOKEN` no disparan otros workflows por `push` o
  `release`.

## Ejemplos

| Situación | Resultado |
| --- | --- |
| `Version: 1.4.2`, sin tag `1.4.2` | Crea el tag y la release `1.4.2` |
| Push a `master` sin cambiar `Version:` | Falla: `1.4.2` ya apunta a otro commit |
| Se reintenta la misma corrida | Termina en verde: `La release 1.4.2 ya existe.` |
| `Version: v1.4.2` | Falla: el formato no admite `v` |

## Errores frecuentes

| Mensaje | Causa | Qué hacer |
| --- | --- | --- |
| `Versioná desde un push o una ejecución manual en master.` | Llamador con otra rama o evento | Disparar solo con `push` a `master` |
| `No se pudo leer el archivo de versión…` | `archivo_version` no existe en el commit | Corregir el input o agregar el archivo |
| `El archivo de versión debe contener un único campo Version:…` | Falta, se repite o tiene otro formato | Dejar un solo `Version: X.Y.Z` |
| `No se subió la versión: el tag … ya apunta a otro commit.` | No se subió `Version:` | Subir `Version:` en un PR nuevo |
| `No se pudo consultar la release …` | Error de la API de GitHub | Reintentar la corrida |
