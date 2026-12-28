# .github

Este repositorio público mantiene los archivos de salud de proyecto por defecto de la organización Cohen: plantillas de issues y PR, y otros recursos comunitarios.

## Qué contiene

GitHub usa estos defaults en los repositorios de la organización que no tienen su propio archivo del mismo tipo. Los issue templates son todo-o-nada: cualquier template propio reemplaza el conjunto completo de defaults. Además, aloja workflows reutilizables de GitHub Actions en `.github/workflows/` para automatizaciones comunes de la organización.

## Contribuir

Este repo no contiene una aplicación. Para trabajar con Copilot y las skills del plugin, abrilo en el devcontainer con **Dev Containers: Reopen in Container**; necesita la variable `GITHUB_PERSONAL_ACCESS_TOKEN` en Windows. Los cambios se trabajan en ramas `issue/<n>` desde `dev`, se validan y se proponen mediante un PR a `dev`. Los cambios que llegan a `master` quedan activos para la organización.

Al crear o reconstruir el contenedor, Git reconoce la carpeta de trabajo como segura aunque el montaje pertenezca a otro usuario.

1. Si ya tenías el contenedor, en su ventana de VS Code abrí `Ctrl+Shift+P` → **Dev Containers: Rebuild Container**. Esperá a que termine la preparación. Si falla, revisá **Dev Containers: Show Container Log**.
2. En la terminal del contenedor, desde la raíz del repo, ejecutá `git status`. Deberías ver la rama sin el error `dubious ownership`. Si aparece, revisá el `postCreateCommand` en el log del contenedor.

Para las convenciones y validaciones, consultá [AGENTS.md](AGENTS.md).

Consultá el [índice de decisiones](docs/decisiones/README.md) para conocer los motivos de las decisiones del repo.