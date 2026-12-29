# Estado de issue en Project 16

Workflow: [`estado-issue-project-16.yml`](../../.github/workflows/estado-issue-project-16.yml).

Mueve en el Project 16 el issue de la rama de un PR a `dev`: cuando el PR se abre, pasa a revisión;
cuando se mergea, pasa a deploy. Así el tablero sigue al PR sin que nadie cambie el estado a mano.

## Cuándo corre

Con un `pull_request` a `dev`, en los eventos `opened`, `reopened`, `ready_for_review` y
`closed`. Este repo, además, lo usa directo con su propio disparador sobre `dev`.

## Llamador

`.github/workflows/estado-issue-project-16.yml` en el repo consumidor. Lo instala la skill
`configurar-repo` con el `Rama de trabajo` del repo:

```yaml
name: Estado del issue en Project 16
on:
  pull_request:
    types: [opened, reopened, ready_for_review, closed]
    branches: [dev]
jobs:
  actualizar-estado:
    uses: datoscohen/.github/.github/workflows/estado-issue-project-16.yml@master
    with:
      formato_rama: 'issue/<n>'
    secrets: inherit
```

- **`secrets: inherit`** pasa los secretos de organización `PROJECT_16_APP_ID` y
  `PROJECT_16_APP_PRIVATE_KEY`, de la GitHub App que puede editar el Project 16.
- **Permisos:** el workflow no usa el `GITHUB_TOKEN` (`permissions: {}`): escribe con el token de
  la GitHub App.

## Entradas

| Input o secreto | Obligatorio | Qué hace |
| --- | --- | --- |
| `formato_rama` | Sí | Formato de rama con un único `<n>`, como `issue/<n>` o `feature/issue-<n>`. De ahí sale el número del issue |
| `PROJECT_16_APP_ID` | Sí, cuando hay que actualizar | ID de la GitHub App |
| `PROJECT_16_APP_PRIVATE_KEY` | Sí, cuando hay que actualizar | Clave privada de la GitHub App |

## Reglas

| Evento del PR | Estado nuevo del issue |
| --- | --- |
| Abierto o reabierto, no borrador | `To be reviewed / In review` |
| Borrador marcado como listo (`ready_for_review`) | `To be reviewed / In review` |
| Cerrado con merge | `To be deployed` |

Termina en verde **sin cambios** si:

- el PR no apunta a `dev`;
- la rama no coincide con `formato_rama`;
- el PR se abre como borrador;
- el PR se cierra sin merge;
- el issue no está en el Project 16;
- el issue ya tiene el estado nuevo;
- el issue ya está en `Done`: no se lo devuelve a `To be deployed`.

El paso a `Done` no es de este workflow: lo hace el workflow `Item closed` del Project 16 cuando
el issue se cierra, al llegar el `Closes #<n>` a `master`.

## Ejemplos

Con `formato_rama: 'issue/<n>'`:

| PR | Resultado |
| --- | --- |
| `issue/42` → `dev`, abierto | Issue #42 a `To be reviewed / In review` |
| `issue/42` → `dev`, mergeado | Issue #42 a `To be deployed` |
| `issue/42` → `master` | Sin cambios: la base no es `dev` |
| `fix-login` → `dev` | Sin cambios: la rama no tiene número |
| `issue/42` → `dev`, abierto como borrador | Sin cambios hasta marcarlo como listo |

## Errores frecuentes

| Mensaje | Causa | Qué hacer |
| --- | --- | --- |
| `El input formato_rama debe contener exactamente un marcador '<n>'…` | `formato_rama` sin `<n>` o con más de uno | Corregir el llamador |
| `Faltan los secretos de organización PROJECT_16_APP_ID y/o PROJECT_16_APP_PRIVATE_KEY…` | Falta `secrets: inherit` o el repo no tiene acceso a esos secretos | Agregar `secrets: inherit` o pedir acceso al secreto de organización |
| `El token no tiene permisos de edición (viewerCanUpdate=false)…` | La GitHub App no puede editar el Project 16 | Revisar la instalación y los permisos de la App |
| `Falló la mutación en el Project 16…` | Error de la API al escribir el estado | Revisar el log y reintentar la corrida |
