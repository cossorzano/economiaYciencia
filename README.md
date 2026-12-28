# Apuntes de Economía y Ciencia

Sitio de apuntes personales construido con [Quarto](https://quarto.org) y publicado con GitHub Pages en:
https://cossorzano.github.io/economiaYciencia/

## Estructura

```
_quarto.yml          Configuración del sitio (navegación, sidebars, formato)
index.qmd            Página de inicio
economia/
  index.qmd           Visión general de Economía
  microeconomia/       Un .qmd por bloque temático (01-, 02-, ...)
  macroeconomia/
  premios-nobel/
ciencia/
  index.qmd
  politica-cientifica/
  impacto-economico-ciencia/
```

Cada subcarpeta de tema tiene un `index.qmd` con un bloque `listing:` que genera
automáticamente el listado de entradas de esa carpeta: no hace falta enlazar
las entradas a mano.

## Añadir una entrada nueva

1. Crea un archivo `.qmd` dentro de la carpeta del tema (p. ej. `economia/macroeconomia/`).
2. En el encabezado YAML añade al menos `title` y, si quieres que se ordene junto
   a las demás entradas del tema, un campo `order:` (entero) o `date:` según el
   criterio de orden que use el `listing` de ese `index.qmd`.
3. Si un tema crece mucho, conviértelo en subcarpeta con su propio `index.qmd`
   (copiando el bloque `listing`) y añade la ruta en `_quarto.yml`, dentro del
   `sidebar` correspondiente (`economia` o `ciencia`).

## Trabajar en local

```bash
quarto preview        # vista previa con recarga automática
quarto render          # genera el sitio estático en _site/
```

## Publicar en GitHub Pages

La forma más sencilla es publicar directamente desde tu máquina:

```bash
quarto publish gh-pages
```

Esto renderiza el sitio, crea (si no existe) la rama `gh-pages` y la sube al
repositorio. La primera vez te pedirá confirmar el repositorio de destino.
Después, en GitHub, en *Settings → Pages*, comprueba que la fuente sea la
rama `gh-pages`.

Alternativamente, el repositorio incluye un workflow de GitHub Actions
(`.github/workflows/publish.yml`) que renderiza y publica automáticamente en
cada `push` a `main`, sin necesidad de ejecutar nada en local.
