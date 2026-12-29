# Workflows reutilizables

Workflows de GitHub Actions que este repo publica para toda la organización, en
[`.github/workflows/`](../../.github/workflows/). Un repo los usa con un workflow propio, el
**llamador**, que los invoca con `uses:`. Lo que llega a `master` queda activo para todos los
llamadores que apuntan a `@master`.

| Workflow | Cuándo corre en el llamador | Para qué sirve |
| --- | --- | --- |
| [Chequeo R en PR](chequeo-r-en-pr.md) | `pull_request` a `dev` | Bloquea el PR si un archivo R cambiado no parsea o no cumple el estilo; avisa sobre SQL armado con texto |
| [Versionar con SemVer](versionar-semver.md) | `push` a `master` | Crea el tag y la release con el `Version:` del repo |
| [Versionar por fecha](versionar-fecha.md) | `push` a `master` | Crea un tag `prod-AAAA-MM-DD.N` y su release por cada push |
| [Estado de issue en Project 16](estado-issue-project-16.md) | `pull_request` a `dev` | Mueve el issue de la rama en el Project 16 cuando se abre o se mergea el PR |

De los dos de versionado, cada repo usa **uno solo**.

## Reglas comunes

- **Referencia `@master`.** Los llamadores apuntan a `@master`. Para probar un cambio antes del
  merge, un PR de prueba de un repo consumidor puede apuntar temporalmente a `@issue/<n>`.
- **Permisos en el llamador.** El llamador declara los `permissions:` que pide cada workflow. Un
  reutilizable no puede tener más permisos que su llamador.
- **Sin `paths:` en el llamador.** Un check obligatorio que no corre queda pendiente para siempre;
  los workflows ya deciden solos cuándo no hay nada que hacer.
- **Documentación junto al cambio.** Si un PR cambia un workflow, actualiza su archivo en esta
  carpeta en el mismo PR. Un workflow nuevo suma su archivo y su fila en la tabla de arriba.
