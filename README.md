# .github

Este repositorio público mantiene los archivos de salud de proyecto por defecto de la organización Cohen: plantillas de issues y PR, y otros recursos comunitarios.

## Qué contiene

GitHub usa estos defaults en los repositorios de la organización que no tienen su propio archivo del mismo tipo. Los issue templates son todo-o-nada: cualquier template propio reemplaza el conjunto completo de defaults. Además, aloja workflows reutilizables de GitHub Actions en `.github/workflows/` para automatizaciones comunes de la organización.

## Workflows reutilizables

Cada workflow tiene su documentación en [`docs/workflows/`](docs/workflows/README.md): qué hace, cuándo corre, sus entradas y permisos, sus reglas, un llamador de ejemplo y los errores frecuentes.

- **[Chequeo R en PR](docs/workflows/chequeo-r-en-pr.md):** en un PR a `dev`, bloquea si un `.R` o `.Rmd` cambiado no parsea o no cumple `custom_style`, y avisa sobre SQL armado con texto y consultas desde pantallas. El check obligatorio se llama `Calidad R / Chequeo R` con el llamador del ejemplo.
- **[Versionar con SemVer](docs/workflows/versionar-semver.md):** en cada push a `master`, crea el tag y la release con el `Version:` del repo.
- **[Versionar por fecha](docs/workflows/versionar-fecha.md):** en cada push a `master`, crea un tag `prod-AAAA-MM-DD.N` y su release, sin tocar `Version:`.
- **[Estado de issue en Project 16](docs/workflows/estado-issue-project-16.md):** mueve el issue de la rama a `To be reviewed / In review` cuando se abre el PR a `dev`, y a `To be deployed` cuando se mergea.

De los dos de versionado, cada repo usa uno solo. Los llamadores no llevan filtros `paths:`.

## Contribuir

Este repo no contiene una aplicación. Para trabajar con Copilot y las skills del plugin, abrilo en el devcontainer con **Dev Containers: Reopen in Container**; necesita la variable `GITHUB_PERSONAL_ACCESS_TOKEN` en Windows. Los cambios se trabajan en ramas `issue/<n>` desde `dev`, se validan y se proponen mediante un PR a `dev`. Los cambios que llegan a `master` quedan activos para la organización.

Al crear o reconstruir el contenedor, Git reconoce la carpeta de trabajo como segura aunque el montaje pertenezca a otro usuario.

1. Si ya tenías el contenedor, en su ventana de VS Code abrí `Ctrl+Shift+P` → **Dev Containers: Rebuild Container**. Esperá a que termine la preparación. Si falla, revisá **Dev Containers: Show Container Log**.
2. En la terminal del contenedor, desde la raíz del repo, ejecutá `git status`. Deberías ver la rama sin el error `dubious ownership`. Si aparece, revisá el `postCreateCommand` en el log del contenedor.

Para las convenciones y validaciones, consultá [AGENTS.md](AGENTS.md).

Consultá el [índice de decisiones](docs/decisiones/README.md) para conocer los motivos de las decisiones del repo.