# Chequeo R en PR

Workflow: [`chequeo-r-en-pr.yml`](../../.github/workflows/chequeo-r-en-pr.yml).

Revisa los archivos `.R` y `.Rmd` que cambió un PR: bloquea si no parsean o no cumplen el estilo
de la organización (`custom_style`), y avisa, sin bloquear, sobre SQL armado con texto. No
ejecuta el código del PR.

## Cuándo corre

Solo desde un evento `pull_request`. Si se lo llama desde otro evento, falla con
`Este workflow se debe llamar desde un pull_request.`

## Llamador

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

- **Sin filtro `paths:`.** El check tiene que correr aunque el PR no toque archivos R: si no corre,
  queda pendiente y bloquea el merge cuando es obligatorio.
- **Nombre del check.** Con este llamador se llama **`Calidad R / Chequeo R`**: el primero es el
  `name` del job llamador; el segundo es fijo. Ese es el nombre que se marca como obligatorio en
  la protección de `dev`.
- **Permisos y secretos.** Alcanza con `contents: read`. No usa secretos ni `secrets: inherit`.

## Entradas

| Input | Default | Qué hace |
| --- | --- | --- |
| `version_r` | `4.6.0` | Versión de R. El chequeo exige R `>= 4.6.0` |
| `rutas_pantallas` | vacío | Globs separados por coma, relativos a la raíz y sin distinguir mayúsculas, que marcan los archivos de pantallas. Vacío: no hay aviso de pantallas |

El workflow instala sus propias dependencias (`styler` 1.10.2, `roxygen2` 7.2.3, `knitr` 1.45 y
`purrr`) sin restaurar el `renv` del repo.

## Qué archivos revisa

| Cambio en el PR | Qué hace |
| --- | --- |
| `.R` o `.Rmd` agregado o modificado, también con extensión en minúscula (`.r`, `.rmd`) | Lo revisa entero |
| `.R` renombrado | Lo revisa con la ruta nueva |
| `.R` borrado | Lo omite |
| PR sin archivos R | Termina en verde, sin instalar R, con el resumen `No hay archivos R ni Rmd cambiados.` |
| Symlink, archivo no UTF-8, con bytes nulos o con una ruta que no es UTF-8 | Error bloqueante para ese archivo; los demás se revisan igual |

Los cambios se calculan contra el punto donde la rama salió de la base (`merge-base`), así que no
cuentan los commits que entraron a `dev` después.

## Reglas

### Bloquea: error de sintaxis

El archivo `.R` completo, o cada chunk `{r}` de un `.Rmd`, tiene que parsear. El error sale con
archivo y línea:

```r
resultado <- sum(c(1, 2)
```

```text
R/calculo.R:1: Error de sintaxis.
```

Si un archivo no parsea, no se revisa su estilo: primero hay que corregir la sintaxis.

### Bloquea: estilo `custom_style`

Se aplica `custom_style` al archivo **completo**, no solo a las líneas cambiadas. Si un PR toca
un archivo con estilo viejo incorrecto, el check falla igual: hay que corregir el archivo entero.

`custom_style` es un subconjunto de `tidyverse_style` de `styler`, igual al de
`reusable_style_on_push` del repo `General`: espacios, saltos de línea, indentación y llaves en
bloques de varias líneas. Por ejemplo, este código no lo cumple:

```r
if(x > 0) {
mean (x)
}
```

y el estilo espera:

```r
if (x > 0) {
  mean(x)
}
```

El log y el resumen de la corrida muestran el diff unificado con lo que esperaba el estilo. Para
corregir, se aplica ese diff o se corre `styler` con el mismo `custom_style`.

En `.Rmd` solo se revisan los chunks `{r}`, incluidos los que están dentro de citas Markdown
(`>`); el texto y otros lenguajes no se tocan. Los ejemplos roxygen (`@examples`) no se procesan
como código.

### Avisa: SQL armado con texto

Una anotación `warning`, sin cambiar el resultado del check, cuando una llamada a `glue`,
`paste`, `paste0`, `sprintf` o `str_c` contiene un literal con `SELECT`, `INSERT`, `UPDATE` o
`DELETE` y toca al menos una línea agregada por el PR. Se evalúa la llamada completa, aunque
ocupe varias líneas:

```r
consulta <- paste0(
  "SELECT * FROM clientes ",
  "WHERE id = ", id
)
```

```text
R/consultas.R:1: Posible SQL armado con paste0.
```

Es una heurística: puede avisar sobre SQL constante y no detecta SQL armado de otra forma.

### Avisa: consultas desde pantallas

Si el archivo coincide con `rutas_pantallas`, avisa por cada línea agregada que llama a
`dbGetQuery` o `dbExecute`:

```r
datos <- dbGetQuery(con, consulta)
```

```text
R/module_abm_sgrs.r:12: Llamada a dbGetQuery en una pantalla.
```

## Resultado

- **Verde:** sin errores; puede tener avisos.
- **Rojo:** al menos un error de sintaxis, de estilo o de archivo.
- El resumen de la corrida reúne todos los errores y avisos, aunque GitHub limite cuántas
  anotaciones muestra en el PR.

## Errores frecuentes

| Mensaje | Causa | Qué hacer |
| --- | --- | --- |
| `Este workflow se debe llamar desde un pull_request.` | El llamador usa `push` u otro evento | Llamarlo desde `pull_request` |
| `No cumple custom_style.` | El archivo, incluidas sus líneas viejas, no cumple el estilo | Aplicar el diff del log |
| `No es un archivo regular.` | El `.R` es un symlink | Reemplazarlo por el archivo real |
| `El archivo no es UTF-8 válido.` | Codificación latin1 u otra | Guardarlo como UTF-8 |
| `La ruta del archivo no es UTF-8 válido.` | El nombre del archivo tiene caracteres en otra codificación | Renombrarlo con un nombre UTF-8 |
| `No se pudo iniciar el chequeo.` | Falló la instalación de R o de las dependencias | Revisar los pasos previos del log |
| El check queda `Expected` sin correr | El llamador tiene `paths:` o otro nombre de job | Sacar `paths:` y revisar el nombre del check obligatorio |
