# .github

Este repositorio público mantiene los archivos de salud de proyecto por defecto de la organización Cohen: plantillas de issues y PR, y otros recursos comunitarios.

## Qué contiene

GitHub usa estos defaults en los repositorios de la organización que no tienen su propio archivo del mismo tipo. Los issue templates son todo-o-nada: cualquier template propio reemplaza el conjunto completo de defaults. Además, aloja workflows reutilizables de GitHub Actions en `.github/workflows/` para automatizaciones comunes de la organización.

## Chequear archivos R en un PR

Llamá al [workflow reutilizable](.github/workflows/chequeo-r-en-pr.yml) desde un `pull_request` a `dev`. No uses filtros `paths:`: el check debe correr aun si el PR no toca archivos R, para que no quede pendiente al marcarlo como obligatorio. Usa el `GITHUB_TOKEN` del llamador con `contents: read`, sin pasar secretos.

```yaml
name: Calidad R
on:
  pull_request:
    branches: [dev]
permissions:
  contents: read
jobs:
  chequeo-r:
    name: Calidad R
    uses: datoscohen/.github/.github/workflows/chequeo-r-en-pr.yml@master
    with:
      rutas_pantallas: R/module_*.R,R/modulo_*.R
```

Con este llamador, el check que tenés que seleccionar como obligatorio en `dev` se llama **`Calidad R / Chequeo R`**. El primer nombre es el del job llamador; el segundo es fijo. `version_r` es opcional, por defecto `4.6.0`. El workflow instala `styler` 1.10.2 y sus dependencias de chequeo sin restaurar `renv`. `rutas_pantallas` acepta globs separados por coma, relativos a la raíz del repo y sin distinguir mayúsculas. Si lo omitís o dejás vacío, no se hace el aviso de pantallas.

- **Bloquea** si falla el parseo o el estilo `custom_style` del archivo cambiado completo, incluidas las líneas viejas. En `.Rmd` revisa los chunks `{r}`. No ejecuta el código del PR ni procesa los ejemplos roxygen como código. Si el problema es de estilo, el log muestra el diff para corregirlo.
- **Avisa sin bloquear** si una llamada a `glue`, `paste`, `paste0`, `sprintf` o `str_c` contiene un literal con `SELECT`, `INSERT`, `UPDATE` o `DELETE` y toca una línea agregada, aunque la llamada ocupe varias líneas. Es una heurística: puede avisar sobre SQL constante o no detectar SQL construido de otra forma.
- **Avisa sin bloquear** si una línea agregada llama a `dbGetQuery` o `dbExecute` en una ruta que coincide con `rutas_pantallas`.

El chequeo toma archivos `.R` y `.Rmd` agregados, modificados o renombrados (con la ruta nueva), también con extensión en minúscula. Omite los borrados y queda en verde si no hay archivos R para revisar. El resumen de la corrida reúne los errores y avisos, aunque GitHub limite cuántas anotaciones muestra.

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