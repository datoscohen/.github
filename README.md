# .github

Este repositorio público mantiene los archivos de salud de proyecto por defecto de la organización Cohen: plantillas de issues y PR, y otros recursos comunitarios.

## Qué contiene

GitHub usa estos defaults en los repositorios de la organización que no tienen su propio archivo del mismo tipo. Los issue templates son todo-o-nada: cualquier template propio reemplaza el conjunto completo de defaults. Además, aloja workflows reutilizables de GitHub Actions en `.github/workflows/` para automatizaciones comunes de la organización.

## Versionar al llegar a `master`

Elegí **un solo** workflow por repo:

- **[SemVer](.github/workflows/versionar-semver.yml)** si cada merge a `master` publica una versión nueva, como en una librería R o una app que agrupa novedades por versión. Antes del merge, actualizá `Version:` y, si el repo tiene un changelog por versión, `NEWS.md` en el mismo PR de release. El tag copia el valor exacto (`X.Y.Z` o `X.Y.Z.W`, sin `v`) y la release usa las notas automáticas de GitHub. Si esa versión ya etiqueta otro commit, la corrida falla y no mueve el tag. Si el tag ya apunta al mismo commit, solo publica la release cuando falta.
- **[Por fecha](.github/workflows/versionar-fecha.yml)** si `master` puede avanzar sin publicar una nueva versión funcional. El tag `prod-AAAA-MM-DD.N` registra el push, no confirma que se haya desplegado. El día es el de la ejecución en hora de Argentina y el correlativo empieza en `1` por día y prefijo. La release incluye el commit, el PR o la indicación de push directo, y la corrida. Un reintento de la misma corrida reutiliza su tag, aunque cambie la fecha o el prefijo, y completa la release si faltaba.

Ninguno reescribe `DESCRIPTION`. Usar fecha no obliga a cambiar `Version:` en cada push: si ese valor identifica una versión funcional, mantenelo alineado con `NEWS.md` cuando la publiques. Un deploy a testing no requiere subir `Version:`. Si el repo genera el changelog a partir de tags numéricos, revisá ese flujo antes de migrar a fecha.

### Cómo llamarlos

En el repo consumidor, creá `.github/workflows/autotag.yml` (o reemplazá el llamador actual), con un `push` a `master` **sin filtro de rutas**. Los dos requieren `contents: write` y `pull-requests: read` en el llamador. Usan `GITHUB_TOKEN`, sin PAT ni `secrets: inherit`. La organización tiene que permitir el workflow reutilizable y las reglas del repo tienen que permitir que Actions cree el tag y la release. Los tags y releases creados con `GITHUB_TOKEN` no disparan otros workflows de GitHub Actions por `push` o `release`.

Ejemplo SemVer (`archivo_version` es opcional; por defecto lee `DESCRIPTION` del commit):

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

Ejemplo por fecha (`prefijo` por defecto: `prod`; admite letras ASCII, números, `-` y `_`, y empieza con una letra o un número. `notas` es opcional y acepta Markdown):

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

Los reutilizables comparten una cola de hasta 100 ejecuciones pendientes por repo. No repitas ese grupo de concurrencia en el llamador. La cola evita corridas simultáneas, pero el orden depende de cuándo entra cada una a la cola, no del orden de los pushes.

## Contribuir

Este repo no contiene una aplicación. Para trabajar con Copilot y las skills del plugin, abrilo en el devcontainer con **Dev Containers: Reopen in Container**; necesita la variable `GITHUB_PERSONAL_ACCESS_TOKEN` en Windows. Los cambios se trabajan en ramas `issue/<n>` desde `dev`, se validan y se proponen mediante un PR a `dev`. Los cambios que llegan a `master` quedan activos para la organización.

Al crear o reconstruir el contenedor, Git reconoce la carpeta de trabajo como segura aunque el montaje pertenezca a otro usuario.

1. Si ya tenías el contenedor, en su ventana de VS Code abrí `Ctrl+Shift+P` → **Dev Containers: Rebuild Container**. Esperá a que termine la preparación. Si falla, revisá **Dev Containers: Show Container Log**.
2. En la terminal del contenedor, desde la raíz del repo, ejecutá `git status`. Deberías ver la rama sin el error `dubious ownership`. Si aparece, revisá el `postCreateCommand` en el log del contenedor.

Para las convenciones y validaciones, consultá [AGENTS.md](AGENTS.md).

Consultá el [índice de decisiones](docs/decisiones/README.md) para conocer los motivos de las decisiones del repo.